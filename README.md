# Cybersecurity Home Lab

Environnement de laboratoire segmenté hébergé sur **Proxmox VE**, sécurisé par **OPNsense** (VLANs & WireGuard VPN), avec contrôleur de domaine **Active Directory (DC01)** et **Splunk Enterprise** pour la collecte et l'analyse de logs (SIEM).

## Architecture Réseau
- **Hyperviseur :** Proxmox VE (`vmbr1`, VLAN aware)
- **Pare-feu / Routeur :** OPNsense (`WAN: 192.168.1.207`, `LAN: 192.168.21.1/24`)
- **VLANs :** VLAN 20 (`LAB_VMs`)
- **VPN :** WireGuard (`10.10.10.1/24`)

## Machines Virtuelles
| ID | Nom | OS | IP | Rôle |
| :--- | :--- | :--- | :--- | :--- |
| 101 | OPNsense | FreeBSD / OPNsense | 192.168.21.1 | Firewall / NAT / VPN |
| 104 | Ubuntu | Ubuntu Server | 192.168.21.20 | Splunk Enterprise (SIEM) |
| 105 | DC01 | Windows Server 2022 | 192.168.21.10 | Active Directory / DNS |
