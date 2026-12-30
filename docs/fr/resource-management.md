# 3. Gestion des ressources (Guests, Cluster, Stockage & Réseau)

[🇬🇧 English](../resource-management.md) • [🇫🇷 Français](resource-management.md) • [📚 Sommaire](index.md)

Ce guide couvre l’administration quotidienne et avancée des ressources sur l’ensemble de votre infrastructure Proxmox : **matériel des VM/LXC**, **capacités du cluster et des nœuds**, **stockage & disques physiques**, et **réseau, SDN & pare-feu**.

---

## 💎 Free vs Pro — Gestion des ressources

| Domaine de ressources | Version Gratuite | Licence Pro |
| :--- | :---: | :---: |
| **Alimentation Guest, Actions par lot, Clone, Snapshots, Sauvegardes locales** | ✅ Inclus | ✅ Inclus |
| **Consultation matériel, disques, réseau et pare-feu Guest** | ✅ Lecture seule | ✅ **Édition complète** |
| **Édition CPU / RAM / Ballooning / Swap d’un Guest** | ❌ | ✅ Inclus |
| **Redimensionnement disque, Déplacement disque (Move Disk), CD/DVD ISO, Montages (`mp*`) & Périphériques (`dev*`) LXC** | ❌ | ✅ Inclus |
| **Passthrough PCI/GPU & USB, Contrôleurs système, Annulation des Pending Changes** | ❌ | ✅ Inclus |
| **Édition Cloud-Init, Règles pare-feu Guest, Options VM/LXC & Notes** | ❌ | ✅ Inclus |
| **Migration inter-nœuds & Déverrouillage forcé** | ❌ | ✅ Inclus |
| **Métriques Tableau de bord (CPU, RAM, Swap, GPU, Disques), Services, Journaux & APT** | ✅ Inclus | ✅ Inclus |
| **Node Drain, Simulateur de Failover, Runbooks Santé, Audit d’accès** | ❌ | ✅ Inclus |
| **Consultation Stockage / ZFS / Ceph / SMART** | ✅ Inclus | ✅ Inclus |
| **Édition Stockage, Planification `vzdump`, Scrub ZFS / Ceph** | ❌ | ✅ Inclus |
| **Édition Bridges réseau, SDN & Pare-feu (`ifupdown2` Appliquer/Annuler)** | ❌ | ✅ Inclus |

---

## 🧩 1. Gérer les ressources d’une VM ou d’un LXC

Appuyez sur n’importe quelle VM ou conteneur dans **Guests** (ou via le **Sélecteur rapide**) pour ouvrir sa fiche détaillée à onglets.

### Alimentation, Cycle de vie & Actions par lot
- **Actions d’en-tête** : Démarrer, Éteindre (ACPI/agent), Arrêter (forcé), Redémarrer, Reset (VM), Cloner (complet ou lié, y compris depuis un snapshot), Convertir en template, **Migrer** vers un autre nœud *(Pro)*, **Surveiller le Guest** *(Pro)* et **Déverrouiller** en cas de verrou bloqué après une tâche interrompue *(Pro)*.
- **Actions par lot** *(liste Guests)* : Appui long sur un guest pour en sélectionner plusieurs et lancer **Start**, **Shutdown**, **Stop**, **Reboot** ou **Backup** en parallèle avec suivi en direct.
- **Tags & Pools de ressources** : Filtrez par tag ou par pool, éditez les tags d’un guest et créez/supprimez des pools de ressources directement depuis l’écran Guests.

### Onglet Ressources & Matériel *(Édition Pro)*

```mermaid
flowchart TD
    Edit["Modifier une ressource\n(CPU / RAM / Disque / Réseau / PCI / USB)"] --> Running{"Guest démarré\net Hotplug supporté ?"}
    Running -- "Oui (ex. Resize disque, lien NIC)" --> Applied["Appliqué immédiatement"]
    Running -- "Non (redémarrage requis)" --> Pending["Affiché dans Modifications en attente"]
    Pending --> Choice{"Action suivante"}
    Choice -- "Appliquer" --> Reboot["Redémarrer / Arrêter + Démarrer"]
    Choice -- "Annuler" --> Revert["Annuler une clé ou Tout annuler"]
```

