# Aurora Technologies : infrastructure réseau sécurisée

Projet d'intégration du cours 420-PRJ-OS, Collège O'Sullivan de Montréal (automne 2026), réalisé par Franck Dylan. Il consiste à concevoir, déployer et sécuriser le réseau d'Aurora Technologies, la PME du scénario du cours, puis à le relier à un serveur dans Microsoft Azure.

Huit machines virtuelles composent l'infrastructure : sept dans VMware Workstation et une dans Azure. Toutes les étapes sont documentées dans le [rapport complet](https://github.com/FDylan19/projet-aurora-infrastructure-securisee/releases/tag/v1.0), avec 668 captures d'écran.

## Contexte

Aurora Technologies est une PME québécoise spécialisée en connectivité et en services numériques pour les entreprises situées en régions éloignées. Le mandat demande un réseau réparti en trois zones : un réseau local (LAN), une zone démilitarisée (DMZ) et un accès distant par VPN. Un volet cloud hybride sur Azure s'ajoute à l'ensemble.

Les exigences et ce qui les couvre :

| Domaine | Exigence | Machines |
|---|---|---|
| Annuaire et services | Active Directory, DNS et DHCP redondants, unités d'organisation, GPO | HERMES, FREYA |
| Poste client | Poste joint au domaine, GPO appliquées | SIGRID |
| Administration | Poste d'administration, accès SSH aux serveurs | LOKI |
| Sécurité périmétrique | Pare-feu à refus par défaut, journalisation, NAT, DNAT | THOR |
| Accès distant | VPN OpenVPN vers le LAN et la DMZ | THOR |
| Services exposés | Serveur Web HTTP et HTTPS en DMZ, site public et intranet | HEIMDALL |
| Détection | Honeypot simulant SSH, HTTP, RDP et SMB | VALHALLA |
| Cloud hybride | Machine Azure reliée au réseau par VPN | ODIN-AZURE, THOR |

## Architecture

THOR est le pare-feu et le routeur central. Il relie le LAN, la DMZ, les clients VPN, la sortie Internet par NAT et le tunnel vers Azure.

```mermaid
flowchart TB
    NET(("Internet"))
    CLIENT["Client VPN<br/>10.10.30.0/24"]
    AZ["ODIN-AZURE<br/>Azure, 10.8.0.1"]
    THOR["THOR<br/>pare-feu, NAT, OpenVPN<br/>10.10.10.1 et 10.10.20.1"]

    NET --- THOR
    CLIENT -- "OpenVPN, UDP 1194" --- THOR
    AZ -- "tunnel OpenVPN 10.8.0.0/24" --- THOR

    subgraph LAN["LAN 10.10.10.0/24"]
        HERMES["HERMES<br/>AD, DNS, DHCP<br/>10.10.10.10"]
        FREYA["FREYA<br/>AD, DNS, DHCP<br/>10.10.10.11"]
        SIGRID["SIGRID<br/>Windows 10<br/>DHCP"]
        LOKI["LOKI<br/>Kali Linux<br/>10.10.10.20"]
        VALHALLA["VALHALLA<br/>honeypot<br/>10.10.10.99"]
    end

    subgraph DMZ["DMZ 10.10.20.0/24"]
        HEIMDALL["HEIMDALL<br/>Apache HTTPS<br/>10.10.20.10"]
    end

    THOR --- LAN
    THOR --- DMZ
```

| Machine | Rôle | Système | Réseau |
|---|---|---|---|
| HERMES | Contrôleur de domaine, DNS, DHCP | Windows Server 2022 | LAN, 10.10.10.10 |
| FREYA | Contrôleur secondaire, DNS, DHCP | Windows Server 2022 | LAN, 10.10.10.11 |
| SIGRID | Poste client | Windows 10 Pro | LAN, DHCP (10.10.10.50 à 150) |
| LOKI | Administration réseau | Kali Linux | LAN, 10.10.10.20 |
| VALHALLA | Honeypot | Debian 12 | LAN, 10.10.10.99 |
| THOR | Pare-feu, routeur, NAT, VPN | Ubuntu Server 24.04 | NAT, LAN (10.10.10.1), DMZ (10.10.20.1) |
| HEIMDALL | Serveur Web | Ubuntu Server 24.04 | DMZ, 10.10.20.10 |
| ODIN-AZURE | Serveur OpenVPN dans le cloud | Ubuntu Server 24.04 sur Azure | North Central US, tunnel 10.8.0.1 |

