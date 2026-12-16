# CCNA-TOPICS-LAB
Here is a Packet Tracer Lab which include most of the "CCNA Exam 200-301 1.1v" topics.

# 🛡️ CCNA 200-301 Secured Enterprise & WAN Lab (Cisco Packet Tracer)

<p align="center">
  <b>Laboratoire réseau multi-VLAN complet : Router-on-a-Stick, OSPF, NAT/PAT, route flottante, sécurité L2 (Port Security, DHCP Snooping, BPDU Guard), SSHv2, et ACL</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Certification-CCNA%20200--301-1B9AAA?style=for-the-badge" alt="CCNA 200-301" />
  <img src="https://img.shields.io/badge/Simulator-Cisco%20Packet%20Tracer-049FD9?style=for-the-badge" alt="Packet Tracer" />
  <img src="https://img.shields.io/badge/Layers-L2%20%7C%20L3%20%7C%20Security%20%7C%20WAN-2E7D32?style=for-the-badge" alt="Layers" />
  <img src="https://img.shields.io/badge/Status-Verified%20%26%20Saved-0A5C36?style=for-the-badge" alt="Status" />
</p>

---

## 🎯 Objectifs pédagogiques & périmètre CCNA 200-301

Ce laboratoire a été conçu dès le départ comme un **fil rouge transversal CCNA 200-301**, réunissant dans une même topologie les grands piliers de la commutation, du routage, de la connectivité IPv4/IPv6 et de la sécurisation d'infrastructure :

- **Commutation & Redondance L2 :** VLANs (`10`, `20`, `30`, `99`, `999`), agrégation de liens **LACP (`Port-channel1` en mode `active`)**, **Rapid-PVST** (`SW1` en priorité `24576`), VLAN natif dédié (`999`) et mise en `shutdown` + isolation des ports inutilisés.
- **Sécurité Couche 2 :** **Port Security (`sticky`)**, **BPDU Guard**, **PortFast**, **DHCP Snooping** (avec ports de confiance `trust` délimités) et désactivation/isolation des ports non utilisés.
- **Routage Inter-VLAN, Dynamique & Résilience L3 :** **Router-on-a-Stick** sur `R1`, routage dynamique **OSPF** en Area `0` entre `R1` et `R2`, **NAT/PAT** et route statique flottante (`AD 150`) vers `198.51.100.1/32`.
- **Sécurisation du plan de gestion & ACLs :** **SSHv2** (`transport input ssh`), authentification locale (`username ... secret`), bannières d'avertissement, chiffrement des mots de passe et **ACL standard `VTY-SSH`** restreignant l'administration au poste de gestion (`10.10.99.2`).
- **Adressage IPv6 partiel :** présence d'adressage IPv6 sur la branche WAN/boucle locale de `R2` (`2001:DB8:12::2/64` sur `Gi0/1` et `2001:DB8:100::1/64` sur `Loopback0`), illustrant une cohabitation/transition progressive IPv4/IPv6 en laboratoire.

---

## 🗺️ Plan d'adressage & VLANs

### Architecture des VLANs

| VLAN ID | Rôle / Segment | Sous-réseau IPv4 | Passerelle / Remarques |
| :---: | :--- | :--- | :--- |
| **10** | Réseau utilisateurs / Data | `10.10.10.0/24` | `10.10.10.1` (`R1 Gi0/0.10`) — DHCP / Data |
| **20** | Réseau Voix / Téléphonie IP | `10.10.20.0/24` | `10.10.20.1` (`R1 Gi0/0.20`) — Voice VLAN |
| **30** | Réseau secondaire / Segment dédié | `10.10.30.0/24` | `10.10.30.1` (`R1 Gi0/0.30`) |
| **99** | **Management (Out-of-Band / Admin)** | `10.10.99.0/24` | `10.10.99.1` (`R1 Gi0/0.99`) — Accès admin |
| **999** | **Native / Blackhole (Ports inutilisés)** | Non routé | VLAN natif trunks & ports coupés (`shutdown`) |

### Équipements, interfaces & adressage

| Équipement | Interface | Adresse IPv4 | Adressage IPv6 | Rôle & Fonctions |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | `Gi0/0.10`, `.20`, `.30`, `.99` | `10.10.10.1`, `20.1`, `30.1`, `99.1` (`/24`) | — | Router-on-a-Stick, passerelles VLANs & NAT/PAT |
| **R1** | `Gi0/1` | `172.16.12.1/30` | — | Lien WAN vers `R2`, OSPF, NAT/PAT & route flottante (`AD 150`) |
| **R2** | `Gi0/1` | `172.16.12.2/30` | `2001:DB8:12::2/64` | Lien WAN vers `R1`, OSPF Area `0` & IPv6 partiel |
| **R2** | `Loopback0` | `198.51.100.1/24` | `2001:DB8:100::1/64` | Réseau distant simulé (`passive-interface` OSPF) |
| **SW1** | `Vlan99` | `10.10.99.3/24` (GW `10.10.99.1`) | — | Interface de gestion SSH + root priority `24576` |
| **SW1** | `Po1` (`Fa0/1–Fa0/2`) | Trunk (`999` natif, `10,20,30,99,999`) | — | Agrégation LACP `active` vers `SW2` |
| **SW2** | `Vlan99` | `10.10.99.4/24` (GW `10.10.99.1`) | — | Interface de gestion SSH |
| **SW2** | `Po1` (`Fa0/1–Fa0/2`) | Trunk (`999` natif, `10,20,30,99,999`) | — | Agrégation LACP `active` vers `SW1` |
| **Admin PC** | Port `Fa0/4` (`SW2`) | `10.10.99.2/24` (GW `10.10.99.1`) | — | **Unique poste autorisé** en SSH (`VTY-SSH`) |

