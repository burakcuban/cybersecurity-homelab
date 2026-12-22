# Proxmox VE Configuration

Configuration de l'hyperviseur **Proxmox VE 9.2.3** servant de base au laboratoire de cybersécurité.

## Réseau virtuel
- **Bridge principal :** `vmbr1` (VLAN aware activé)
- **Segmentation :** VLAN 20 (`LAB_VMs`) pour isoler les machines virtuelles du lab derrière OPNsense

## Inventaire des Machines Virtuelles
| VM ID | Nom | Rôle | Interface / VLAN | Ressources |
| :--- | :--- | :--- | :--- | :--- |
| 101 | OPNsense1 | Firewall / Routeur / VPN | WAN + LAN (`vmbr1`) | FreeBSD |
| 102 | SplunkVM | Instance Splunk (secondaire/test) | `vmbr1` | Linux |
| 103 | WindowsVM2 | Poste client de test | `vmbr1` | Windows |
| 104 | Ubuntu | Splunk Enterprise (SIEM) | `vmbr1`, `tag=20` | Ubuntu Server (`192.168.21.20`) |
| 105 | DC01-WinServer | Contrôleur de domaine / DNS | `vmbr1`, `tag=20` | Windows Server 2022, 4 Go RAM, 2 vCPU, 64 Go (`192.168.21.10`) |

## Bonnes pratiques appliquées
- Isolation du trafic des VMs via **VLAN tagging (802.1Q)** sur `vmbr1`.
- Accès d'administration Proxmox maintenu sur le réseau de gestion (`192.168.1.10:8006`).
