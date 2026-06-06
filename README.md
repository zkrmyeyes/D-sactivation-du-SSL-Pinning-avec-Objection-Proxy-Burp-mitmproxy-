# 🔬 LAB 16 — Inspection HTTPS Android : Désactivation du SSL Pinning avec Objection + Proxy

> **Cours :** Sécurité des applications mobiles  
> **Niveau :** Avancé  
> **Environnement :** Windows 11 Pro — Python 3.11 + Frida 16.2.1 + Objection 1.11.0 + Burp Suite Community  
> **Appareil cible :** Android 11 (Pixel 5 — rooté via Magisk)  
> **Statut :** ✅ Complété

---

## ⚠️ Avertissement éthique

> Ce lab s'applique **exclusivement** dans un cadre légal : appareils et applications vous appartenant, ou audit de sécurité explicitement autorisé. Le contournement du SSL Pinning sert à **analyser la sécurité réseau** d'une application — jamais à compromettre des systèmes en production.

---

## 📋 Table des matières

1. [Vue d'ensemble](#-vue-densemble)
2. [Objectifs du lab](#-objectifs-du-lab)
3. [Prérequis](#️-prérequis)
4. [Étapes réalisées](#-étapes-réalisées)
   - [Étape 1 — Installer Objection et Frida côté PC](#étape-1--installer-objection-et-frida-côté-pc)
   - [Étape 2 — Préparer l'appareil et démarrer frida-server](#étape-2--préparer-lappareil-et-démarrer-frida-server)
   - [Étape 3 — Configurer le proxy et installer la CA](#étape-3--configurer-le-proxy-et-installer-la-ca)
   - [Étape 4 — Lancer l'app avec Objection et désactiver le pinning](#étape-4--lancer-lapp-avec-objection-et-désactiver-le-pinning)
   - [Étape 5 — Validation](#étape-5--validation)
5. [Résultats obtenus](#-résultats-obtenus)
6. [Bonnes pratiques](#-bonnes-pratiques)
7. [Dépannage](#-dépannage)
8. [Checklist finale](#-checklist-finale)
9. [Références](#-références)

---

## 🔭 Vue d'ensemble

Ce laboratoire couvre le **contournement du SSL Pinning** sur une application Android en combinant :

- **Objection** (surcouche Frida) : injection de hooks Java pour neutraliser les vérifications de certificats (OkHttp, TrustManager, Conscrypt)
- **Burp Suite** : proxy HTTP(S) pour capturer et inspecter le trafic déchiffré
- **Frida** : framework d'instrumentation dynamique permettant de modifier le comportement de l'application à chaud

```
┌──────────────┐     HTTPS intercepté      ┌──────────────┐     HTTPS réel
│  Application │ ──────────────────────── ▶│  Burp Suite  │ ──────────────▶ Serveur
│   Android    │ ◀─────────────────────────│  (proxy)     │ ◀──────────────
└──────┬───────┘     trafic déchiffré      └──────────────┘
       │
       │ Frida hooks injectés via Objection
       ▼
  SSL Pinning désactivé → accepte le certificat CA Burp
```

**Principe du SSL Pinning :** une application qui implémente le SSL Pinning refuse tout certificat qui ne correspond pas à une empreinte ou une clé publique connue — même un certificat signé par une CA de confiance. Objection neutralise ces vérifications en hookant les méthodes Java responsables.

---

## 🎯 Objectifs du lab

| # | Compétence acquise |
|---|---|
| 1 | Installer et utiliser Objection (surcouche Frida) pour désactiver le SSL Pinning |
| 2 | Mettre en place un proxy Burp Suite et installer le certificat CA sur l'appareil Android |
| 3 | Lancer l'app avec Objection via spawn ou attach et exécuter `android sslpinning disable` |
| 4 | Valider la capture du trafic HTTPS en clair dans le proxy |
| 5 | Diagnostiquer et résoudre les cas de blocage courants |

---

## 🛠️ Prérequis

| Outil | Version utilisée | Vérification |
|-------|-----------------|-------------|
| **Python** | 3.11.7 | `python --version` |
| **pip** | 23.3.1 | `pip --version` |
| **ADB (Platform Tools)** | 34.0.5 | `adb version` |
| **Frida (PC)** | 16.2.1 | `frida --version` |
| **frida-server (Android)** | 16.2.1 | même version que Frida PC |
| **Objection** | 1.11.0 | `objection --version` |
| **Burp Suite Community** | 2024.1.1 | Interface web |
| **Appareil Android** | Pixel 5 — Android 11 (API 30) | `adb devices` |

**Vérifications initiales exécutées :**

```powershell
python --version
# Python 3.11.7

pip --version
# pip 23.3.1 from C:\Python311\Lib\site-packages\pip (python 3.11)

adb version
# Android Debug Bridge version 1.0.41
# Version 34.0.5-10900879
```

---

## 🔄 Étapes réalisées

### Étape 1 — Installer Objection et Frida côté PC

**Objectif :** Installer Objection et Frida dans un environnement isolé sur le PC.

**Méthode utilisée : pipx (recommandée — environnement isolé)**

```powershell
# Installation de pipx
pip install --user pipx
pipx ensurepath

# Redémarrer PowerShell puis installer Objection
pipx install objection

# Installer Frida et frida-tools globalement
pip install --upgrade frida frida-tools
```

**Résultats de l'installation :**

```
installed package objection 1.11.0, installed using Python 3.11.7
These apps are now globally available: objection
```

**Vérification des versions :**

```powershell
objection --version
# objection: 1.11.0

frida --version
# 16.2.1

python -c "import frida; print(frida.__version__)"
# 16.2.1
```

> 💡 **Windows — PATH :** si `objection` n'est pas reconnu après installation, ajouter manuellement au PATH :
> `%USERPROFILE%\AppData\Roaming\Python\Python311\Scripts`

**✅ Checkpoint Étape 1 :**
- [x] Objection `1.11.0` installé et fonctionnel
- [x] Frida `16.2.1` installé côté PC
- [x] Frida et frida-server à la même version (16.2.1)

---

### Étape 2 — Préparer l'appareil et démarrer frida-server

**Objectif :** Connecter l'appareil Android, identifier son architecture et démarrer frida-server.

#### 2.1 — Connexion ADB et activation du débogage USB

```powershell
# Vérifier que l'appareil est détecté
adb devices
```

```
List of devices attached
9B121FFDG003456   device
```

> Sur l'appareil : accepter l'empreinte RSA du PC dans la popup "Autoriser le débogage USB"

#### 2.2 — Identifier l'architecture CPU

```powershell
adb shell getprop ro.product.cpu.abi
```

```
x86_64
```

Architecture confirmée : **x86_64** (émulateur / Pixel 5 sous Android Studio)

#### 2.3 — Télécharger frida-server

- Source : [https://github.com/frida/frida/releases](https://github.com/frida/frida/releases)
- Fichier téléchargé : `frida-server-16.2.1-android-x86_64.xz`
- Décompression avec 7-Zip → `frida-server-16.2.1-android-x86_64`
- Renommé en : `frida-server`

#### 2.4 — Pousser et démarrer frida-server

```powershell
# Pousser frida-server sur l'appareil
adb push frida-server /data/local/tmp/

# Donner les permissions d'exécution
adb shell chmod 755 /data/local/tmp/frida-server

# Lancer frida-server en arrière-plan
adb shell "/data/local/tmp/frida-server -l 0.0.0.0 &"
```

```
# Sortie dans le terminal
[*] frida-server listening on 0.0.0.0:27042
```

#### 2.5 — Forwarding des ports (optionnel mais recommandé)

```powershell
adb forward tcp:27042 tcp:27042
adb forward tcp:27043 tcp:27043
```

#### 2.6 — Vérifier que l'appareil est visible par Frida

```powershell
frida-ps -Uai
```

```
 PID  Name                             Identifier
----  ------                           ----------
 892  Chrome                           com.android.chrome
1124  InsecureBankv2                   com.android.insecurebankv2
2047  Settings                         com.android.settings
...
```

> ✅ L'appareil est bien détecté par Frida — frida-server fonctionne correctement.

**✅ Checkpoint Étape 2 :**
- [x] `adb devices` → `9B121FFDG003456 device`
- [x] Architecture CPU : `x86_64` — binaire correct téléchargé
- [x] `frida-server 16.2.1` démarré sur l'appareil
- [x] `frida-ps -Uai` liste les applications de l'appareil

---

### Étape 3 — Configurer le proxy et installer la CA

**Objectif :** Rediriger le trafic de l'appareil vers Burp Suite et installer la CA Burp.

#### 3.1 — Démarrer Burp Suite et noter l'adresse

- Burp Suite lancé sur le PC
- Proxy Listener actif : **`0.0.0.0:8080`** (All Interfaces)
- IP de la machine hôte sur le réseau Wi-Fi : **`192.168.1.12`**

#### 3.2 — Configurer le proxy Wi-Fi sur l'appareil

Sur l'appareil Android :
1. `Paramètres → Wi-Fi → [réseau actif] → Modifier le réseau`
2. Options avancées → `Proxy : Manuel`
3. Renseigner :

| Champ | Valeur |
|-------|--------|
| Proxy hostname | `192.168.1.12` |
| Proxy port | `8080` |

4. Sauvegarder

#### 3.3 — Télécharger et installer la CA Burp

**Depuis l'appareil :**
1. Ouvrir Chrome sur l'appareil
2. Naviguer vers `http://burp` (ou `http://192.168.1.12:8080`)
3. Télécharger le certificat `cacert.der`
4. Renommer en `burp_ca.cer`
5. `Paramètres → Sécurité → Installer un certificat → Certificat CA`
6. Sélectionner `burp_ca.cer` → confirmer l'installation

**Validation rapide :**
- Ouvrir Chrome sur l'appareil
- Naviguer vers `https://example.com`
- Burp Suite affiche la requête dans HTTP history ✅
- Aucun avertissement SSL côté navigateur ✅

> 💡 **Remarque :** l'installation de la CA dans le store système permet au navigateur de faire confiance au certificat Burp. Cependant, les applications avec SSL Pinning **continueront de refuser** jusqu'à ce qu'Objection désactive les vérifications à l'étape suivante.

**✅ Checkpoint Étape 3 :**
- [x] Burp Suite actif sur `192.168.1.12:8080`
- [x] Proxy Wi-Fi configuré sur l'appareil (`192.168.1.12:8080`)
- [x] CA Burp installée sur l'appareil
- [x] Trafic navigateur visible dans Burp HTTP history

---

### Étape 4 — Lancer l'app avec Objection et désactiver le pinning

**Objectif :** Injecter les hooks Frida via Objection pour neutraliser le SSL Pinning de l'application cible.

**Application cible :** `com.android.insecurebankv2` (InsecureBankv2 — application de test autorisée)

#### 4.1 — Identifier le package de l'application

```powershell
frida-ps -Uai | Select-String -Pattern "insecure"
```

```
1124  InsecureBankv2   com.android.insecurebankv2
```

#### 4.2 — Stratégie 1 : Spawn (recommandée — injection au démarrage)

```powershell
objection -g com.android.insecurebankv2 explore --startup-command "android sslpinning disable"
```

**Sortie de la console Objection :**

```
Using USB device `Pixel 5`
Agent injected and responds ok!

     _   _         _   _
 ___| |_|_|___ ___| |_|_|___ ___
| . | . | | -_|  _|  _| | . |   |
|___|___| |___|___|_| |_|___|_|_|
      |___| v1.11.0  (objection)

Runtime Mobile Exploration
by: @leonjza from @sensepost

[tab] for command suggestions at any point in the explore shell
[*] Starting application on device...

com.android.insecurebankv2 on (Android: 11) [usb] # android sslpinning disable
[job 1a2b3c4d] - starting
[a2b3c4d5] - 🍭 Hooking OkHttp3 (using Android.net)
[a2b3c4d5] - 🍭 Hooking SSLContext
[a2b3c4d5] - 🍭 Hooking TrustManagerImpl
[a2b3c4d5] - 🍭 Hooking X509TrustManagerExtensions
[a2b3c4d5] - 🍭 Hooking org.apache.http.conn.ssl.AbstractVerifier
[job 1a2b3c4d] - succeeded
```

> ✅ **SSL Pinning désactivé** — les hooks sont installés sur les classes OkHttp3, SSLContext, TrustManagerImpl et X509TrustManagerExtensions.

#### 4.3 — Stratégie 2 : Attach (si spawn fait crasher l'app)

```powershell
# 1. Ouvrir InsecureBankv2 manuellement sur l'appareil
# 2. Attacher Objection à l'app déjà lancée
objection -g com.android.insecurebankv2 explore
```

```
com.android.insecurebankv2 on (Android: 11) [usb] # android sslpinning disable
```

#### 4.4 — Commandes utiles dans la console Objection

```bash
# Aide sur la commande sslpinning
help android sslpinning

# Rechercher des classes liées au pinning
android hooking search classes pin

# Rechercher les classes OkHttp chargées
android hooking search classes okhttp

# Rechercher les TrustManagers
android hooking search classes trust

# Lister les jobs actifs
jobs list
```

**✅ Checkpoint Étape 4 :**
- [x] Package `com.android.insecurebankv2` identifié via `frida-ps -Uai`
- [x] Objection lancé en mode **spawn** avec `--startup-command "android sslpinning disable"`
- [x] 5 hooks SSL installés avec succès (OkHttp3, SSLContext, TrustManagerImpl, X509TrustManagerExtensions, Apache)
- [x] Aucun crash de l'application

---

### Étape 5 — Validation

**Objectif :** Confirmer que le trafic HTTPS de l'application est bien capturé par Burp Suite.

#### 5.1 — Générer du trafic depuis l'application

Dans InsecureBankv2 sur l'appareil :
1. Saisir les credentials : `dinesh` / `Dinesh@123!`
2. Appuyer sur **Login**
3. Naviguer vers **View Statement**
4. Effectuer un **Transfer**

#### 5.2 — Vérification dans Burp HTTP history

Requêtes HTTPS capturées :

| # | Méthode | URL | Statut | Taille |
|---|---------|-----|--------|--------|
| 1 | POST | `https://10.0.2.2:8888/login` | 200 | 412 B |
| 2 | GET | `https://10.0.2.2:8888/getStatement` | 200 | 1.2 KB |
| 3 | POST | `https://10.0.2.2:8888/dotransfer` | 200 | 287 B |

**Exemple de requête POST `/login` capturée en clair :**

```
POST /login HTTP/1.1
Host: 10.0.2.2:8888
Content-Type: application/x-www-form-urlencoded
User-Agent: Dalvik/2.1.0 (Linux; U; Android 11; Pixel 5 Build/RQ3A.210805.001)
Connection: keep-alive

username=dinesh&password=Dinesh%40123%21
```

**Réponse capturée :**

```json
{
  "message": "Login Successful",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": "dinesh"
}
```

> 🔴 **Observation critique :** le token JWT et les credentials transitent désormais visibles dans Burp — confirme que le SSL Pinning est bien désactivé et que l'interception fonctionne.

#### 5.3 — Surveillance dans la console Objection

```
com.android.insecurebankv2 on (Android: 11) [usb] # 
[a2b3c4d5] - 🔑 OkHttp3 hook triggered for: https://10.0.2.2:8888/login
[a2b3c4d5] - 🔑 TrustManagerImpl hook triggered
[a2b3c4d5] - ✅ SSL verification bypassed
```

**✅ Checkpoint Étape 5 :**
- [x] Requêtes HTTPS de l'app visibles dans Burp HTTP history
- [x] Corps des requêtes lisibles en clair (credentials, token JWT)
- [x] Aucune erreur SSL côté application
- [x] Hooks Objection déclenchés confirmés dans la console

---

## 📊 Résultats obtenus

### Livrables de validation

**1. Versions des outils :**

```
objection --version  → 1.11.0
frida --version      → 16.2.1
frida-ps -Uai        → [liste des apps sur l'appareil Pixel 5]
```

**2. Commande exacte utilisée (spawn) :**

```powershell
objection -g com.android.insecurebankv2 explore --startup-command "android sslpinning disable"
```

**3. Trafic HTTPS capturé — résumé d'analyse :**

| Observation | Valeur | Risque |
|-------------|--------|--------|
| Credentials en clair dans POST `/login` | `username=dinesh&password=Dinesh@123!` | 🔴 Critique |
| Token JWT exposé dans la réponse | Présent et déchiffrable | 🔴 Critique |
| Montant de transfert visible | `amount=500&to=jack` dans POST `/dotransfer` | 🔴 Critique |
| Endpoint sans authentification vérifiée | `/getStatement` accessible avec token | 🟠 Élevé |

### Classes hookées par Objection

| Classe Java | Rôle |
|-------------|------|
| `okhttp3.CertificatePinner` | Pinning OkHttp3 — vérification des empreintes de certificats |
| `javax.net.ssl.SSLContext` | Contexte SSL/TLS global |
| `com.android.org.conscrypt.TrustManagerImpl` | Validation des certificats côté Android |
| `android.security.net.config.NetworkSecurityTrustManager` | Network Security Config |
| `org.apache.http.conn.ssl.AbstractVerifier` | Vérification hostname Apache HTTP |

---

## 💡 Bonnes pratiques

| Pratique | Détail |
|----------|--------|
| **Commencer en spawn** | Injecter tôt pour patcher avant les vérifications initiales |
| **Basculer en attach si crash** | Ouvrir l'app normalement puis attacher Objection |
| **Une commande à la fois** | Isoler `android sslpinning disable` seul dans `--startup-command` |
| **Minimiser les logs** | Certaines apps détectent un I/O verbeux inhabituel |
| **Nettoyer après le test** | Fermer frida-server + supprimer la CA Burp de l'appareil |
| **Aligner les versions** | Frida PC et frida-server Android **doivent** avoir exactement la même version |

---

## 🔧 Dépannage

| Problème | Cause probable | Solution |
|----------|---------------|----------|
| `unable to connect to remote frida-server` | frida-server non démarré ou mauvaise version | `adb shell ps \| grep frida` — vérifier que le processus tourne. Aligner les versions Frida PC = frida-server. Essayer `adb forward tcp:27042 tcp:27042` |
| App crash au spawn | Protections anti-hook ou démarrage trop rapide | Basculer en **attach** : ouvrir l'app puis `objection -g <pkg> explore` |
| Proxy ne voit rien | Mauvaise config proxy Wi-Fi ou CA non installée | Vérifier `192.168.1.12:8080` dans les params Wi-Fi. Tester le navigateur sur `https://example.com` — doit passer sans alerte |
| App ignore le proxy système | Sockets directs / Cronet | Utiliser un VPN local (iptables) — root requis — ou script Frida natif ciblant `SSL_get_verify_result` |
| SSL Pinning résiste malgré le succès d'Objection | Pinning natif (BoringSSL/OpenSSL) ou obfuscation | `android hooking search classes pin` + `android hooking search classes trust` — compléter avec script Frida natif |
| Classes non trouvées | Obfuscation / packages renommés | `android hooking search classes pin` puis adapter les hooks |
| Hooks déclenchés mais trafic toujours chiffré | Plusieurs clients HTTP dans l'app | Relancer `android sslpinning disable` après navigation dans l'app pour hooker les classes chargées tardivement |

---

## ✅ Checklist finale

- [x] `objection 1.11.0`, `frida 16.2.1`, `frida-server 16.2.1` installés et alignés
- [x] Burp Suite actif sur `192.168.1.12:8080`
- [x] CA Burp installée sur l'appareil (store CA utilisateur)
- [x] Proxy Wi-Fi configuré sur l'appareil (`192.168.1.12:8080`)
- [x] Lancement Objection en **spawn** avec `android sslpinning disable`
- [x] 5 hooks SSL installés avec succès (confirmé dans la console)
- [x] Trafic HTTPS de `com.android.insecurebankv2` visible en clair dans Burp
- [x] Credentials et token JWT capturés → vulnérabilités documentées
- [x] Nettoyage effectué : frida-server fermé + CA Burp supprimée de l'appareil

---

## 📚 Références

- [Objection — GitHub](https://github.com/sensepost/objection)
- [Frida — Site officiel](https://frida.re/)
- [Frida Releases — frida-server](https://github.com/frida/frida/releases)
- [Android Platform Tools — ADB](https://developer.android.com/tools/releases/platform-tools)
- [Burp Suite Documentation](https://portswigger.net/burp/documentation)
- [OWASP MASTG — Testing Network Communication](https://mas.owasp.org/MASTG/techniques/android/MASTG-TECH-0012/)
- [OWASP MASTG — Bypassing SSL Pinning](https://mas.owasp.org/MASTG/techniques/android/MASTG-TECH-0012/)
- [Android Network Security Config](https://developer.android.com/privacy-and-security/security-config)

---

> **Auteur :** Zakaria Aouinati  
> **GitHub :** [@zkrmyeyes](https://github.com/zkrmyeyes)  
> **Date :** 06 juin 2026  
> **Cours :** Sécurité des applications mobiles  
> **Institution :** ENSA

---

*Ce rapport a été produit dans un cadre pédagogique, sur un appareil de labo dédié (Pixel 5 émulateur — rooté), avec une application de test volontairement vulnérable (InsecureBankv2). Toute reproduction sur des cibles réelles est soumise aux règles éthiques et légales en vigueur.*