1. **Processeur & Mémoire** :
   - Modifiez **Sockets**, **Cœurs**, **Type de CPU**, **Mémoire (Mo)**, ainsi que le **Ballooning** (VM) ou le **Swap** (LXC).
2. **Disques & Stockage** :
   - **Éditer le disque** : Mode de cache, Discard, émulation SSD, inclusion dans les sauvegardes, limites I/O.
   - **Redimensionner (*Resize*)** : Ajoutez des gigaoctets à chaud sur un volume existant (pensez ensuite à étendre la partition/système de fichiers dans l’OS invité).
   - **Déplacer (*Move Disk*)** : Migrez un disque vers un autre stockage (ex. de `local-lvm` vers Ceph ou ZFS), avec option de suppression du volume source.
   - **Lecteur CD/DVD (VM)** : Montez une autre ISO, videz le lecteur ou éjectez le média.
   - **Points de montage LXC (`mp0`–`mpN`) & Périphériques (`dev0`–`devN`)** : Ajoutez, modifiez ou supprimez des bind mounts et des périphériques hôte (ex. `/dev/dri/renderD128` pour le transcodage GPU en LXC).
   - **FSTrim** : Lancez `fstrim` (via QEMU Guest Agent sur VM ou `pct fstrim` sur LXC) pour récupérer l’espace libre sur les stockages en allocation fine.
3. **Interfaces réseau (`net*`)** :
   - Modifiez bridge, tag VLAN, modèle NIC, adresse MAC, pare-feu, limitation de débit ou état de connexion.
4. **Passthrough matériel & Contrôleurs *(VM)*** :
   - **Passthrough PCI / GPU (`hostpci*`)** : Parcourez les périphériques PCI physiques détectés sur le nœud, configurez *All Functions*, *ROM-Bar*, *PCI-Express* et *Primary GPU*.
   - **Passthrough USB (`usb*`)** : Transférez un périphérique USB par Vendor/Product ID ou par port physique (support USB 3).
   - **Contrôleurs système** : Modifiez BIOS, type de machine, affichage/VGA et contrôleur SCSI.
5. **Carte Modifications en attente (*Pending Changes*)** :
   - Lorsqu’une modification ne peut pas être appliquée à chaud sur un guest en cours d’exécution, une carte dédiée compare les valeurs actives et en attente.
   - Vous pouvez **annuler** un paramètre précis, **tout annuler**, ou appuyer sur **Redémarrer pour appliquer**.
6. **Outils QEMU Guest Agent *(VM)*** :
   - Affichage des IP en direct (avec Ping en 1 clic), activation de l’agent dans la configuration, et **réinitialisation du mot de passe d’un utilisateur OS** directement via l’agent.

### Autres onglets de gestion Guest
- **Vue d’ensemble** : Graphiques temps réel et historiques (CPU, RAM, I/O disque, Réseau), IP en direct et **Notes** Markdown éditables (avec liens cliquables / ouverture Web UI rapide).
- **Apps & Services** : Consultation des services actifs et vérification/application des mises à jour OS en attente avec journaux en direct.
- **Pare-feu** : Consultation et édition des règles et options pare-feu du guest *(édition Pro)*.
- **Options** : Ordre de boot, démarrage automatique, séquence de démarrage/arrêt, Guest Agent, RTC, Protection, fonctionnalités LXC (`nesting`, `keyctl`, `fuse`) *(édition Pro)*.
- **Cloud-Init *(VM)*** : Utilisateur, mot de passe, clés publiques SSH, IP, DNS et régénération de l’image Cloud-Init *(Pro)*.
- **Snapshots** : Création (avec état RAM optionnel pour les VM), arborescence, **Restauration (Rollback)** et suppression.
- **Sauvegardes & Tâches** : Lancement de sauvegardes à la demande (`vzdump`), restauration (avec options avancées en Pro) et consultation des journaux de tâches.

