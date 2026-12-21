# Moko TV : installation

Moko TV est un lecteur IPTV (abonnement « Xtream ») pour **Fire TV** et **Windows** : films, séries et chaînes en direct, avec reprise de lecture, « Ma liste » et notes.

**Page de téléchargement : https://lululebgdlanight.github.io/moko-tv-releases/**

- [Fire TV](#1-autoriser-linstallation-une-seule-fois) : étapes 1 à 4 ci-dessous.
- [Windows](#windows) : en bas de cette page.

**Ce qu'il te faut :**
- une Fire TV (Stick, Stick 4K, Cube…) ou un PC Windows 10 / 11 ;
- tes identifiants IPTV, donnés par ton fournisseur : **adresse du serveur** (exemple : `http://exemple.com:8080`), **nom d'utilisateur** et **mot de passe**.

L'appli ne contient aucun compte : chacun met le sien.

---

## 1. Autoriser l'installation (une seule fois)

1. Sur la Fire TV : **Paramètres ▸ Ma Fire TV**.
2. Si tu ne vois pas **Options pour les développeurs** : va dans **À propos**, puis appuie **7 fois** sur le nom de ta Fire TV (le 1er élément) jusqu'au message « Vous êtes maintenant développeur ». Reviens en arrière.

## 2. Installer « Downloader »

Sur l'accueil de la Fire TV : **Rechercher**, tape **Downloader**, puis installe l'appli (icône orange).

Retourne dans **Paramètres ▸ Ma Fire TV ▸ Options pour les développeurs** :
- Fire TV récente : **Installer des applis inconnues ▸ Downloader ▸ Activé** ;
- Fire TV plus ancienne : **Applis de sources inconnues ▸ Activé**.

## 3. Installer Moko TV

1. Ouvre **Downloader**, clique dans le champ en haut et tape le code :

   ## 1619458

2. **Go** : le téléchargement démarre tout seul, puis **Installer**.
3. À la fin, Downloader propose de supprimer le fichier : choisis **Supprimer** pour libérer de la place.

<sub>Si le code ne marche pas, tape l'adresse complète à la place : `https://github.com/Lululebgdlanight/moko-tv-releases/releases/latest/download/moko-tv.apk`</sub>

## 4. Première ouverture

1. Ouvre **Moko TV**, depuis « Vos applis » (tu peux la déplacer sur l'accueil).
2. Écran de connexion : entre ton serveur, ton nom d'utilisateur et ton mot de passe, puis valide.
3. Le catalogue se charge **en arrière-plan** (quelques minutes la première fois, voir le bandeau en bas à droite). Tu peux déjà naviguer pendant ce temps.

---

## Mises à jour

Elles sont **automatiques** : quand une nouvelle version sort, Moko TV la télécharge discrètement, puis l'accueil affiche **« Mise à jour disponible »**.
- **Installer** : la mise à jour s'installe en quelques secondes. Ta liste, tes favoris, tes reprises et ta connexion sont conservés.
- **Plus tard** : elle te sera reproposée le lendemain.

**La toute première fois** (sur les Fire TV récentes), l'appli ouvre un écran d'autorisation : active **Moko TV**, reviens en arrière, puis choisis à nouveau **Installer**.

Tu n'as jamais besoin de réinstaller depuis Downloader.

---

## Windows

1. Sur la [page de téléchargement](https://lululebgdlanight.github.io/moko-tv-releases/), clique sur **Télécharger pour Windows** (environ 130 Mo).
2. Ouvre le fichier téléchargé. Si Windows affiche **« Windows a protégé votre ordinateur »** : clique sur **Informations complémentaires**, puis **Exécuter quand même** (l'appli n'est pas vendue en magasin, Windows ne la connaît pas).
3. L'installation se fait toute seule, sans droits administrateur. À la fin, Moko TV s'ouvre et affiche **« Moko TV est bien installé »**. Il est ensuite sur le Bureau (**MokoTV**) et dans le menu Démarrer.
4. Entre ton serveur, ton nom d'utilisateur et ton mot de passe.

**Utilisation :** souris, ou flèches + Entrée. Le bouton **← Retour** en haut à gauche (ou **Échap**) revient en arrière. Pendant un film, une série ou un match, l'image passe en plein écran : **Échap** pour revenir en fenêtre (un 2e Échap quitte le lecteur), **Espace** pour la pause, **← →** pour reculer ou avancer, **↑ ↓** pour le volume, **F** ou double-clic pour le plein écran.

**Mises à jour :** automatiques, comme sur la Fire TV. Quand une nouvelle version est prête, l'accueil propose **Installer** : Moko TV se ferme, s'installe et se rouvre.

---

## En cas de souci

| Problème | Solution |
|---|---|
| « Identifiants refusés » | Vérifie le serveur (avec `http://` et le port), l'utilisateur et le mot de passe. Ce sont ceux de ton fournisseur IPTV. |
| Catalogue vide | Attends la fin du chargement (bandeau en bas à droite), ou appuie sur **↻** en haut à droite. |
| Downloader refuse d'installer | Refais l'étape 2 (autorisation de Downloader). |
| « Application non installée » lors d'une mise à jour | Préviens-moi : ne désinstalle pas l'appli, sinon ta liste est perdue. |
| Windows : « Moteur vidéo introuvable » | Réinstalle Moko TV depuis la page de téléchargement. |
| Une vidéo ne se lance pas | Essaie une autre version (qualité) sur la fiche : certaines sources du fournisseur sont parfois hors service. |
