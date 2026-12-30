# 1. Démarrage & Ajout de serveur

[🇬🇧 English](../getting-started-servers.md) • [🇫🇷 Français](getting-started-servers.md) • [📚 Sommaire](index.md)

Ce guide explique comment connecter vos hôtes **Proxmox VE (PVE)** et **Proxmox Backup Server (PBS)** à PVE Manager, sécuriser l’authentification, configurer SSH et mettre en place un accès résilient entre réseau local et accès distant.

---

## 💎 Free vs Pro — Gestion des serveurs

| Fonctionnalité | Version Gratuite | Licence Pro |
| :--- | :---: | :---: |
| **Mode Démo (PVE + PBS simulés)** | ✅ Inclus | ✅ Inclus |
| **Profils Proxmox VE (PVE)** | ✅ Jusqu’à **1 serveur** | ✅ **Illimité** + Vue d’ensemble flotte (≥ 3 serveurs) |
| **Profils Proxmox Backup Server (PBS)** | ❌ *(Mode Démo uniquement)* | ✅ **Illimité** |
| **API Token, Mot de passe/2FA, Épinglage TLS, Scan LAN** | ✅ Inclus | ✅ Inclus |
| **SSH, Jump Host, Fallback/VPN, Cloudflare, mTLS, WOL** | ✅ Inclus sur votre serveur PVE | ✅ Inclus sur tous les serveurs |
| **Export / Import chiffré de la configuration** | ❌ | ✅ Inclus |

---

## 🚀 Démarrer en quelques secondes

Ouvrez l’écran **Serveurs** depuis la barre supérieure ou le menu latéral :

1. **Essayer le Mode Démo** : Si aucun serveur n’est encore configuré, appuyez sur la bannière **Mode Démo** (ou **Remplir Démo** dans le formulaire) pour explorer immédiatement un cluster PVE et un serveur PBS simulés.
2. **Découverte LAN automatique** : Dans **Ajouter un serveur → Connexion API**, appuyez sur **Scanner le réseau local** pour détecter automatiquement vos hôtes Proxmox VE (`:8006`) et PBS (`:8007`) sur le Wi-Fi.
3. **Importer une configuration *(Pro)*** : Restaurez tous vos profils depuis un autre appareil à l’aide d’un fichier de sauvegarde chiffré par mot de passe.

---

## 🔌 Schéma du flux de connexion

```mermaid
flowchart LR
    App["PVE Manager (Android)"] --> Check{"SSID Wi-Fi local\nou VPN actif ?"}
    Check -- "Primaire joignable" --> Primary["Hôte Primaire:Port\n(LAN / VPN)"]
    Check -- "Injoignable / Extérieur" --> Fallback["Hôte de secours:Port\n(Domaine / Reverse Proxy)"]
    Primary --> Auth["Épinglage TLS + Auth\n(API Token ou Ticket + 2FA)"]
    Fallback --> Extra["Optionnel : Cloudflare Access,\nEn-têtes HTTP, mTLS"] --> Auth
    Auth --> Proxmox["Proxmox VE (:8006) / PBS (:8007)"]
```

---

## 🗂️ Onglet 1 : Connexion API

Appuyez sur **+ Ajouter PVE** (ou **+ Ajouter PBS** en version Pro) pour ouvrir le formulaire en 3 onglets.

### 1. Identité et adresse du serveur
- **Type de serveur** : **Proxmox VE** (port par défaut `8006`, domaine `pam`) ou **Proxmox Backup Server** (port par défaut `8007`, domaine `pbs`).
- **Nom** : Libellé affiché dans le sélecteur rapide et les widgets (ex. `Cluster Homelab`).
- **Hôte / IP** : Adresse IP (`192.168.1.10`) ou nom de domaine (`pve.exemple.fr`). Ne saisissez pas `https://` sauf chemin personnalisé.
- **Port** : `8006` pour PVE, `8007` pour PBS, ou `443` derrière un reverse proxy.

### 2. Méthode d’authentification (API Token vs Mot de passe)