---

## 📊 2. Ressources Cluster & Nœuds (Tableau de bord)

- **Tableau de bord personnalisable** : Activez le **mode Édition** pour réordonner ou masquer des sections et épingler vos VM/LXC favoris.
- **Écrans de métriques détaillés** : Appuyez sur les jauges **CPU**, **RAM**, **Swap**, **GPU** ou **Disque** pour ouvrir les graphiques interactifs (zoom au pincement), le classement des guests les plus consommateurs et les capteurs matériels.
- **Comparaison multi-nœuds & Quorum** : Comparez l’utilisation CPU/RAM de tous les nœuds du cluster, suivez le quorum Corosync et consultez la **Haute Disponibilité (HA)**.
- **Administration du nœud** :
  - **Services systemd** : Démarrer, arrêter, redémarrer ou recharger les services Proxmox/système.
  - **Journal système (`journalctl`)** : Filtrer les logs en direct par service et gravité.
  - **Mises à jour APT** : Vérifier les paquets en attente et consulter les changelogs.
  - **Certificats & Notifications** : Inspecter les certificats TLS/ACME et les cibles de notification du cluster.
- **Opérations Cluster avancées *(Pro)*** :
  - **Node Drain** : Évacuer proprement les VM/LXC actifs d’un nœud avant une maintenance matérielle.
  - **Simulateur de bascule (Failover)** : Simuler la perte d’un nœud afin de vérifier si les nœuds restants disposent d’assez de CPU et de RAM.
  - **Audit d’accès & Runbooks Santé** : Auditer les droits utilisateurs/tokens et suivre des actions guidées de remédiation en cas d’anomalie.

---

## 💾 3. Stockage, Ceph, ZFS & Disques physiques

Ouvrez l’onglet **Stockage** pour superviser et gérer vos volumes :
- **Pools de stockage** : Parcourez `local`, `local-lvm`, ZFS, Ceph RBD/CephFS, NFS, SMB/CIFS et PBS. Appuyez sur un stockage pour explorer son contenu (disques VM, volumes CT, ISO, templates, backups) et **télécharger des ISO/templates par URL**.
- **Pools ZFS** : Vérifiez l’état (`ONLINE`/`DEGRADED`), les vdevs, les erreurs et lancez/arrêtez un **Scrub ZFS** *(Pro)*.
- **Cluster Ceph** : Surveillez la santé (`HEALTH_OK`/`WARN`/`ERR`), les moniteurs, les PG, l’occupation des pools et lancez un **OSD Scrub / Deep Scrub** *(Pro)*.
- **Disques physiques & SMART** : Température NVMe/SATA/SAS, pourcentage d’usure SSD (*wearout*), numéros de série et attributs SMART complets.
- **Tâches de sauvegarde planifiées (`vzdump`) *(édition/création Pro)*** : Consultez, créez, modifiez ou déclenchez immédiatement vos jobs de sauvegarde.

---

## 🌐 4. Réseau, SDN & Pare-feu

Ouvrez l’onglet **Réseau** pour administrer la connectivité de l’hôte et du cluster :
- **Bridges Linux & Cartes physiques** : Inspectez `vmbr*`, bonds, VLANs et ports physiques ; éditez la configuration *(Pro)* puis **Appliquez** ou **Annulez** les changements `ifupdown2` en attente en toute sécurité.
- **Interconnexions & Ping** : Visualisez quelles VM et quels LXC sont reliés à chaque bridge/VNet et exécutez un **Ping** en direct vers n’importe quelle IP.
- **SDN (Software-Defined Networking)** : Consultez et administrez les Zones et VNets SDN *(édition Pro)*.
- **Pare-feu Cluster & Nœud** : Gérez les règles, groupes de sécurité et options *(édition Pro)*, avec l’**Analyseur Anti-Lockout** qui vous avertit avant toute règle susceptible de couper l’accès aux ports `8006` (API) ou `22` (SSH).

---

Suivant : **[4. Consoles, PBS, Alertes, Widgets & Sécurité →](advanced-features.md)**
