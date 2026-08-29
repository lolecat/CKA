> #### To-Do :
> - [ ] Update the "Network setup" section to reflect the usage of external + internal vswitch
> - [ ] Update the "VM deployment" section, changing the default gateway parameter to set it to the OPNsense LAN IP (192.168.33.254)


## The Lab

I want to keep it simple and clean. So, we'll have 4 VMs running on my Win11 host, on a HyperV virtualizer.  
The VMs will be deployed on a private network, but still accessible from my host machine, with Internet connectivity.

I'll deploy "cloud based" images, all with Powershell. For this case, [hyperv-vm-provisioning](https://github.com/schtritoff/hyperv-vm-provisioning/tree/master) is a project that I find amazingly well written, and it answers perfectly to my needs. Props to its author :)


So, we-ll have 5 VMs :
- 1 Ansible server
- 1 Storage server
- 1 Master node
- 2 Worker nodes


Network side, we'll have :
- Subnet : 192.168.33.0/24
- Host virtual interface : 192.168.33.1
- VM interfaces : 192.168.33.[10..14]

So that my host can access my VMs through its 192.168.33.1 virtual interface, and VMs can access Internet but remain isolated from my other networks.  
More details about the network setup in the next chapter.  


### 1 - Initial Setup

Prepare the work directory, and download the [hyperv-vm-provisioning](https://github.com/schtritoff/hyperv-vm-provisioning/tree/master) project :
```powershell
New-Item -ItemType Directory -Path '~/OneDrive/Certifications/CKA/Homelab/Yolo lab - The very hard way' | Set-Location

# Download the project :
Set-ExecutionPolicy Bypass -Scope Process -Force 
[System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072 

$r='hyperv-vm-provisioning' 
Invoke-WebRequest -Uri 'https://github.com/schtritoff/hyperv-vm-provisioning/archive/master.zip' -UseBasicParsing -OutFile "$r.zip" 

Expand-Archive "$r.zip" -Force
Remove-Item "$r.zip" -Force

# Moving one directory up
Move-Item -Path '.\hyperv-vm-provisioning\hyperv-vm-provisioning-master\*' -Destination '.\hyperv-vm-provisioning\' -Force && Remove-Item '.\hyperv-vm-provisioning\hyperv-vm-provisioning-master\' -Force
```
The script will populate a cloud-init file, letting us the option to add a file containing our SSH public keys in order to generate the *authorized_keys* file on hosts.  
So let's create a key pair for our future Ansible account, and add the generated public key in a *pubkey* file, as well as my personnal public key :

```powershell
# Create the key pair for Ansible host (no passphrase for this lab)
ssh-keygen.exe -t ed25519 -C "ansible@homelab" -f './ansible' -N ""

# Add the Ansible and personal public keys in a "pubkeys" file
Get-Content -Path @("~/.ssh/id_rsa.pub", "./ansible.pub") >> pub_keys
```
<details>
<summary><strong>Note : </strong></summary>
I modified the original "New-HyperVCloudImageVM.ps1" behavior. It didn't support a multi-keys file for the "GuestAdminSshPubKeyFile" parameter.
So I modified the parameter's code section, where it populates the user-config file for cloud-init :  

```powershell
619     $(if (-not [string]::IsNullOrEmpty($GuestAdminSshPubKeyFile)) {
620     $keys = Get-Content -Path $GuestAdminSshPubKeyFile | Where-Object { $_.Trim() -ne "" }
621     $keyLines = $keys | ForEach-Object { "      - $_" }
622     "    ssh_authorized_keys:`n$($keyLines -join "`n")"
623     })
```

It : 
- reads the content of the path specified in the "GuestAdminSshPubKeyFile" if not empy
- filters out empty lines to avoid malformed YAML
- formats each SSH public key with proper YAML list indentation
- combines all keys into a single valid YAML block with the `ssh_authorized_keys:` header and correct line breaks
</details>



### 2 - Network setup :
```powershell
[string]$vSwitch = "Homelab" 
[string]$Nat = "NAT-Homelab"
[string]$Subnet = "192.168.33.0/24"
[string]$HostIP = "192.168.33.1"

# Create a new Internal vSwitch and give him its IP
New-VMSwitch -SwitchName $vSwitch -SwitchType Internal

