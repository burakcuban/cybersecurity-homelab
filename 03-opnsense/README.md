# OPNsense Firewall & VPN Configuration

Documentation du pare-feu **OPNsense (VM 101)** assurant le routage, la segmentation VLAN, le NAT et l'accès distant sécurisé via WireGuard VPN.

## Interfaces & Plan d'adressage
- **WAN :** `192.168.1.207` (réseau domestique)
- **LAN / VLAN 20 (`LAB_VMs`) :** `192.168.21.1/24` (passerelle des VMs du lab)
- **WireGuard (`wg0`) :** `10.10.10.1/24` (port UDP `51820`)

## Règles de Pare-feu & NAT
- **Outbound NAT :** Mode automatique (ou hybride) pour traduire le trafic sortant de `192.168.21.0/24` vers l'interface `WAN`.
- **Règles LAN / VLAN 20 :**
  - Autorisation du trafic sortant (`Pass`, IPv4 `*`, Source `LAN net` / `VLAN20 net`, Destination `any`) pour la mise à jour des systèmes et le déploiement des outils.
  - Bonnes pratiques : restriction ultérieure de l'accès Internet sortant du contrôleur de domaine (`DC01`).
- **Port Forward (Destination NAT) :**
  - Redirection du port TCP `8000` (interface WAN) vers `192.168.21.20:8000` pour l'accès à l'interface Web de Splunk depuis le poste d'administration.

## Sécurité & Confidentialité
- Aucun export brut `config.xml` ni aucune clé privée WireGuard ne sont publiés dans ce dépôt (exclus via `.gitignore`).