---

## 🧩 Concepts CCNA couverts en détail

### 1. Commutation, VLANs, Trunks & Redondance (`SW1` & `SW2`)
- **VLANs & Router-on-a-Stick (R-o-a-S) :** séparation des domaines de broadcast (`10`, `20`, `30`, `99`, `999`) et routage inter-VLAN assuré par les sous-interfaces 802.1Q de `R1`.
- **Agrégation de liens LACP (`EtherChannel`) :** `Port-channel1` configuré en mode `active` sur `Fa0/1–Fa0/2` avec autorisation explicite des VLANs `10,20,30,99,999`.
- **VLAN natif `999` & Spanning Tree (`Rapid-PVST`) :** le VLAN natif `999` évite de transporter du trafic non tagué sur le VLAN `1` ou un VLAN utilisateur ; `Rapid-PVST` assure une convergence rapide avec une priorité ajustée (`24576`) sur `SW1`.

### 2. Sécurité Couche 2 & DHCP
- **Port Security (`sticky`) :** apprentissage et mémorisation des adresses MAC légitimes (`switchport port-security mac-address sticky`), avec réaction `shutdown` (comportement par défaut IOS) en cas de violation.
- **PortFast & BPDU Guard :** accélération de la mise en service des ports d'accès vers les équipements finaux (`spanning-tree portfast`) couplée à `spanning-tree bpduguard enable` pour bloquer tout BPDUs inattendu.
- **DHCP & DHCP Snooping :** activation de `ip dhcp snooping` sur les VLANs `10,20,30`, en limitant `ip dhcp snooping trust` aux interfaces amont/trunks afin de prévenir les faux serveurs DHCP (*Rogue DHCP servers*) et l'usurpation d'adresses IP/MAC.
- **Hygiène des ports :** tous les ports inutilisés sont placés en `switchport mode access`, assignés au VLAN `999` et désactivés (`shutdown`).

### 3. Routage OSPF, NAT/PAT, Route flottante & IPv6 partiel
- **OSPF (Area `0`) :** échange de routes entre `R1` et `R2` (`router ospf 1`), avec `Loopback0` déclarée en `passive-interface` sur `R2` pour éviter l'envoi de paquets Hello OSPF sur l'interface de boucle.
- **NAT/PAT :** traduction des adresses privées internes vers l'extérieur via `R1` afin de permettre l'accès aux ressources distantes/WAN depuis les réseaux internes.
- **Route statique flottante (`AD 150`) :** route de secours configurée sur `R1` vers `198.51.100.1/32` avec une distance administrative supérieure (`150`) à celle d'OSPF (`110`), prenant le relais uniquement si la route OSPF principale disparaît.
- **Adressage IPv6 partiel :** `R2` intègre déjà un adressage IPv6 (`2001:DB8:12::2/64` et `2001:DB8:100::1/64`), posant les bases d'une extension IPv6 de bout en bout dans les futures évolutions du lab.

### 4. Sécurisation d'accès (`SSHv2`) & Filtrage par ACL
- **SSHv2 uniquement :** `ip ssh version 2` et `transport input ssh` sur les lignes VTY, avec authentification locale (`login local`) et mots de passe chiffrés (`service password-encryption` + `secret`).
- **ACL `VTY-SSH` :** ACL standard (`permit host 10.10.99.2`) appliquée en entrée (`access-class VTY-SSH in`) sur les VTY de `R1`, `R2`, `SW1` et `SW2` pour interdire l'administration depuis les VLANs utilisateurs (`10`, `20`, `30`).

---

![Topologie Packet Tracer](CCNA-TOPICS-LAB.png)

---

## 🔑 Identifiants d'accès & entraînement

Ce lab est prêt à être ouvert dans Packet Tracer pour tester des pannes, modifier des règles ou s'entraîner au dépannage CCNA :

| Type d'accès | Identifiant / Cible | Mot de passe | Remarques |
| :--- | :--- | :--- | :--- |
| **Mode privilégié (`enable`)** | Tous les équipements (`R1`, `R2`, `SW1`, `SW2`) | `Cisco123!` | Passage en mode `enable` |
| **SSH (`R1`, `SW1`, `SW2`)** | Utilisateur : `admin` | `Admin` | Autorisé uniquement depuis `10.10.99.2` |
| **SSH (`R2`)** | Utilisateur : `Admin` *(majuscule)* | `Admin` | Autorisé uniquement depuis `10.10.99.2` |

> 🧪 **Idées de scénarios d'entraînement :**
> - Tester une connexion `ssh` depuis un PC utilisateur (`10.10.10.x`, `20.x` ou `30.x`) vers `SW1`, `SW2`, `R1` ou `R2` pour vérifier le blocage par `VTY-SSH`, puis tester depuis `10.10.99.2`.
> - Débrancher ou changer l'adresse MAC d'un hôte sur un port sécurisé pour observer l'`err-disabled` lié au **Port Security** ou au **BPDU Guard**, puis pratiquer la récupération (`shutdown` / `no shutdown`).
> - Couper temporairement le lien ou la route OSPF principale pour observer le basculement sur la **route flottante (`AD 150`)**.

---

## 🧪 Commandes de vérification & tests

### Depuis le poste d'administration (`10.10.99.2`)
```bash
ssh -l admin 10.10.99.3     # Connexion SSH vers SW1
ssh -l admin 10.10.99.4     # Connexion SSH vers SW2
ssh -l admin 10.10.99.1     # Connexion SSH vers R1
ssh -l Admin 172.16.12.2    # Connexion SSH vers R2 (compte 'Admin' avec majuscule)
