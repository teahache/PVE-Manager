# 2. Création de VM (QEMU) & Conteneurs LXC

[🇬🇧 English](../create-vm-lxc.md) • [🇫🇷 Français](create-vm-lxc.md) • [📚 Sommaire](index.md)

PVE Manager intègre deux assistants guidés complets reprenant toute la richesse de Proxmox VE : un **assistant Machine Virtuelle (QEMU) en 8 étapes** et un **assistant Conteneur LXC en 6 étapes**, avec téléchargement d’ISO/templates en direct et suivi de progression temps réel.

---

## 💎 Free vs Pro — Création de VM et LXC

| Fonctionnalité | Version Gratuite | Licence Pro |
| :--- | :---: | :---: |
| **Assistant de création VM (QEMU) en 8 étapes** | ✅ Inclus | ✅ Inclus |
| **Assistant de création Conteneur LXC en 6 étapes** | ✅ Inclus | ✅ Inclus |
| **Catalogue ISO intégré & téléchargement par URL directe** | ✅ Inclus | ✅ Inclus |
| **Catalogue de templates LXC chargé en direct depuis le nœud** | ✅ Inclus | ✅ Inclus |
| **Édition matérielle / config après création** | ❌ *(Lecture seule)* | ✅ Inclus |
| **Consoles Guest après création (noVNC / SPICE / xterm)** | ❌ *(SSH hôte uniquement)* | ✅ Inclus |

> **Conseil :** Les deux assistants de création sont **100 % gratuits** sur votre serveur Proxmox VE. Si vous utilisez la version gratuite, prenez soin de dimensionner correctement CPU, RAM, disques et réseau dès l’assistant.

---

## 🤔 VM (QEMU) ou Conteneur LXC — Que choisir ?

| Critère | Machine Virtuelle (QEMU/KVM) | Conteneur LXC |
| :--- | :--- | :--- |
| **Isolation & Noyau** | Virtualisation matérielle complète avec son propre noyau OS | Partage le noyau Linux de l’hôte Proxmox (très léger) |
| **OS pris en charge** | Linux, Windows 10/11/Server, BSD, appliances (OPNsense, TrueNAS) | Distributions Linux uniquement (Debian, Ubuntu, Alpine, Rocky…) |
| **Performance & Empreinte** | Consommation RAM/CPU plus élevée | Vitesse quasi native, démarrage en quelques secondes, faible RAM |
| **Idéal pour** | Windows, pare-feu/routeurs, Docker avec isolation noyau complète, passthrough PCI/GPU | Services Linux auto-hébergés, microservices légers, reverse proxies |

---

## 🖥️ Workflow A : Créer une Machine Virtuelle (8 étapes)

Depuis l’écran **Guests**, appuyez sur **`+`** puis sélectionnez **Créer une Machine Virtuelle (QEMU)**.

```mermaid
flowchart LR
    S1["1. Général\n(Nœud, VMID, Nom)"] --> S2["2. OS & ISO\n(Famille, Catalogue/URL)"]
    S2 --> S3["3. Système\n(BIOS, EFI, TPM)"]
    S3 --> S4["4. Disques\n(Stockage, Bus, Taille)"]
    S4 --> S5["5. CPU\n(Sockets, Cœurs, Type)"]
    S5 --> S6["6. Mémoire\n(RAM, Ballooning)"]
    S6 --> S7["7. Réseau\n(Bridge, VLAN, Modèle)"]
    S7 --> S8["8. Confirmation\n(Revue & Déploiement)"]
```

### Étape 1 — Général
- **Préréglages rapides** : Choisissez un profil de base en haut pour pré-remplir des valeurs cohérentes.
- **Nœud** : Nœud cible du cluster (charge automatiquement ses stockages, bridges et ISO disponibles).
- **VMID** : Propose automatiquement le **prochain VMID libre** à partir de `100` et bloque la progression en cas de conflit.
- **Nom** : Suggéré automatiquement selon l’OS choisi (`ubuntu-vm`, `win11-vm`…) tant que vous ne l’éditez pas manuellement.
- **Options de cycle de vie** : Pool de ressources, Tags, Démarrage au boot (`onboot`), ordre/délai de démarrage, timeout d’arrêt, protection contre la suppression et description.

### Étape 2 — OS & ISO
- **Famille d’OS** : `Linux`, `Windows`, `Appliance`, `Solaris` ou `Autre`.
  - Choisir **Windows** applique automatiquement les bonnes pratiques Windows 11 : machine `q35`, BIOS `OVMF (UEFI)`, disque EFI avec clés Secure Boot pré-enregistrées, **TPM 2.0**, disque `SATA`, carte `E1000e`, horloge RTC locale, tablette USB, et 8 Go de RAM / 64 Go de disque par défaut.
  - Choisir **Linux** configure `SeaBIOS`, disque `SCSI` VirtIO et carte réseau `VirtIO` pour de meilleures performances.
