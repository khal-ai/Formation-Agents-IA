# 🚀 Installer n8n avec Docker sur Mac et Windows

**Guide complet pour débutants, pas à pas**

---

## 📑 Sommaire

1. [Ce que vous allez faire](#1--ce-que-vous-allez-faire)
2. [Vocabulaire : les 4 mots à connaître](#2--vocabulaire--les-4-mots-à-connaître)
3. [Prérequis](#3--prérequis)
4. [Partie A : Installer Docker Desktop sur Mac](#4--partie-a--installer-docker-desktop-sur-mac)
5. [Partie B : Installer Docker Desktop sur Windows](#5--partie-b--installer-docker-desktop-sur-windows)
6. [Vérifier que Docker fonctionne](#6--vérifier-que-docker-fonctionne)
7. [Créer le container n8n](#7--créer-le-container-n8n)
8. [Ouvrir n8n dans le navigateur (localhost)](#8--ouvrir-n8n-dans-le-navigateur-localhost)
9. [Gérer son container au quotidien](#9--gérer-son-container-au-quotidien)
10. [Méthode alternative : tout faire depuis l'interface Docker Desktop](#10--méthode-alternative--tout-faire-depuis-linterface-docker-desktop)
11. [Mettre à jour n8n](#11--mettre-à-jour-n8n)
12. [Dépannage : les problèmes classiques](#12--dépannage--les-problèmes-classiques)
13. [Aide-mémoire (cheat sheet)](#13--aide-mémoire-cheat-sheet)

---

## 1. 🎯 Ce que vous allez faire

À la fin de ce guide, vous aurez :

- ✅ **Docker Desktop** installé sur votre ordinateur
- ✅ Un **container n8n** qui tourne
- ✅ n8n accessible dans votre navigateur à l'adresse **http://localhost:5678**
- ✅ Vos workflows **sauvegardés** même si vous éteignez ou supprimez le container

**Durée estimée :** 20 à 30 minutes (la plus grande partie est le téléchargement).

---

## 2. 📖 Vocabulaire : les 4 mots à connaître

Pas de panique, voici tout ce qu'il faut comprendre pour commencer.

| Mot | Explication simple | Analogie |
|---|---|---|
| **Docker** | Un outil qui permet de faire tourner des applications dans des « boîtes » isolées | Un logiciel de machines virtuelles très léger |
| **Image** | Le « modèle » d'une application, téléchargé depuis Internet | La recette de cuisine |
| **Container** | Une image qui est en train de tourner | Le plat cuisiné à partir de la recette |
| **Volume** | Un espace de stockage qui survit même si le container est supprimé | Un disque dur externe branché sur le container |

> 💡 **Pourquoi Docker pour n8n ?**
> Docker évite d'installer Node.js et des dépendances à la main. C'est plus propre, plus rapide, et identique sur Mac et Windows.

---

## 3. ✅ Prérequis

### Pour tout le monde

- Une **connexion Internet** (Docker Desktop pèse environ 500 Mo, l'image n8n environ 1 Go)
- Environ **10 Go d'espace disque** libre
- **4 Go de RAM minimum** (8 Go recommandés)
- Les **droits administrateur** sur l'ordinateur

### Spécifique à Mac

- macOS récent (Docker Desktop supporte généralement les **3 dernières versions de macOS**)
- Savoir si votre Mac a une **puce Apple** (M1, M2, M3, M4…) ou une **puce Intel** (voir ci-dessous)

### Spécifique à Windows

- **Windows 10 (64 bits)** ou **Windows 11**
- La **virtualisation** activée sur l'ordinateur (c'est le cas par défaut sur la plupart des PC récents)

> ⚠️ **Licence Docker Desktop :** Docker Desktop est gratuit pour un usage personnel, l'éducation, l'open source et les petites entreprises. Les grandes entreprises (plus de 250 employés ou plus de 10 M$ de chiffre d'affaires) doivent prendre un abonnement payant. Pour une formation, c'est gratuit.

---

## 4. 🍎 Partie A : Installer Docker Desktop sur Mac

### Étape 1 : Identifier la puce de votre Mac

Docker propose **deux versions** différentes. Il faut choisir la bonne.

1. Cliquez sur le menu **Apple ** en haut à gauche de l'écran
2. Cliquez sur **« À propos de ce Mac »**
3. Regardez la ligne **« Puce »** ou **« Processeur »** :
   - Si vous lisez **Apple M1 / M2 / M3 / M4** → vous avez une **puce Apple (Apple Silicon)**
   - Si vous lisez **Intel** → vous avez une **puce Intel**

📝 **Notez-le bien**, vous en aurez besoin à l'étape suivante.

### Étape 2 : Télécharger Docker Desktop

1. Ouvrez votre navigateur et allez sur : **https://www.docker.com/products/docker-desktop/**
2. Cliquez sur **« Download Docker Desktop »**
3. Choisissez **« Download for Mac »** :
   - **Apple Silicon** si vous avez une puce M1/M2/M3/M4
   - **Intel chip** si vous avez une puce Intel
4. Un fichier **`Docker.dmg`** se télécharge (dans votre dossier *Téléchargements*)

### Étape 3 : Installer Docker Desktop

1. **Double-cliquez** sur le fichier `Docker.dmg`
2. Une fenêtre s'ouvre : **glissez l'icône Docker (la baleine) dans le dossier Applications**
3. Attendez la fin de la copie
4. Ouvrez le **Launchpad** (ou le dossier *Applications*) et cliquez sur **Docker**
5. macOS vous demande une confirmation (« Docker est une application téléchargée sur Internet ») → cliquez sur **Ouvrir**
6. Saisissez le **mot de passe de votre Mac** si on vous le demande (Docker a besoin d'installer des composants réseau)

### Étape 4 : Accepter les conditions et finaliser

1. Cliquez sur **« Accept »** pour accepter les conditions d'utilisation
2. Choisissez **« Use recommended settings »** (réglages recommandés)
3. Vous pouvez **ignorer la création de compte** : cliquez sur **« Skip »** ou « Continue without signing in »
4. Docker Desktop démarre. Attendez que la baleine dans la **barre de menu en haut** arrête de s'animer

### ✅ Comment savoir que c'est prêt ?

- L'icône de la baleine 🐳 est visible dans la **barre de menus** (en haut à droite)
- En bas à gauche de la fenêtre Docker Desktop, vous voyez une pastille **verte** avec **« Engine running »**

➡️ **Passez directement à la section [6. Vérifier que Docker fonctionne](#6--vérifier-que-docker-fonctionne).**

---

## 5. 🪟 Partie B : Installer Docker Desktop sur Windows

Sur Windows, Docker utilise **WSL 2** (Windows Subsystem for Linux), un composant de Windows qui permet de faire tourner Linux. Docker Desktop s'en occupe généralement tout seul, mais on va s'assurer que tout est prêt.

### Étape 1 : Vérifier que la virtualisation est activée

1. Faites un clic droit sur la **barre des tâches** (la barre en bas) → **Gestionnaire des tâches**
   *(ou appuyez sur `Ctrl + Maj + Échap`)*
2. Si la fenêtre est très petite, cliquez sur **« Plus de détails »**
3. Allez dans l'onglet **Performances** → cliquez sur **UC** (processeur)
4. En bas à droite, cherchez la ligne **« Virtualisation »** :
   - **Activé** ✅ → parfait, continuez
   - **Désactivé** ❌ → voir [le dépannage](#-virtualisation-désactivée)

### Étape 2 : Installer WSL 2

1. Cliquez sur le **menu Démarrer** et tapez **`PowerShell`**
2. Faites un **clic droit** sur **« Windows PowerShell »** → **« Exécuter en tant qu'administrateur »**
3. Cliquez sur **Oui** quand Windows demande l'autorisation
4. Tapez la commande suivante puis appuyez sur **Entrée** :

```powershell
wsl --install
```

5. Attendez la fin du téléchargement et de l'installation
6. **Redémarrez votre ordinateur** quand c'est demandé

> 💡 Si le message indique que WSL est **déjà installé**, c'est très bien : passez à l'étape suivante.
> Vous pouvez aussi lancer `wsl --update` pour vous assurer qu'il est à jour.

> ℹ️ Après le redémarrage, une fenêtre noire (Ubuntu) peut s'ouvrir et vous demander de créer un nom d'utilisateur et un mot de passe. Faites-le si c'est demandé (notez-les), sinon fermez simplement la fenêtre.

### Étape 3 : Télécharger Docker Desktop

1. Ouvrez votre navigateur et allez sur : **https://www.docker.com/products/docker-desktop/**
2. Cliquez sur **« Download Docker Desktop »**
3. Choisissez **« Download for Windows »** (AMD64 pour la grande majorité des PC ; ARM64 uniquement pour les PC à processeur ARM comme certains Surface)
4. Le fichier **`Docker Desktop Installer.exe`** se télécharge

### Étape 4 : Installer Docker Desktop

1. **Double-cliquez** sur `Docker Desktop Installer.exe`
2. Cliquez sur **Oui** si Windows demande l'autorisation de modifier l'appareil
3. Dans la fenêtre de configuration, **laissez cochée** l'option :
   - ☑️ **« Use WSL 2 instead of Hyper-V »** (recommandé)
4. Cliquez sur **OK** puis attendez la fin de l'installation (quelques minutes)
5. Cliquez sur **« Close and restart »** (ou « Close » puis redémarrez manuellement) pour **redémarrer l'ordinateur**

### Étape 5 : Lancer et configurer Docker Desktop

1. Après le redémarrage, Docker Desktop se lance généralement automatiquement. Sinon, ouvrez-le depuis le **menu Démarrer**
2. Acceptez les **conditions d'utilisation** (« Accept »)
3. Choisissez **« Use recommended settings »**
4. Vous pouvez **ignorer la création de compte** (« Skip » ou « Continue without signing in »)
5. Attendez que Docker démarre (la baleine 🐳 en bas à droite de l'écran s'anime, puis se fixe)

### ✅ Comment savoir que c'est prêt ?

- L'icône de la baleine 🐳 est visible dans la **zone de notification** (en bas à droite, près de l'horloge). Si vous ne la voyez pas, cliquez sur la petite flèche ^
- En bas à gauche de la fenêtre Docker Desktop, la pastille est **verte** avec **« Engine running »**

---

## 6. 🔍 Vérifier que Docker fonctionne

Cette étape est **identique sur Mac et Windows**. On va ouvrir un **terminal** et taper une commande.

### Ouvrir un terminal

| Système | Comment faire |
|---|---|
| **Mac** | Appuyez sur `Cmd + Espace`, tapez **`Terminal`**, appuyez sur Entrée |
| **Windows** | Menu Démarrer → tapez **`PowerShell`** → cliquez sur **« Windows PowerShell »** (pas besoin d'être administrateur ici) |

### Tester Docker

Tapez cette commande puis appuyez sur **Entrée** :

```bash
docker --version
```

✅ **Résultat attendu :** une ligne du type
```
Docker version 27.x.x, build xxxxxxx
```
(Le numéro peut être différent, ce n'est pas grave.)

Puis testez que le moteur répond vraiment :

```bash
docker run hello-world
```

✅ **Résultat attendu :** Docker télécharge une mini-image puis affiche un message commençant par :
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

🎉 **Bravo, Docker fonctionne !**

> ❌ Si vous obtenez une erreur du type `Cannot connect to the Docker daemon` ou `error during connect`, c'est que **Docker Desktop n'est pas lancé** (ou pas encore prêt). Ouvrez Docker Desktop, attendez la pastille verte, puis réessayez.

---

## 7. 🐳 Créer le container n8n

On va maintenant faire tourner n8n. Il y a **2 commandes** à lancer, dans l'ordre.

### Étape 1 : Créer le volume (pour ne pas perdre vos données)

Le volume est l'endroit où n8n stocke vos **workflows, identifiants et réglages**. Sans lui, tout serait perdu à la suppression du container.

```bash
docker volume create n8n_data
```

✅ **Résultat attendu :** le terminal affiche simplement `n8n_data`.

### Étape 2 : Lancer le container n8n

Choisissez la commande correspondant à votre système. Le plus simple, pour débuter, est la **version sur une seule ligne** : copiez-collez-la telle quelle.

#### 🍎 Sur Mac (Terminal) et 🪟 Sur Windows (PowerShell) : version une ligne

```bash
docker run -d --name n8n --restart unless-stopped -p 5678:5678 -e GENERIC_TIMEZONE="Europe/Paris" -e TZ="Europe/Paris" -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

> ✅ Cette commande fonctionne **telle quelle** sur Mac et sur Windows PowerShell.
> ⚠️ Pour **changer de fuseau horaire**, remplacez `Europe/Paris` par le vôtre (ex. `America/Montreal`, `Europe/Brussels`, `Africa/Casablanca`…). Les deux occurrences doivent être modifiées.

#### 📖 Que fait chaque partie de la commande ?

| Partie | Rôle |
|---|---|
| `docker run` | Crée et démarre un nouveau container |
| `-d` | Mode **détaché** : le container tourne en arrière-plan, votre terminal reste libre |
| `--name n8n` | Donne le **nom « n8n »** au container (plus facile à retrouver) |
| `--restart unless-stopped` | Redémarre automatiquement n8n quand Docker démarre, sauf si vous l'avez arrêté vous-même |
| `-p 5678:5678` | Relie le **port 5678 de votre ordinateur** au port 5678 du container. C'est ce qui permet d'ouvrir n8n dans le navigateur |
| `-e GENERIC_TIMEZONE="Europe/Paris"` | Fuseau horaire utilisé par les nœuds de planification (Schedule Trigger, Cron…) |
| `-e TZ="Europe/Paris"` | Fuseau horaire du système dans le container |
| `-v n8n_data:/home/node/.n8n` | Branche le **volume `n8n_data`** sur le dossier où n8n stocke ses données |
| `docker.n8n.io/n8nio/n8n` | L'**image** officielle de n8n à télécharger et lancer |

#### Version multi-lignes (optionnelle, plus lisible)

Pour les curieux : on peut découper la commande sur plusieurs lignes. **Attention, le caractère de fin de ligne change selon le système.**

**Mac (Terminal), caractère `\`**

```bash
docker run -d \
  --name n8n \
  --restart unless-stopped \
  -p 5678:5678 \
  -e GENERIC_TIMEZONE="Europe/Paris" \
  -e TZ="Europe/Paris" \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

**Windows (PowerShell), caractère `` ` `` (accent grave / backtick)**

```powershell
docker run -d `
  --name n8n `
  --restart unless-stopped `
  -p 5678:5678 `
  -e GENERIC_TIMEZONE="Europe/Paris" `
  -e TZ="Europe/Paris" `
  -v n8n_data:/home/node/.n8n `
  docker.n8n.io/n8nio/n8n
```

> 💡 Sur un clavier AZERTY Windows, le backtick `` ` `` s'obtient avec `Alt Gr + 7`.
> ⚠️ Ne mélangez pas : `\` ne fonctionne **pas** dans PowerShell, et `` ` `` ne fonctionne **pas** dans le Terminal Mac. En cas de doute, utilisez la version une ligne.

### Étape 3 : Observer le téléchargement

Au **premier lancement**, Docker télécharge l'image n8n. Vous verrez plusieurs lignes comme :

```
Unable to find image 'docker.n8n.io/n8nio/n8n:latest' locally
latest: Pulling from n8nio/n8n
...
Status: Downloaded newer image for docker.n8n.io/n8nio/n8n:latest
a1b2c3d4e5f6...
```

⏳ Cela peut prendre **de 1 à 5 minutes** selon votre connexion. C'est normal.

À la fin, le terminal affiche une longue suite de lettres et de chiffres (l'**identifiant du container**) : **c'est bon signe**, votre container est créé.

### Étape 4 : Vérifier que le container tourne

```bash
docker ps
```

✅ **Résultat attendu :** une ligne contenant `n8n` et `Up X seconds` :

```
CONTAINER ID   IMAGE                      ...   STATUS         PORTS                    NAMES
a1b2c3d4e5f6   docker.n8n.io/n8nio/n8n    ...   Up 10 seconds  0.0.0.0:5678->5678/tcp   n8n
```

Vous pouvez aussi afficher les journaux (logs) de n8n :

```bash
docker logs n8n
```

Cherchez cette ligne qui confirme que n8n est prêt :

```
Editor is now accessible via:
http://localhost:5678
```

> ⏱️ n8n met parfois **20 à 30 secondes** à démarrer. Si le message n'apparaît pas tout de suite, patientez un peu et relancez `docker logs n8n`.

---

## 8. 🌐 Ouvrir n8n dans le navigateur (localhost)

### Étape 1 : Ouvrir l'adresse

Ouvrez votre navigateur (Chrome, Firefox, Safari, Edge…) et tapez dans la **barre d'adresse** :

```
http://localhost:5678
```

Puis appuyez sur **Entrée**.

#### 🤔 Que veut dire « localhost:5678 » ?

- **`localhost`** = « cet ordinateur-ci ». C'est une adresse spéciale qui désigne **votre propre machine**
- **`5678`** = le **numéro de port**, c'est-à-dire la « porte » que nous avons ouverte avec `-p 5678:5678`

> 💡 Mettez cette page en **favori** : vous la réutiliserez à chaque séance.

### Étape 2 : Créer le compte propriétaire (premier lancement)

Au premier accès, n8n affiche un écran **« Set up owner account »** (création du compte propriétaire) :

1. Renseignez votre **adresse e-mail**
2. Renseignez votre **prénom** et votre **nom**
3. Choisissez un **mot de passe** (minimum 8 caractères, avec au moins 1 chiffre et 1 majuscule)
4. Cliquez sur **« Next »**

> 🔒 **Ce compte est 100 % local.** Il est stocké dans votre volume Docker, sur votre ordinateur. Ce n'est pas un compte sur un serveur n8n. **Notez bien le mot de passe** : en cas d'oubli, la récupération est plus compliquée en local.

### Étape 3 : Questionnaire de bienvenue

n8n peut vous poser quelques questions (votre métier, la taille de votre entreprise…) et vous proposer de recevoir une **clé de licence gratuite** pour débloquer certaines fonctionnalités de la version communautaire.

- Vous pouvez **répondre ou passer** (« Skip »)
- Si on vous propose la **clé de licence gratuite (Community)**, vous pouvez la demander par e-mail, c'est facultatif

### 🎉 Vous y êtes !

Vous arrivez sur l'interface de n8n avec la page **« Workflows »** vide. Vous pouvez cliquer sur **« Create Workflow »** pour commencer à créer votre premier workflow.

---

## 9. 🔧 Gérer son container au quotidien

Vous n'avez **pas besoin de recréer** le container à chaque fois. Voici les commandes utiles (à taper dans le terminal).

| Action | Commande |
|---|---|
| Voir les containers **en cours** | `docker ps` |
| Voir **tous** les containers (même arrêtés) | `docker ps -a` |
| **Arrêter** n8n | `docker stop n8n` |
| **Démarrer** n8n (après un arrêt) | `docker start n8n` |
| **Redémarrer** n8n | `docker restart n8n` |
| Voir les **logs** | `docker logs n8n` |
| Suivre les logs **en direct** (quittez avec `Ctrl + C`) | `docker logs -f n8n` |
| **Supprimer** le container (⚠️ les données restent dans le volume) | `docker stop n8n` puis `docker rm n8n` |

### 💾 Que devient mon travail si j'éteins mon ordinateur ?

- **Vos workflows sont conservés**, grâce au volume `n8n_data`
- Au redémarrage de l'ordinateur, **lancez Docker Desktop**. Grâce à `--restart unless-stopped`, le container n8n redémarre tout seul
- Si ce n'est pas le cas : `docker start n8n`

### ⚠️ Important à savoir

- **Si Docker Desktop est fermé, n8n ne fonctionne pas** (et `localhost:5678` ne répond pas)
- **Supprimer le container ≠ supprimer les données.** Les données ne disparaissent que si vous supprimez aussi le **volume** :
  ```bash
  docker volume rm n8n_data
  ```
  ❌ **Ne faites cette commande que si vous voulez TOUT effacer** (workflows, identifiants, compte).
- **Les workflows qui reposent sur un déclencheur automatique** (Schedule, Webhook…) ne s'exécutent que si le container tourne, donc si l'ordinateur est allumé et Docker lancé

---

## 10. 🖱️ Méthode alternative : tout faire depuis l'interface Docker Desktop

Docker Desktop permet de **voir et contrôler** vos containers sans taper de commande. Parfait pour les débutants qui préfèrent cliquer.

### Gérer le container existant

1. Ouvrez **Docker Desktop**
2. Dans le menu de gauche, cliquez sur **« Containers »**
3. Vous voyez la ligne **`n8n`** avec son statut (**Running** = en cours)
4. Sur cette ligne, vous pouvez :
   - ▶️ **Démarrer** / ⏹️ **Arrêter** avec les boutons d'action à droite
   - Cliquer sur le **lien du port (`5678:5678`)** : cela **ouvre directement n8n** dans votre navigateur
   - Cliquer sur le **nom `n8n`** pour voir les **logs**, les fichiers et les statistiques
   - 🗑️ **Supprimer** avec l'icône de corbeille

### Créer le container en cliquant (sans terminal)

1. Allez dans **« Images »** (menu de gauche) puis utilisez la barre de recherche en haut de Docker Desktop (🔍) et tapez **`n8nio/n8n`**
2. Sélectionnez l'image **`n8nio/n8n`** puis cliquez sur **« Pull »** pour la télécharger
3. Une fois l'image téléchargée, dans **« Images »**, cliquez sur le bouton ▶️ **Run** à droite de `n8nio/n8n`
4. Cliquez sur **« Optional settings »** et renseignez :
   - **Container name :** `n8n`
   - **Host port :** `5678`
   - **Volumes → Host path :** `n8n_data` (créera le volume) → **Container path :** `/home/node/.n8n`
   - **Environment variables :** `GENERIC_TIMEZONE` = `Europe/Paris` et `TZ` = `Europe/Paris`
5. Cliquez sur **« Run »**

> 💡 Cette méthode est plus longue et plus sujette aux erreurs de saisie que la ligne de commande. Pour la formation, **la ligne de commande reste recommandée**, et l'interface graphique sert surtout à **surveiller** et **arrêter/démarrer**.

---

## 11. 🔄 Mettre à jour n8n

n8n sort de nouvelles versions très régulièrement. Pour mettre à jour **sans perdre vos workflows**, suivez ces 4 étapes **dans l'ordre** :

```bash
# 1. Arrêter le container
docker stop n8n

# 2. Supprimer le container (les données restent dans le volume n8n_data)
docker rm n8n

# 3. Télécharger la dernière image
docker pull docker.n8n.io/n8nio/n8n

# 4. Relancer un container avec la même commande qu'avant
docker run -d --name n8n --restart unless-stopped -p 5678:5678 -e GENERIC_TIMEZONE="Europe/Paris" -e TZ="Europe/Paris" -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

✅ Vos workflows et vos identifiants sont toujours là, car le volume `n8n_data` n'a pas été touché.

> 💡 **Conseil pour une formation :** pour que **tous les participants aient exactement la même version**, vous pouvez fixer un numéro de version à la place de `latest`, par exemple `docker.n8n.io/n8nio/n8n:1.xx.x`. Vérifiez les versions disponibles sur la page des *releases* de n8n sur GitHub.

---

## 12. 🩺 Dépannage : les problèmes classiques

### ❌ `Cannot connect to the Docker daemon` / `error during connect`

**Cause :** Docker Desktop n'est pas lancé ou pas encore prêt.
**Solution :** ouvrez Docker Desktop et attendez la pastille verte **« Engine running »**, puis relancez la commande.

---

### ❌ `localhost:5678` : « Impossible de se connecter » / « Ce site est inaccessible »

Vérifiez dans l'ordre :

1. **Docker Desktop est-il lancé ?** (pastille verte)
2. **Le container tourne-t-il ?** `docker ps` doit afficher `n8n` avec `Up`
   - Si absent : `docker ps -a` pour voir s'il est arrêté, puis `docker start n8n`
3. **A-t-il fini de démarrer ?** `docker logs n8n` : attendez le message *« Editor is now accessible via http://localhost:5678 »*
4. **Avez-vous bien tapé `http://localhost:5678`** (et non `https://`) ?
5. **Le `-p 5678:5678` figurait-il dans la commande ?** Sinon, supprimez le container (`docker rm -f n8n`) et recréez-le avec la bonne commande

---

### ❌ `port is already allocated` / `Bind for 0.0.0.0:5678 failed`

**Cause :** le port 5678 est déjà utilisé (souvent par un ancien container n8n, ou par un autre programme).

**Solution 1 :** supprimer l'ancien container

```bash
docker rm -f n8n
```

puis relancer la commande `docker run`.

**Solution 2 :** utiliser un autre port sur votre ordinateur, par exemple **5679** :

```bash
docker run -d --name n8n --restart unless-stopped -p 5679:5678 -e GENERIC_TIMEZONE="Europe/Paris" -e TZ="Europe/Paris" -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

Vous ouvrirez alors **http://localhost:5679**.

---

### ❌ `The container name "/n8n" is already in use`

**Cause :** un container nommé `n8n` existe déjà (même arrêté).
**Solution :**

```bash
docker rm -f n8n
```

puis relancez votre commande `docker run`. *(Vos données sont préservées grâce au volume.)*

---

### ❌ J'ai perdu tous mes workflows après avoir recréé le container

**Cause probable :** le container a été lancé **sans** `-v n8n_data:/home/node/.n8n`, ou avec un **nom de volume différent**.
**À vérifier :** `docker volume ls` pour voir les volumes existants.

---

### ❌ (Windows) Docker Desktop affiche « WSL 2 installation is incomplete » ou « Docker Desktop stopped »

**Solutions :**

1. Ouvrez **PowerShell en administrateur** et lancez :
   ```powershell
   wsl --update
   ```
2. Puis :
   ```powershell
   wsl --shutdown
   ```
3. **Relancez Docker Desktop**
4. Si le problème persiste, **redémarrez l'ordinateur**

---

### ❌ (Windows) Virtualisation désactivée

Si le Gestionnaire des tâches indique **Virtualisation : Désactivé** :

1. **Redémarrez** le PC et entrez dans le **BIOS / UEFI** (touche `F2`, `F10`, `Suppr` ou `Échap` au démarrage, selon la marque)
2. Cherchez une option nommée **« Intel Virtualization Technology »**, **« Intel VT-x »**, **« SVM Mode »** ou **« AMD-V »**
3. **Activez-la** (Enabled), enregistrez et redémarrez

> ⚠️ Les menus varient selon la marque. En cas de doute, cherchez « activer la virtualisation BIOS » + le modèle de votre PC.

---

### ❌ (Mac) Docker Desktop ne démarre pas ou reste bloqué sur « Starting… »

1. Quittez Docker Desktop complètement (clic droit sur la baleine → **Quit Docker Desktop**)
2. Relancez-le
3. Vérifiez que vous avez téléchargé **la bonne version** (Apple Silicon vs Intel)
4. Vérifiez que macOS est à jour et que vous avez de la place sur le disque

---

### ❌ L'ordinateur devient lent

Docker Desktop consomme de la RAM. Vous pouvez limiter ses ressources :
**Docker Desktop → ⚙️ Settings → Resources**, puis diminuez la mémoire allouée (2 à 4 Go suffisent pour n8n seul).

---

## 13. 📋 Aide-mémoire (cheat sheet)

### Installation initiale (à faire une seule fois)

```bash
docker volume create n8n_data

docker run -d --name n8n --restart unless-stopped -p 5678:5678 -e GENERIC_TIMEZONE="Europe/Paris" -e TZ="Europe/Paris" -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

### Ouvrir n8n

```
http://localhost:5678
```

### Commandes du quotidien

```bash
docker ps               # voir ce qui tourne
docker stop n8n         # arrêter n8n
docker start n8n        # démarrer n8n
docker restart n8n      # redémarrer n8n
docker logs n8n         # voir les journaux
```

### Mise à jour

```bash
docker stop n8n
docker rm n8n
docker pull docker.n8n.io/n8nio/n8n
docker run -d --name n8n --restart unless-stopped -p 5678:5678 -e GENERIC_TIMEZONE="Europe/Paris" -e TZ="Europe/Paris" -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
```

### Tout effacer (⚠️ irréversible)

```bash
docker rm -f n8n
docker volume rm n8n_data
```

---

## ✅ Checklist de fin de session

Cochez chaque point pour valider que tout est en place :

- [ ] Docker Desktop est installé et affiche **« Engine running »**
- [ ] `docker --version` affiche une version
- [ ] `docker run hello-world` fonctionne
- [ ] Le volume `n8n_data` est créé
- [ ] `docker ps` montre le container **n8n** en statut **Up**
- [ ] **http://localhost:5678** s'ouvre dans le navigateur
- [ ] Le compte propriétaire n8n est créé et je connais mon mot de passe

---

## 🎓 Pour aller plus loin

- Documentation officielle n8n : https://docs.n8n.io
- Documentation officielle Docker : https://docs.docker.com
- Communauté n8n (forum) : https://community.n8n.io

> 💡 **Astuce formateur :** demandez aux participants de lancer `docker ps` et de vous montrer l'écran **avant** de commencer la partie n8n. Cela évite de perdre du temps sur un Docker mal installé.

**Bonne formation, et bienvenue dans l'automatisation avec n8n ! 🤖⚡**
