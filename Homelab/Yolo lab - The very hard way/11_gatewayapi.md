# 11 - DNS interne, TLS (cert-manager) et exposition HTTPS via Gateway API

> **Objectif** : exposer une application du cluster (ici `whoami`) en HTTPS sur un nom DNS interne
> (`whoami.lab.home`), avec un certificat émis automatiquement par une CA interne, et une
> redirection HTTP -> HTTPS.
>
> **Prérequis** : cluster Kubernetes avec Cilium (remplacement de kube-proxy + Gateway API),
> Gateway fonctionnel sur `192.168.33.100`, OPNsense comme routeur/pare-feu entre
> `192.168.1.0/24` (WAN d'OPNsense, poste client) et `192.168.33.0/24` (lab).
>
> **Versions utilisées** : cert-manager v1.21.2, CRD Gateway API fournies par Cilium.

---

## 1. Vue d'ensemble

```
Poste Windows (192.168.1.0/24)
   |  1. Résolution : whoami.lab.home  --(NRPT)-->  Unbound sur OPNsense (IP WAN)
   |                  réponse : 192.168.33.100
   |  2. Connexion HTTPS vers 192.168.33.100:443  (via OPNsense, routage + règle WAN)
   v
Gateway "cilium" (Envoy)  --- listener 443 : termine le TLS avec le Secret whoami-tls
   |  HTTP en clair
   v
Service whoami -> Pods whoami

cert-manager :  ClusterIssuer selfsigned-bootstrap
                  -> Certificate lab-root-ca (CA, 10 ans)
                  -> ClusterIssuer lab-ca
                       -> Certificate whoami-tls (feuille, 90 jours, auto-renouvelée)
```

| Brique | Rôle |
|---|---|
| Unbound (OPNsense) | Résout `*.lab.home` vers l'IP du Gateway |
| NRPT (Windows) | Envoie uniquement les requêtes `.lab.home` vers Unbound |
| cert-manager | Émet et renouvelle les certificats |
| ClusterIssuer `lab-ca` | Signe les certificats avec la racine du lab |
| Gateway + HTTPRoute | Écoute, termine le TLS, route vers les services |

---

## 2. DNS : résolution de `*.lab.home`

### 2.1 Côté OPNsense (Unbound)

1. *Services -> Unbound DNS -> General -> Network Interfaces* : sélectionner l'interface WAN
   (en plus de LAN/lab).
2. *Access Lists* : ajouter `192.168.1.0/24` en action **Allow**. Sans cela, Unbound répond
   `REFUSED` aux réseaux qu'il ne considère pas comme internes.
3. Pare-feu, interface WAN : autoriser UDP et TCP 53 depuis le poste (ou le réseau) vers
   *This Firewall*, en **stateful**. Restreindre la source plutôt que `any`.
4. Enregistrement : `*.lab.home -> 192.168.33.100`. L'override d'hôte classique ne gère pas
   toujours les wildcards ; selon la version, passer par *Custom options*
   (`local-zone: "lab.home" redirect` + `local-data: "lab.home A 192.168.33.100"`).
5. Réserver l'IP WAN d'OPNsense (IP fixe ou bail statique).

### 2.2 Côté Windows 11 : NRPT (équivalent d'un redirecteur conditionnel)

PowerShell administrateur :

```powershell
Add-DnsClientNrptRule -Namespace ".lab.home" -NameServers "192.168.1.X"   # IP WAN d'OPNsense
```

Le point initial couvre le domaine **et** ses sous-domaines.

Vérifier / supprimer :

```powershell
Get-DnsClientNrptRule
Clear-DnsClientCache
Resolve-DnsName whoami.lab.home

Get-DnsClientNrptRule | Where-Object Namespace -eq ".lab.home" | Remove-DnsClientNrptRule -Force
```

> **Piège** : tester avec `Resolve-DnsName` ou `ping`, **pas `nslookup`**. `nslookup` ignore la
> NRPT et interroge le DNS de l'interface. WSL2 et les VM ne suivent pas non plus la NRPT de l'hôte.

> **Note** : `.home` n'est pas un TLD réservé. `.home.arpa` (RFC 8375) ou un sous-domaine d'un
> domaine possédé est plus propre à long terme.

---

## 3. Installer cert-manager

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true \
  --set config.enableGatewayAPI=true
```

- `crds.enabled=true` : installe les CRD avec le chart (conservées à la désinstallation, voulu).
- `config.enableGatewayAPI=true` : active le *gateway-shim* (création automatique de
  `Certificate` depuis les Gateways annotés).
- Recommandation : fixer `--version` pour la reproductibilité.

Vérifications : trois pods `Running` (`cert-manager`, `cert-manager-webhook`,
`cert-manager-cainjector`).

```bash
kubectl get pods -n cert-manager
kubectl get crd | grep cert-manager.io
```

### Incident rencontré : `STATUS: failed` alors que « deployed successfully »

Le message « deployed successfully » vient de `NOTES.txt` (template statique). Le vrai
statut est celui du hook post-install `cert-manager-startupapicheck`, qui lance
`cmctl check api` : il crée un `Certificate` en dry-run **à travers le webhook**, donc teste le
chemin API server -> Service -> pod webhook.

**Cause** : le nœud master n'avait ni kubelet ni CNI. L'API server n'appelle pas l'IP d'un pod
mais la **ClusterIP** du Service, IP virtuelle traduite (DNAT) par Cilium ou kube-proxy sur
chaque nœud. Sans cela, le paquet n'est routé nulle part. Cela affecte tous les webhooks
d'admission et API agrégées, pas seulement cert-manager.

**Correction** : faire du master un nœud à part entière (containerd + kubelet + agent Cilium),
avec le taint `node-role.kubernetes.io/control-plane:NoSchedule` pour y garder uniquement le
control plane. Puis relancer l'installation (ou `helm upgrade` avec les mêmes valeurs) pour
rejouer le hook.

Test indépendant du hook :

```bash
cat <<EOF | kubectl apply --dry-run=server -f -
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: test-selfsigned
spec:
  selfSigned: {}
EOF
```

> **À retenir** : control plane (décide) et data plane (route) sont distincts, mais le premier
> dépend du second dès qu'il appelle un Service.

---

## 4. Construire la chaîne de confiance (PKI interne)

### Pourquoi deux issuers

Un issuer `selfSigned` signe avec sa propre clé : chaque certificat serait sa propre racine. On
l'utilise **une seule fois** pour fabriquer la racine, puis un issuer de type `ca` signe tout le
reste. Une seule CA à importer côté clients.

```
ClusterIssuer "selfsigned-bootstrap"
   -> Certificate "lab-root-ca" (isCA: true) -> Secret "lab-root-ca-secret"
        -> ClusterIssuer "lab-ca" (type CA)
             -> certificats des applications
```

`pki.yaml` :

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned-bootstrap
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: lab-root-ca
  namespace: cert-manager
spec:
  isCA: true
  commonName: Lab Root CA
  secretName: lab-root-ca-secret
  duration: 87600h        # 10 ans
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    name: selfsigned-bootstrap
    kind: ClusterIssuer
    group: cert-manager.io
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: lab-ca
spec:
  ca:
    secretName: lab-root-ca-secret
```

Points d'attention :

- `isCA: true` : sans lui, pas de `basicConstraints: CA:TRUE`, la racine ne peut pas signer.
- `namespace: cert-manager` : un `ClusterIssuer` CA cherche son Secret dans le *cluster resource
  namespace* (`cert-manager` par défaut). Autre namespace = issuer en erreur.

Vérifier :

```bash
kubectl apply -f pki.yaml
kubectl get clusterissuer                       # READY=True x2
kubectl get certificate -n cert-manager         # READY=True
kubectl get secret lab-root-ca-secret -n cert-manager -o jsonpath='{.data.tls\.crt}' \
  | base64 -d | openssl x509 -noout -subject -issuer -dates -ext basicConstraints
# subject == issuer (racine), CA:TRUE
```

Diagnostic : `kubectl describe` sur `Certificate`, `CertificateRequest`, `ClusterIssuer`.

> **Sécurité** : la clé privée de la racine est dans un Secret (base64 dans etcd, non chiffré par
> défaut). Acceptable en lab. En production : racine hors cluster (Vault, HSM, PKI d'entreprise),
> seule une intermédiaire dans le cluster.

---

## 5. Émettre un certificat à la main (comprendre le cycle)

```
Certificate -> (clé privée + CSR) -> CertificateRequest -> signé par lab-ca -> Secret (tls.crt, tls.key, ca.crt)
```

Un Gateway ne référence un Secret que **dans son propre namespace** (sauf `ReferenceGrant`).

```bash
kubectl get gateway -A      # repérer le namespace du Gateway
```

`whoami-cert.yaml` :

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: whoami-tls
  namespace: <ns>
spec:
  secretName: whoami-tls
  dnsNames:
    - whoami.lab.home
  duration: 2160h       # 90 jours
  renewBefore: 360h     # renouvelé 15 jours avant l'expiration
  privateKey:
    algorithm: ECDSA
    size: 256
    rotationPolicy: Always
  issuerRef:
    name: lab-ca
    kind: ClusterIssuer
    group: cert-manager.io
```

- **`dnsNames` (SAN)** est obligatoire : les navigateurs ignorent le CN.
- `rotationPolicy: Always` : nouvelle clé à chaque renouvellement.

Vérifier la chaîne :

```bash
kubectl apply -f whoami-cert.yaml
kubectl describe certificate whoami-tls -n <ns>      # Events : Issuing -> Requested -> Issued

kubectl get secret whoami-tls -n <ns> -o jsonpath='{.data.tls\.crt}' | base64 -d > tls.crt
kubectl get secret whoami-tls -n <ns> -o jsonpath='{.data.ca\.crt}'  | base64 -d > ca.crt
openssl x509 -in tls.crt -noout -subject -issuer -dates -ext subjectAltName,basicConstraints
openssl verify -CAfile ca.crt tls.crt                # tls.crt: OK
```

Expériences utiles :

- Supprimer le Secret : cert-manager le recrée (le `Certificate` est l'état désiré, le Secret
  n'en est que le résultat).
- Forcer un renouvellement (`cmctl renew`, ou suppression du Secret) et comparer
  `openssl x509 -serial` : nouveau certificat, nouvelle clé.

---

## 6. Listener HTTPS sur le Gateway

Ajouter un listener HTTPS aux listeners existants :

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: <gw-name>
  namespace: <ns>
spec:
  gatewayClassName: cilium
  listeners:
    - name: http                 # existant
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same
    - name: https-whoami         # nouveau
      protocol: HTTPS
      port: 443
      hostname: whoami.lab.home
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: whoami-tls
      allowedRoutes:
        namespaces:
          from: Same
```

- `tls.mode: Terminate` : le TLS s'arrête à l'Envoy du Gateway, le backend reçoit du HTTP.
- `hostname` sert aussi à la sélection du certificat par SNI.

Vérifier :

```bash
kubectl describe gateway <gw-name> -n <ns>
# par listener : Programmed=True, ResolvedRefs=True, Attached Routes >= 1
kubectl get svc -n <ns> | grep cilium-gateway     # ports 80 et 443 sur 192.168.33.100
```

`ResolvedRefs: False` / `InvalidCertificateRef` = Secret introuvable ou dans un autre namespace.

Test depuis le poste :

```powershell
curl.exe -v --cacert ca.crt https://whoami.lab.home
# SSL certificate verify ok, émetteur Lab Root CA
```

Si timeout : vérifier la règle OPNsense TCP 443 vers `192.168.33.100` (stateful).

---

## 7. Redirection HTTP -> HTTPS

Principe : **séparer les routes par listener**.

```
:80  (listener "http")          -> HTTPRoute "http-redirect" -> 302 vers https://
:443 (listener "https-whoami")  -> HTTPRoute "whoami"        -> backend whoami
```

Si les deux routes restaient sur le listener HTTP, Gateway API départagerait par ancienneté et la
redirection pourrait ne jamais s'appliquer.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: whoami
  namespace: <ns>
spec:
  parentRefs:
    - name: <gw-name>
      sectionName: https-whoami
  hostnames:
    - whoami.lab.home
  rules:
    - backendRefs:
        - name: whoami
          port: 80
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: http-redirect
  namespace: <ns>
spec:
  parentRefs:
    - name: <gw-name>
      sectionName: http
  rules:
    - filters:
        - type: RequestRedirect
          requestRedirect:
            scheme: https
            statusCode: 302
```

- Sans `hostnames` ni `backendRefs` : une seule route de redirection pour toutes les futures applis.
- Sans `port` avec `scheme: https` : 443 par défaut.
- **302** pendant les tests (un 301 est mis en cache durablement), 301 une fois stable.

Vérifier :

```powershell
curl.exe -I http://whoami.lab.home                       # 302, location: https://whoami.lab.home/
curl.exe -L http://whoami.lab.home                       # suit la redirection
```

Si whoami répond directement en HTTP : sa route est encore attachée au listener `http`.

---

## 8. Faire confiance à la CA sur le poste Windows

Importer `ca.crt` (la racine, pas la feuille) :

```powershell
Import-Certificate -FilePath .\ca.crt -CertStoreLocation Cert:\LocalMachine\Root
# sans droits admin : Cert:\CurrentUser\Root (fenêtre de confirmation)
```

- Chrome, Edge et `curl.exe` (Schannel) utilisent le magasin Windows : plus d'avertissement,
  plus besoin de `--cacert` (redémarrer le navigateur).
- Firefox : activer `security.enterprise_roots.enabled` dans `about:config`, ou importer la CA.
- Retrait : `certutil -delstore Root "Lab Root CA"`.

> **Sécurité** : cette racine peut signer un certificat valide pour **n'importe quel domaine**, et
> sa clé est lisible par tout administrateur du cluster. Ne pas l'importer sur des machines non
> maîtrisées. Une restriction `nameConstraints` à `lab.home` est possible selon la version de
> cert-manager (à vérifier dans la documentation).

---

## 9. Aide-mémoire de diagnostic

| Symptôme | Cause probable | Vérification |
|---|---|---|
| `Resolve-DnsName` échoue, `nslookup` aussi | NRPT absente ou Unbound ne répond pas | `Get-DnsClientNrptRule`, Access List, règle WAN 53 |
| `REFUSED` | Réseau absent des Access Lists Unbound | *Unbound -> Access Lists* |
| Helm `failed` post-install, `startupapicheck` bloqué | API server ne joint pas le webhook (pas de CNI sur le master) | logs du Job, `--dry-run=server` |
| `ClusterIssuer lab-ca` non prêt | Secret introuvable (mauvais namespace) | `describe clusterissuer` |
| `ResolvedRefs: False` sur le listener | Secret absent ou hors namespace du Gateway | `describe gateway` |
| Timeout sur 443 uniquement | Règle OPNsense manquante | pare-feu OPNsense |
| Pas de redirection en HTTP | Route whoami encore attachée au listener `http` | `parentRefs` / `sectionName` |
| Avertissement navigateur | Racine non importée, ou SAN absent | magasin Windows, `openssl x509 -ext subjectAltName` |

---

## 10. Suite prévue

1. **Gateway-shim** : annoter le Gateway avec `cert-manager.io/cluster-issuer: lab-ca` pour que
   cert-manager crée lui-même un `Certificate` par listener HTTPS. Attention au nom du Secret :
   si `whoami-tls` existe déjà (Certificate manuel), utiliser un nouveau nom
   (ex. `whoami-gw-tls`) puis supprimer l'ancien, pour éviter tout conflit et toute coupure.
2. Fonctions de routage de Gateway API (header, weight/canary, `URLRewrite`, Gateway partagé
   entre namespaces avec `ReferenceGrant`).
3. Applications réelles (Hubble UI, kube-prometheus-stack) puis `NetworkPolicy` en default-deny.
4. Plus tard : BGP Cilium <-> FRR (OPNsense), VPN IPsec vers Azure.