- **Source de l’ISO** :
  - **Catalogue** : Sélectionnez une image officielle (Ubuntu, Debian, Fedora, Rocky, Windows 10/11/Server avec choix de langue, OPNsense, TrueNAS…). Le nœud Proxmox télécharge directement l’ISO dans votre stockage cible.
  - **Locale** : Utilisez un fichier `.iso` déjà stocké sur le nœud.
  - **URL** : Collez une URL directe vers un `.iso` ; Proxmox effectue le téléchargement côté serveur.
  - **Aucune** : Crée la VM sans média d’installation (utile pour PXE ou import de disque ultérieur).
- **Joindre l’ISO VirtIO-Win *(Windows)*** : Ajoute un second lecteur CD/DVD contenant les pilotes VirtIO Windows pour utiliser des disques SCSI et cartes réseau VirtIO dès l’installation.

### Étape 3 — Système
- **Type de machine** : `i440fx` (compatibilité classique) ou `q35` (PCIe moderne, requis pour Windows 11 et le passthrough PCIe).
- **BIOS** : `SeaBIOS` (BIOS classique) ou `OVMF (UEFI)` (ajoute un disque EFI ; cochez *Clés pré-enregistrées* pour Secure Boot).
- **TPM 2.0** : Requis pour Windows 11 ; sélectionnez le stockage hébergeant l’état TPM.
- **Contrôleur SCSI** : `VirtIO SCSI single` (recommandé pour Linux et les charges modernes).
- **QEMU Guest Agent** : Activez cette option (et installez `qemu-guest-agent` dans la VM) pour afficher les IP en direct, exécuter FSTrim, réaliser des arrêts propres et parcourir les fichiers.

### Étape 4 — Disques
- **Stockage** : Stockage compatible images disque (`local-lvm`, ZFS, Ceph, NFS…).
- **Bus / Périphérique** : `SCSI` (recommandé avec VirtIO SCSI), `VirtIO Block`, `SATA` ou `IDE`.
- **Taille du disque (Go)** : Capacité du volume principal.
- **Options de performance** : Mode de cache (`Par défaut (Aucun)` / `Write back`), **Discard** (TRIM pour libérer l’espace sur stockage fin), **Émulation SSD** et **IO Thread**.

### Étape 5 — CPU
- **Sockets & Cœurs** : Total vCPU = `Sockets × Cœurs`.
- **Type de CPU** : `host` (performances maximales en exposant toutes les instructions du processeur hôte) ou `x86-64-v2-AES` (meilleure compatibilité pour la migration à chaud entre nœuds aux CPU différents).
- **Optionnel** : Activez **NUMA** sur les serveurs multi-sockets.

### Étape 6 — Mémoire
- **Mémoire (Mo)** : RAM maximale attribuée à la VM.
- **Ballooning & Mémoire minimale** : Permet à Proxmox de récupérer dynamiquement la mémoire inutilisée lorsque l’hôte est sollicité (nécessite le pilote VirtIO Balloon sous Windows).

### Étape 7 — Réseau
- **Bridge** : Sélectionnez un bridge Linux (`vmbr0`…) ou un VNet SDN disponible sur le nœud.
- **Modèle** : `VirtIO (paravirtualisé)` (le plus rapide sous Linux ; nécessite le pilote sous Windows) ou `Intel E1000e` (fonctionne nativement sous Windows).
- **Tag VLAN** : Identifiant VLAN 802.1Q optionnel (`1–4094`).
- **Pare-feu** : Active le filtrage par le pare-feu Proxmox sur cette interface.

### Étape 8 — Confirmation & Suivi en direct
- Vérifiez le récapitulatif complet. Touchez n’importe quelle section pour revenir directement modifier l’étape correspondante.
- Activez **Démarrer après la création** si vous souhaitez lancer la VM immédiatement.
- Appuyez sur **Créer** : la fenêtre de suivi temps réel affiche (1) le téléchargement de l’ISO côté Proxmox (si mode Catalogue/URL) puis (2) la création de la VM, avec journaux en direct et options réduire/annuler.

---

## 📦 Workflow B : Créer un Conteneur LXC (6 étapes)

Depuis l’écran **Guests**, appuyez sur **`+`** puis sélectionnez **Créer un Conteneur LXC**.

```mermaid
flowchart LR
    L1["1. Général\n(Privilèges, Fonctions,\nMot de passe / SSH)"] --> L2["2. Template\n(Catalogue nœud en direct,\nLocal ou URL)"]
    L2 --> L3["3. Disque racine\n(rootfs + mp0 optionnel)"]
    L3 --> L4["4. CPU & RAM\n(Cœurs, Mémoire, Swap)"]
    L4 --> L5["5. Réseau & DNS\n(Bridge, IPv4/IPv6)"]
    L5 --> L6["6. Confirmation\n(Revue & Déploiement)"]
```