New-NetIPAddress -IPAddress $HostIP -PrefixLength 24 -InterfaceIndex $(Get-NetAdapter | ?{$_.Name -eq "vEthernet ($vSwitch)"}).ifIndex

# Create a NAT rule to enable external communications
New-NetNat -Name $Nat -InternalIPInterfaceAddressPrefix $Subnet

# Enabling forwrding on the host's virtual interface, so it can act as a gateway. // Not necessary, Windows handles it automatically
# Set-NetIPInterface -InterfaceIndex $(Get-NetAdapter | ?{$_.Name -eq "vEthernet ($vSwitch)"}).ifIndex -Forwarding Enabled

```



### 3 - VM deployment

Now that we have the right tool to deploy the VMs and our network correctly configured, we can deploy the VMS :

```powershell
# Ensure that we're in the "hyperv-vm-provisioning" directory, containing all the required scripts. Exec this script with admin rights (sudo for Powershell works well now ;) )
Set-Location -Path ".\hyperv-vm-provisioning\"

# Define VMs configurations with objects  
$VMs = @(
    [pscustomobject]@{
        Name = "Ansible"
        IP = "192.168.33.10/24"
        Storage = "20GB"
        RAM = "2GB"
        User = "louis"
        Password = "P4ssw0rd"
    },

    [pscustomobject]@{
        Name = "Storage"
        IP = "192.168.33.11/24"
        Storage = "10GB" # OS disk, we'll add more data disks after
        RAM = "1GB"
        User = "louis"
        Password = "P4ssw0rd"
    },

    [pscustomobject]@{
        Name = "Master-01"
        IP = "192.168.33.12/24"
        Storage = "20GB"
        RAM = "4GB"
        User = "louis"
        Password = "P4ssw0rd"
    },

    [pscustomobject]@{
        Name = "Node-01"
        IP = "192.168.33.13/24"
        Storage = "20GB"
        RAM = "2GB"
        User = "louis"
        Password = "P4ssw0rd"
    },

    [pscustomobject]@{
        Name = "Node-02"
        IP = "192.168.33.14/24"
        Storage = "20GB"
        RAM = "2GB"
        User = "louis"
        Password = "P4ssw0rd"
    }
)

# Iterate through the objects to create the VMs  
$VMs | %{
    .\New-HyperVCloudImageVM.ps1 -VMProcessorCount 2 `
        -VMMemoryStartupBytes $_.RAM `
        -VHDSizeBytes $_.Storage `
        -VMName $_.Name `
        -ImageVersion "24.04" `
        -VMGeneration 2 `
        -KeyboardLayout "fr" `
        -VMMachine_StoragePath "D:\HyperV" `
        -NetAddress $_.IP `
        -NetNetwork "192.168.33.0" `
        -NetGateway "192.168.33.1" `
        -NetConfigType v2 `
        -VirtualSwitchName Homelab `
        -GuestAdminUsername $_.User `
        -GuestAdminPassword $_.Password `
        -GuestAdminSshPubKeyFile "..\pub_keys"
} 

# Add the data disks to Storage
$StoragePath = "D:\HyperV\Storage"
1..4 | % {
    $vhd = "$StoragePath\Data-Disk-$_.vhdx"
    New-VHD -Path $vhd -SizeBytes 10GB -Dynamic
    Add-VMHardDiskDrive -VMName "Storage" -Path $vhd
}
```

**VMs summary :**

| Name | IP | CPU | RAM | Storage |
|---|---|---|---|---|
| Ansible | 192.168.33.10 | 2 vCPU | 2 GB | 20 GB (OS) |
| Storage | 192.168.33.11 | 2 vCPU | 1 GB | 10 GB (OS) + 4x 10 GB (data) |
| Master-01 | 192.168.33.12 | 2 vCPU | 4 GB | 20 GB (OS) |
| Node-01 | 192.168.33.13 | 2 vCPU | 2 GB | 20 GB (OS) |
| Node-02 | 192.168.33.14 | 2 vCPU | 2 GB | 20 GB (OS) |

### 4 - VM Snapshots

Now that all our VMs are created and ready to be martyred, that'd be a good idea to snapshot them.

```powershell
$vms = Get-VM -Name "Ansible","Master*","Node*","Storage"
$vms | Stop-VM

$vms | %{Checkpoint-VM -Name $_.Name -SnapshotName "clean_vm_$(Get-Date -Format 'yyyy-MM-dd')"}
```

