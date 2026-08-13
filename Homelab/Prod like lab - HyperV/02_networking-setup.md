> #### To-Do :
> - [ ] Write this doc

---

- OPNsense, 1 interface in my local network (192.168.1.x), 1 interface in the internal switch (192.168.33.254)
- Firewall :
  - IN FROM 192.168.1.0/24 TO 192.168.33.0/24, ALLOW ALL, Stateless
  - OUT vers 192.168.1.0/24 FROM 192.168.33.0/24, ALLOW ALL, Stateless
- NAT
  - Set the mode to "Hybrid outbound NAT rule generation" 
  - Outbound, VERS 192.168.33.0/24 -> NO-NAT

Limitation : My ISP router doesn't allow new routes