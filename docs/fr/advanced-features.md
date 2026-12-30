# 4. Consoles, PBS, Alertes, Widgets & Sécurité

[🇬🇧 English](../advanced-features.md) • [🇫🇷 Français](advanced-features.md) • [📚 Sommaire](index.md)

Au-delà de la connexion serveur, de la création de machines et du réglage des ressources, PVE Manager offre une boîte à outils complète pour le dépannage, les sauvegardes, le suivi sur l’écran d’accueil et la sécurité de votre appareil.

---

## 💎 Free vs Pro — Outils opérationnels

| Fonctionnalité | Version Gratuite | Licence Pro |
| :--- | :---: | :---: |
| **Terminal SSH hôte (Bash, touches spéciales, commandes rapides)** | ✅ Inclus | ✅ Inclus |
| **Consoles Guest (`noVNC`, `SPICE`, `xterm.js`)** | ❌ | ✅ Inclus |
| **Explorateur de fichiers (SFTP hôte, LXC Exec, QEMU Agent)** | ✅ Inclus (selon config) | ✅ Inclus |
| **Gestion complète Proxmox Backup Server (PBS)** | ❌ *(Mode Démo uniquement)* | ✅ Inclus |
| **Seuils visuels d’alertes dans l’application** | ✅ Inclus | ✅ Inclus |
| **Notifications push en arrière-plan, Heures silencieuses & Webhooks** | ❌ | ✅ Inclus |
| **Widgets d’écran d’accueil Glance (PVE & PBS)** | ❌ | ✅ Inclus |
| **Verrouillage biométrique, Cache hors-ligne, Sélecteur rapide** | ✅ Inclus | ✅ Inclus |

---

## 💻 1. Terminal & Consoles Guest

### Terminal SSH hôte natif *(Gratuit & Pro)*
- Émulateur VT100/ANSI complet connecté directement en SSH (avec prise en charge des Bastions / Jump Hosts).
- **Barre de touches personnalisée** : Accès rapide à `Esc`, `Ctrl`, `Alt`, `Tab`, flèches directionnelles, pipes et symboles spéciaux.
- **Prise en charge AZERTY / QWERTY** & **Paramètres clavier** : Ajustez le mappage clavier et la taille de police pour administrer confortablement sur téléphone ou tablette.
- **Commandes rapides** : Enregistrez et lancez vos commandes habituelles (`apt update`, `htop`, `zpool status`…) en un appui.
- **Envoi sécurisé de texte / mot de passe** : Saisissez un mot de passe ou une longue commande sans passer par le presse-papiers système.

### Consoles Guest *(Pro)*
Depuis l’en-tête de toute VM ou LXC, ouvrez la console adaptée :
- **`xterm.js`** : Console texte/série rapide, idéale pour les conteneurs LXC et les VM Linux.
- **`noVNC`** : Console graphique complète avec **trackpad virtuel** intégré pour cliquer, glisser et faire un clic droit précisément sur écran tactile.
- **`SPICE`** : Génère un ticket `.vv` et ouvre directement votre client SPICE Android (ex. aSPICE).

---

## 📁 2. Explorateur de fichiers (SFTP, LXC & QEMU Agent)

Parcourez, consultez et modifiez vos fichiers de configuration sans saisir de longs chemins :
- **Mode SFTP Nœud** : Utilise la configuration SSH du serveur pour explorer les fichiers hôte (`/etc/pve`, `/var/log`…).
- **Modes LXC Exec & QEMU Guest Agent** : Parcourez directement l’arborescence interne d’un conteneur ou d’une VM en fonctionnement.

---

## 🗄️ 3. Proxmox Backup Server (PBS) *(Pro)*

Ajoutez un ou plusieurs serveurs PBS (port `8007`) pour piloter vos sauvegardes depuis l’onglet **PBS** :
- **Datastores** : Capacité, taux de déduplication, état du Garbage Collection (GC) et activation du **Mode Maintenance** (`lecture seule` / `hors-ligne`).
- **Sauvegardes & Restauration guidée** : Parcourez groupes et snapshots, explorez les fichiers via le **Navigateur de catalogue**, lancez **Verify**, **Prune/Forget**, ou une **Restauration guidée** vers un nœud PVE.
- **Jobs** : Suivez et déclenchez à la demande vos tâches de synchronisation, vérification, purge et nettoyage.
- **Santé de l’hôte** : CPU, RAM, charge, disques et services PBS (avec détection automatique de colocalisation si PBS tourne sur le même hôte que PVE).

---

## 🔔 4. Alertes en arrière-plan, Webhooks & Widgets *(Pro)*

À configurer dans **Serveurs → Options** :

### Seuils de métriques & Notifications push
- Définissez vos seuils d’alerte pour **CPU, RAM, Swap, Disque, Usure SSD** et **Ancienneté maximale des sauvegardes**.
- Activez les **vérifications en arrière-plan (`WorkManager`)** à la fréquence souhaitée pour être prévenu en cas de :
  - Forte charge matérielle
  - Échec d’une tâche Proxmox
  - Sauvegarde terminée ou obsolète
  - Problème de santé infrastructure (quorum, Ceph/ZFS, SMART)
  - Serveur injoignable
- Définissez des **Heures silencieuses** pour éviter les alertes non critiques la nuit.

### Webhooks
- Transférez automatiquement les alertes vers **Discord**, **Slack**, **ntfy**, **Gotify**, **Telegram** ou tout **Webhook HTTP générique** (avec jeton Bearer optionnel).

### Widgets Glance & Tuiles rapides Android
- **Widgets PVE & PBS** : Ajoutez un widget compact, horizontal ou grand format sur votre écran d’accueil pour suivre CPU/RAM/quorum, changer de serveur ou de nœud, déclencher **Wake-on-LAN** et piloter vos VM/LXC favoris (avec repli sur le cache hors-ligne).
- **Tuiles de paramètres rapides Android** : Accédez en 1 clic à **SSH rapide** et **Wake-on-LAN** depuis le panneau de notifications Android.

---

## 🔐 5. Sécurité, Productivité & Mode hors-ligne

- **Sélecteur rapide global** : Recherchez instantanément et ouvrez n’importe quelle VM, LXC, nœud, stockage ou serveur depuis n’importe quel écran.
- **Verrouillage biométrique** : Protégez l’application par empreinte digitale ou reconnaissance faciale avec **délai de verrouillage automatique** configurable (et contrôle des actions rapides depuis les widgets lorsque l’app est verrouillée).
- **Mode cache hors-ligne** : Lorsqu’un serveur est temporairement injoignable, une bannière dédiée vous permet de consulter le dernier état mis en cache de votre cluster, vos nœuds et vos guests.
- **Confidentialité & Diagnostics** : Désactivez à tout moment la télémétrie anonyme dans **Options → Sécurité & Confidentialité**, et consultez ou exportez les journaux de diagnostic anonymisés dans **Options → Diagnostics avancés** lors d’un signalement de bug.

---

[← Retour au sommaire](index.md)