Le domaine Active Directory est `corp.aurora-tech.net`. Les sites Web utilisent la zone DNS `aurora-tech.net`. Le pool d'adresses des clients VPN est 10.10.30.0/24, et le tunnel vers Azure utilise 10.8.0.0/24.

## Technologies

VMware Workstation, Windows Server 2022, Windows 10 Pro, Active Directory, DNS, DHCP en basculement, stratégies de groupe (GPO), Ubuntu Server 24.04, Debian 12, Kali Linux, Netplan, nftables, OpenVPN avec Easy-RSA, Apache2, OpenSSL, OpenCanary, Samba, Microsoft Azure.

## Travaux réalisés

### Active Directory, DNS et DHCP (HERMES et FREYA)

HERMES est le contrôleur de domaine d'une nouvelle forêt, `corp.aurora-tech.net`, avec DNS intégré. FREYA est promue contrôleur supplémentaire avec catalogue global. La réplication est validée avec `repadmin /replsummary`. Le DHCP fonctionne en basculement entre les deux serveurs, en équilibrage de charge 50/50 avec authentification des messages. Cinq unités d'organisation sont créées : Direction, Bureau, TI, Route et Postes.

### Stratégies de groupe

Quatre GPO s'appliquent. La Default Domain Policy verrouille un compte après 3 tentatives. Une GPO limite les postes (stockage amovible refusé, Windows Installer désactivé, pare-feu activé). Une autre limite les utilisateurs (Panneau de configuration et registre bloqués, réglages d'Edge). Une dernière réserve le Bureau à distance au groupe `GG-TI`, depuis le LAN seulement.

### Poste client et administration (SIGRID et LOKI)

SIGRID obtient son adresse par DHCP et rejoint le domaine. Avec un utilisateur de l'OU Bureau, les restrictions s'appliquent. LOKI sert de poste de rebond SSH vers THOR, HEIMDALL et VALHALLA, et de poste de test avec nmap, rsync et smbclient.

### Pare-feu, routage et NAT (THOR)

THOR a trois cartes réseau (NAT, LAN, DMZ), configurées avec Netplan. Une table nftables applique un masquerade pour la sortie Internet. Le pare-feu refuse tout par défaut sur les chaînes input et forward. Il autorise seulement les flux prévus, journalise les paquets refusés (10 par minute au maximum) et redirige les ports 80 et 443 vers HEIMDALL par DNAT. Un scan nmap depuis LOKI confirme que seul le port 22 est ouvert.

### Serveur Web en DMZ (HEIMDALL)

Apache2 héberge deux sites virtuels, `www.aurora-tech.net` (public) et `intranet.aurora-tech.net`, en HTTP et en HTTPS avec des certificats OpenSSL auto-signés. Les noms sont résolus par la zone DNS créée sur HERMES.

### Accès distant (OpenVPN sur THOR)

Easy-RSA fournit une autorité de certification interne, un certificat serveur et un certificat client. Le serveur écoute en UDP sur le port 1194 avec `tls-crypt`, attribue le pool 10.10.30.0/24 et pousse les routes vers le LAN et la DMZ. Le client se connecte depuis un PC Windows et reçoit l'adresse 10.10.30.6.

### Honeypot (VALHALLA)

OpenCanary 0.9.10 simule un SSH, un portail HTTP qui imite une interface NAS, un RDP et un partage SMB. Le partage est fourni par Samba et contient un fichier appât. Le SSH d'administration est déplacé sur le port 2222 pour libérer le port 22. Une tâche cron `@reboot` relance les services au démarrage.

### Volet cloud (ODIN-AZURE)

Une machine Ubuntu Server 24.04 dans Azure joue le rôle de serveur OpenVPN. THOR s'y connecte comme client : c'est un tunnel inversé. Le groupe de sécurité réseau d'Azure bloque tout par défaut, ouvre le port 1194 en UDP, et limite le SSH à une seule adresse source. Le tunnel est installé comme service (`openvpn-client@odin`) et survit au redémarrage de THOR.

## Mesures de sécurité

| Couche | Mesure | Machines |
|---|---|---|
| Périmètre | Refus par défaut, journalisation, filtrage par zone | THOR |
| Accès distant | OpenVPN avec certificats et `tls-crypt` | THOR |
| Cloud | Tunnel inversé, SSH limité à une adresse, seul le port UDP 1194 ouvert à tous | ODIN-AZURE, THOR |
| Authentification | Verrouillage après 3 échecs, GPO de restriction | HERMES, SIGRID |
| Contrôle d'accès | Bureau à distance réservé au groupe GG-TI et au LAN | HERMES, SIGRID |
| Disponibilité | Deux contrôleurs de domaine, DHCP en basculement | HERMES, FREYA |
| Segmentation | DMZ isolée, services exposés limités aux ports 80 et 443 | THOR, HEIMDALL |
| Chiffrement | HTTPS avec certificats auto-signés | HEIMDALL |
| Détection | Honeypot multi-services avec journalisation | VALHALLA |