#### Option A — API Token *(Recommandé pour la sécurité et la stabilité)*
Les tokens API n’expirent pas de façon inattendue, évitent les saisies 2FA répétitives et permettent de cloisonner finement les privilèges.

**Créer un token dans l’interface web Proxmox VE :**
1. Allez dans **Datacenter → Permissions → API Tokens → Add**.
2. Choisissez un utilisateur (ex. `root@pam` ou un compte dédié `android@pve`).
3. Saisissez un **Token ID** (ex. `pve-manager`).
4. **Privilege Separation (Séparation des privilèges)** :
   - **Décochée** : le token hérite de tous les droits de l’utilisateur (le plus simple avec `root@pam`).
   - **Cochée** : vous devez attribuer explicitement un rôle (ex. `PVEAdmin` ou `Administrator` pour administrer, ou `PVEAuditor` pour de la supervision en lecture seule) sur le chemin `/` dans **Datacenter → Permissions → Add → API Token Permission**.
5. Copiez immédiatement le secret généré (Proxmox ne l’affiche qu’une seule fois).

**Saisie dans PVE Manager :**
- **Nom d’utilisateur** : `root` (ou votre compte dédié)
- **Domaine (Realm)** : `pam`, `pve`, `pbs` ou **Personnalisé** (LDAP/AD)
- **Token API** : collez le format `TOKEN_ID=SECRET_UUID` (ou `USER@REALM!TOKEN_ID=SECRET_UUID` — les deux formats sont acceptés).

> **Remarque :** Certaines consoles graphiques (noVNC / SPICE) fonctionnent idéalement avec l’authentification par ticket ou un token doté des privilèges `Sys.Console` / `VM.Console`.

#### Option B — Utilisateur, Domaine & Mot de passe (+ 2FA)
- Renseignez **Utilisateur**, **Domaine** (`pam` pour les comptes Linux comme `root`, `pve` pour les utilisateurs Proxmox) et **Mot de passe**.
- Si la **double authentification (2FA / TOTP / Clés de récupération)** est activée sur Proxmox, PVE Manager vous demandera automatiquement le code lors du **Test de connexion** et du renouvellement de session.

### 3. Sécurité TLS / SSL & Épinglage de certificat
- Proxmox génère un certificat TLS auto-signé par défaut.
- Appuyez sur **Tester la connexion** : lorsqu’un certificat auto-signé non reconnu est détecté, l’application affiche son **empreinte SHA-256** afin que vous puissiez la vérifier et l’**épingler (Faire confiance)** via `PinningTrustManager`.
- Évitez de laisser **Ignorer SSL** actif en permanence sur un réseau public ; privilégiez l’**épinglage de certificat**, qui vous alerte en cas de changement inattendu de certificat.
- Gérez ou révoquez vos empreintes TLS et clés hôtes SSH à tout moment dans **Onglet 3 → Hôtes de confiance**.

---

## 💻 Onglet 2 : Console & SSH

SSH est facultatif pour le suivi API de base, mais **indispensable** pour débloquer :
- Le **Terminal Bash SSH** natif interactif
- Les **températures CPU, carte mère et GPU / VRAM** en temps réel (via `sensors` / `nvidia-smi`)
- L’**Explorateur de fichiers SFTP** du nœud

### Paramètres principaux
- **Hôte SSH** : Laissez vide pour réutiliser automatiquement l’hôte API (avec prise en charge du Fallback), ou renseignez une IP d’administration dédiée.
- **Port SSH** : `22` par défaut.
- **Utilisateur SSH** : Généralement `root` (requis pour les capteurs matériels et l’administration).
- **Authentification** :
  - **Clé privée SSH** *(Recommandé)* : Collez votre clé privée OpenSSH/PEM (et sa **Passphrase** si chiffrée).
  - **Mot de passe SSH** : Authentification classique.
- **Bastion / Jump Host SSH** : Dépliez cette section si votre nœud Proxmox n’est joignable que via un serveur rebond SSH (avec hôte, port, utilisateur et clé/mot de passe dédiés).

---

## 🌐 Onglet 3 : Réseau avancé & Résilience