### Étape 1 — Général & Fonctionnalités
- **Nœud, VMID & Nom d’hôte** : Attribution automatique du prochain VMID libre et suggestion du hostname selon le template.
- **Architecture** : `amd64` (x86_64 standard) ou `arm64` (hôtes Proxmox ARM).
- **Mode de privilèges** :
  - **Non privilégié *(Recommandé)*** : Mappe les UID du conteneur vers des UID non privilégiés sur l’hôte pour une isolation renforcée.
  - **Privilégié** : À réserver aux cas nécessitant un mappage UID hôte direct (ex. montages noyau NFS/CIFS).
- **Fonctionnalités du conteneur** :
  - **`nesting`** *(Activé par défaut)* : Indispensable pour les distributions `systemd` modernes et pour exécuter Docker/Podman dans LXC.
  - **`keyctl`** : Recommandé en complément de `nesting` pour Docker en conteneur non privilégié.
  - **`fuse`** : Autorise les systèmes de fichiers FUSE dans le conteneur.
  - **`NFS` / `CIFS`** : Autorise les montages réseau internes (généralement en mode privilégié).
- **Accès Root *(Obligatoire)*** : Proxmox impose un **mot de passe root (5 caractères minimum)** et/ou au moins une **clé publique SSH** (`ssh-ed25519 ...` / `ssh-rsa ...`). L’assistant bloque l’étape suivante tant qu’aucun accès n’est renseigné.
- **Cycle de vie** : Pool, Tags, Démarrage au boot, ordre/délai, protection, notes.

### Étape 2 — Template
- **Catalogue *(en direct depuis votre nœud Proxmox)*** : Charge l’index réel des templates (`pveam available`) depuis votre serveur, avec filtres par **famille** (Debian, Ubuntu, Alpine, Rocky, Fedora, TurnKey…) et **architecture**, plus barre de recherche.
- **Local** : Sélectionne un fichier `.tar.zst` / `.tar.gz` déjà présent sur votre stockage `vztmpl`.
- **URL** : Télécharge une archive de template depuis une URL directe vers le stockage choisi.

### Étape 3 — Disque racine & Point de montage optionnel
- **Stockage Rootfs & Taille (Go)** : Choisissez un stockage acceptant les volumes conteneur (`local-lvm`, ZFS, Ceph, Directory).
- **Options Rootfs** : ACL (`par défaut`, `activé`, `désactivé`), `noatime` (réduit les écritures disque), Quotas et Réplication.
- **Point de montage secondaire (`mp0`)** : Activez **Ajouter un point de montage** pour attacher directement un second volume de données (ex. `/mnt/data` sur un autre pool).

### Étape 4 — CPU & Mémoire
- **Cœurs** : Nombre de cœurs CPU alloués au conteneur.
- **Mémoire (Mo)** & **Swap (Mo)** : Limites RAM et Swap (ex. `512 Mo` RAM / `512 Mo` Swap pour un petit service, `2048+ Mo` pour une pile applicative).

### Étape 5 — Réseau & DNS
- **Bridge & Tag VLAN** : Sélectionnez `vmbr0` ou un VNet SDN et un VLAN optionnel.
- **Configuration IPv4 / IPv6** :
  - **DHCP** : Attribution automatique par votre routeur.
  - **Statique** : Saisissez l’IP au format **CIDR** (ex. `192.168.1.50/24`) ainsi que la **Passerelle** (ex. `192.168.1.1`).
  - **Aucun / SLAAC** : Désactive IPv6 ou active l’auto-configuration routeur.
- **DNS** : Laissez vide pour hériter des réglages DNS de l’hôte Proxmox, ou renseignez domaine de recherche et serveurs DNS personnalisés.
- **Pare-feu** : Active le pare-feu Proxmox sur `eth0`.

### Étape 6 — Confirmation & Suivi en direct
- Vérifiez l’ensemble des paramètres (chaque carte est cliquable pour revenir à l’étape correspondante).
- Activez **Démarrer après la création** puis appuyez sur **Créer**.
- Suivez en temps réel le téléchargement éventuel du template puis la création du conteneur.

---

## 💡 Recettes pratiques & Dépannage

- **Faire tourner Docker dans un LXC** : Laissez **Non privilégié** activé, cochez **`nesting`** + **`keyctl`**, choisissez Debian 12 ou Ubuntu 24.04 et prévoyez au moins `16 Go` de disque + `2048 Mo` de RAM.
- **Bonnes pratiques Windows 11** : Sélectionnez la famille **Windows** à l’étape 2 pour activer automatiquement `q35`, `OVMF`, `Disque EFI` et `TPM 2.0`. Cochez **Joindre l’ISO VirtIO-Win** si vous passez le disque en `SCSI` ou le réseau en `VirtIO`.
- **Stockage ISO / Template absent de la liste** : Vérifiez dans Proxmox (**Datacenter → Storage**) qu’au moins un stockage a bien le type de contenu **ISO image** (pour VM) ou **Container template** (pour LXC) activé sur le nœud cible.
- **IP statique refusée à l’étape 5 LXC** : N’oubliez pas le masque CIDR (ex. `192.168.1.50/24` et non `192.168.1.50`).

---

Suivant : **[3. Gestion des ressources (Guests, Cluster, Stockage & Réseau) →](resource-management.md)**