## Problèmes rencontrés et solutions

Voici les problèmes les plus marquants.

| Problème | Cause | Solution |
|---|---|---|
| HERMES s'éteint toutes les 15 minutes | Période d'évaluation de Windows Server expirée | `slmgr /rearm`, puis redémarrage |
| Pas de DNS ni d'Internet depuis LOKI | Conflit d'adresse avec la carte hôte VMware sur 10.10.10.1 | Décocher « Connect a host virtual adapter » sur VMnet2 et VMnet3 |
| OpenCanary lancé avec le mauvais Python | `sudo` ignore le PATH de l'environnement virtuel | `sudo env "PATH=$PATH" ...` |
| Adresse 10.10.10.99 dans la plage DHCP | Exclusion non prévue | Plage d'exclusion, répliquée vers FREYA |
| Réglages d'Edge absents des GPO | Modèles d'administration non inclus dans Windows Server | Import dans le Central Store (214 à 217 éléments) |
| RDP refusé malgré le droit d'ouverture de session | Utilisateur absent du groupe local « Utilisateurs du Bureau à distance » | Groupes restreints dans la GPO |
| Déploiement refusé en Canada East | Politique de l'abonnement Azure | Région North Central US, taille B2ats_v2 |
| Tunnel perdu au redémarrage de THOR | Tunnel lancé à la main | Service `openvpn-client@odin` |

## Tests et validation

19 tests sur 20 sont validés. Parmi eux :

- réplication Active Directory sans échec entre HERMES et FREYA ;
- basculement DHCP réel : HERMES éteint, FREYA attribue l'adresse ;
- verrouillage d'un compte après 3 mots de passe erronés ;
- pare-feu : seul le SSH est ouvert, le reste est filtré et journalisé ;
- pages HTTP et HTTPS de HEIMDALL affichées depuis le LAN, le VPN et l'extérieur ;
- client VPN connecté, ping vers LOKI avec un TTL de 63 (le paquet traverse THOR) ;
- honeypot : connexions SSH, HTTP, RDP et SMB détectées dans le journal ;
- RDP accepté pour un membre de `GG-TI`, refusé pour un autre utilisateur ;
- tunnel vers ODIN-AZURE : ping d'environ 26 ms, SSH et service permanent.

Le test non réalisé est le RDP depuis LOKI : le client graphique n'a pas pu être installé à cause d'un conflit de dépendances avec le bureau Kali. Le test a été fait depuis HERMES, sur le même LAN.

## Limites connues

- Seule THOR atteint Azure. Le LAN n'est pas routé vers 10.8.0.0/24, et aucun service Web n'est documenté sur ODIN-AZURE.
- Aucune capture n'a été prise de HERMES éteint pendant le test de basculement DHCP.
- Les certificats HTTPS sont auto-signés, donc les navigateurs affichent un avertissement.
- Windows Server est en période d'évaluation, avec un nombre limité de réinitialisations.
- ODIN-AZURE est arrêtée depuis la présentation, pour préserver le crédit de l'abonnement Azure for Students.

Pistes d'amélioration : sauvegarde des contrôleurs de domaine, centralisation des journaux (honeypot compris), certificats d'une autorité reconnue, SSH par clés, routage du LAN vers Azure.

## Rapport complet

Le [rapport complet (PDF)](https://github.com/FDylan19/projet-aurora-infrastructure-securisee/releases/tag/v1.0) contient la procédure pas à pas, les 668 captures, les tests et les problèmes en détail.

| Sujet | Sections du rapport |
|---|---|
| Environnement de virtualisation | 7.1 |
| HERMES, FREYA et DHCP en basculement | 7.2 à 7.11 |
| Stratégies de groupe | 7.12 |
| SIGRID et LOKI | 7.13 et 7.14 |
| THOR | 7.15, 8.1 à 8.3 |
| HEIMDALL | 8.4 à 8.8 |
| OpenVPN | 8.9 et 8.10 |
| VALHALLA | 8.11 |
| GPO Edge et RDP | 8.12 à 8.15 |
| Tests et validation | 8.16 |
| ODIN-AZURE | 8.17 |

## Auteur

Franck Dylan, étudiant en sécurité et réseaux informatiques, Collège O'Sullivan de Montréal.