### 1. Hôte de secours (Fallback) & Routage Wi-Fi / VPN
Si vous accédez à Proxmox en local chez vous (`192.168.1.10:8006`) et à distance via un domaine ou reverse proxy (`pve.mondomaine.fr:443`) :
- Renseignez l’adresse LAN dans **Hôte/Port primaire**.
- Renseignez l’adresse publique dans **Hôte/Port de secours (Fallback)**.
- Indiquez votre **SSID Wi-Fi local** pour éviter tout délai d’attente LAN lorsque vous êtes en 4G/5G.
- Activez **Privilégier le primaire sous VPN** si vous utilisez WireGuard, Tailscale ou OpenVPN pour joindre directement l’IP interne.

### 2. Reverse Proxy, Cloudflare Zero Trust & mTLS
- **Cloudflare Access** : Renseignez **CF-Access-Client-Id** et **CF-Access-Client-Secret** de votre Service Token pour traverser vos tunnels Zero Trust.
- **En-têtes HTTP personnalisés** : Ajoutez des paires `Clé : Valeur` (authentification proxy, jetons personnalisés).
- **Certificat client (mTLS)** : Authentifiez-vous auprès d’un reverse proxy mTLS via un **alias Android KeyChain** ou un fichier **PKCS#12 (`.p12` / `.pfx`)** avec sa passphrase.

### 3. Wake-on-LAN (WOL)
- **Adresse MAC principale** : Saisissez l’adresse MAC (`AA:BB:CC:DD:EE:FF`) pour réveiller le serveur depuis l’écran Serveurs, un widget Glance ou la tuile rapide Android.
- **WOL Multi-nœuds** : Sur un cluster, ajoutez la MAC de chaque nœud (avec IP de broadcast et port optionnels) pour réveiller un nœud précis ou tout le cluster d’un geste.

### 4. Notifications & Affichage PBS
- Activez ou désactivez les **notifications par serveur**.
- Pour les serveurs PBS, choisissez le mode d’affichage de l’onglet **Santé hôte** (`Auto`, `Toujours`, `Masqué`, pratique lorsque PBS est colocalisé sur le même hôte que PVE).

---

## 💾 Vue d’ensemble de la flotte & Export / Import chiffré *(Pro)*

- **Vue d’ensemble flotte** : Apparaît automatiquement en haut de l’écran Serveurs dès que vous gérez **3 serveurs ou plus**, résumant l’état en ligne/hors-ligne et la santé globale.
- **Export / Import chiffré** : Depuis le menu `⋮` en haut à droite de **Serveurs**, exportez tous vos profils (identifiants et clés inclus) dans un fichier chiffré protégé par mot de passe pour sauvegarder ou changer de téléphone.

---

## 🛠️ Dépannage des erreurs de connexion courantes

| Symptôme | Cause probable | Solution |
| :--- | :--- | :--- |
| **HTTP 401 Unauthorized** | Mauvais domaine (`pve` au lieu de `pam`), ticket expiré ou format de token invalide | Vérifiez que `root` utilise `pam`. Contrôlez le format `ID=SECRET` et la validité du token. |
| **HTTP 403 Forbidden** | *Privilege Separation* activée sur le token sans rôle associé | Dans Proxmox, ajoutez une permission API Token sur `/` avec le rôle `PVEAdmin` (ou `PVEAuditor` en lecture seule). |
| **Erreur SSL / Certificat non fiable** | Certificat auto-signé ou renouvelé | Lancez **Tester la connexion**, vérifiez et épinglez la nouvelle empreinte SHA-256. |
| **Délai dépassé hors domicile** | IP locale injoignable sur données mobiles | Configurez **Hôte/Port de secours** et idéalement votre **SSID Wi-Fi local**. |
| **Températures CPU / GPU absentes** | SSH non configuré ou `lm-sensors` absent sur l’hôte | Configurez l’**Onglet 2 (SSH)** avec `root` et installez `lm-sensors` sur le nœud Proxmox. |

---

Suivant : **[2. Création de VM (QEMU) & Conteneurs LXC →](create-vm-lxc.md)**
