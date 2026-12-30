# PVE Manager for Proxmox — Guide utilisateur

[🇬🇧 English](../index.md) • [🇫🇷 Français](index.md) • [🏠 Accueil](../../README.md)

Bienvenue dans le guide utilisateur officiel de **PVE Manager for Proxmox**. Cette documentation vous accompagne étape par étape pour connecter vos serveurs Proxmox VE (PVE) et Proxmox Backup Server (PBS), créer des machines virtuelles (QEMU) et des conteneurs LXC, administrer vos ressources et exploiter les fonctionnalités avancées de l’application.

---

## 📚 Sommaire du guide

| Chapitre | Ce que vous allez apprendre |
| :--- | :--- |
| **[1. Démarrage & Ajout de serveur](getting-started-servers.md)** | Mode Démo, découverte LAN, API Token vs Mot de passe + 2FA, épinglage TLS, SSH & Bastion (Jump Host), routage Fallback/Wi-Fi/VPN, Cloudflare Zero Trust, mTLS, Wake-on-LAN et export/import chiffré. |
| **[2. Création de VM (QEMU) & Conteneurs LXC](create-vm-lxc.md)** | Parcours détaillé de l’assistant VM en 8 étapes, de l’assistant LXC en 6 étapes, recettes Windows 11 & Docker, téléchargement d’ISO/templates en direct et comparatif VM vs LXC. |
| **[3. Gestion des ressources (Guests, Cluster, Stockage & Réseau)](resource-management.md)** | Édition CPU/RAM, disques (Redimensionnement & Déplacement), points de montage LXC, passthrough PCI/GPU & USB, modifications en attente (*Pending Changes*), Cloud-Init, Snapshots, HA/Failover/Drain, ZFS/Ceph/SMART, SDN & Pare-feu. |
| **[4. Consoles, PBS, Alertes, Widgets & Sécurité](advanced-features.md)** | Terminal SSH, consoles noVNC/SPICE/xterm.js, explorateur de fichiers SFTP, Proxmox Backup Server (PBS), widgets Glance, alertes en arrière-plan & webhooks, verrouillage biométrique et cache hors-ligne. |

---

## 💎 Free vs Pro en un coup d’œil

**PVE Manager for Proxmox** repose sur un modèle **sans abonnement** : une version gratuite permanente pour gérer votre homelab au quotidien, et un **achat unique Pro à vie** (compatible avec la Bibliothèque famille Google Play).

| Domaine fonctionnel | Version Gratuite (à vie) | Licence Pro (achat unique) |
| :--- | :--- | :--- |
| **Mode Démo** | Environnement simulé PVE + PBS complet | Environnement simulé PVE + PBS complet |
| **Serveurs Proxmox VE** | **1 serveur PVE** (vue complète du cluster et de ses nœuds) | **Serveurs PVE illimités** + Vue d’ensemble de la flotte |
| **Proxmox Backup Server (PBS)** | Aperçu en Mode Démo uniquement | **Serveurs PBS illimités** (datastores, sauvegardes, jobs, restauration guidée) |
| **Création de VM & LXC** | Assistants complets VM (8 étapes) et LXC (6 étapes) | Assistants complets VM (8 étapes) et LXC (6 étapes) |
| **Cycle de vie & Monitoring Guest** | Start, Stop, Shutdown, Reboot, actions par lot, clone, snapshots, sauvegardes locales, métriques en direct | Toutes les actions Gratuites + **Migration inter-nœuds**, **Surveillance Guest**, **Déverrouillage forcé**, **Accès Web UI rapide** |
| **Édition matérielle & config Guest** | Consultation en lecture seule du matériel, réseau, pare-feu et options | **Édition complète** : CPU/RAM, disques (Resize & Move Disk), montages/périphériques LXC, passthrough PCI/USB, Cloud-Init, Pare-feu, Options, Notes, annulation des *Pending Changes* |
| **Terminal SSH hôte** | Terminal Bash SSH natif complet & capteurs | SSH hôte + **Consoles Guest** (`noVNC`, `SPICE`, `xterm.js`) |
| **Opérations Cluster & Nœuds** | Tableau de bord, métriques, services, journaux, mises à jour APT | Tout le Gratuit + **Node Drain**, **Simulateur de bascule (Failover)**, **Runbooks santé**, **Audit d’accès** |
| **Édition Stockage & Réseau** | Consultation ZFS, Ceph, disques SMART, bridges, SDN, Pare-feu & Ping | **Édition complète** : configuration stockage, tâches `vzdump`, scrub ZFS/Ceph, bridges Linux (`ifupdown2`), règles SDN & Pare-feu |
| **Automatisation, Widgets & Sauvegarde** | Seuils visuels d’alertes dans l’application | **Notifications en arrière-plan (WorkManager) & Webhooks**, **Widgets d’écran d’accueil Glance**, **Export/Import chiffré de la config** |

---

## 🔒 Architecture 100 % locale (Zero-Cloud)

Chaque requête API, session SSH ou transfert SFTP s’effectue **directement entre votre appareil Android et votre infrastructure Proxmox**. Vos mots de passe, tokens API, clés privées SSH et certificats PKCS#12 restent chiffrés localement grâce au **Keystore Android**.

---

## 🧭 Accès rapide

- **Première utilisation ?** Commencez par [Démarrage & Ajout de serveur](getting-started-servers.md).
- **Prêt à déployer une machine ?** Passez à [Création de VM & Conteneurs LXC](create-vm-lxc.md).
- **Besoin d’ajuster le matériel ou le cluster ?** Consultez [Gestion des ressources](resource-management.md).
- **Envie d’exploiter consoles, PBS ou widgets ?** Ouvrez [Consoles, PBS, Alertes, Widgets & Sécurité](advanced-features.md).
