# Bricoles numériques

Petites pages web faites maison : un poste de radio, quelques jeux et une horloge astronomique.
Chaque page est un **fichier HTML unique**, sans installation ni bibliothèque extérieure.

**Site en ligne : https://netbaren.github.io/DIY-digital/**

## Les pages

| Page | Lien direct | Réseau nécessaire |
|---|---|---|
| Accueil | [DIY-digital/](https://netbaren.github.io/DIY-digital/) | — |
| Web Radio | [radio/](https://netbaren.github.io/DIY-digital/radio/) | **oui** (flux radio, annuaire) |
| Marienbad | [jeux/marienbad/](https://netbaren.github.io/DIY-digital/jeux/marienbad/) | non |
| 2048 | [jeux/2048/](https://netbaren.github.io/DIY-digital/jeux/2048/) | non |
| Jeu de la vie | [jeux/vie/](https://netbaren.github.io/DIY-digital/jeux/vie/) | non |
| Tables modulo | [jeux/tables/](https://netbaren.github.io/DIY-digital/jeux/tables/) | non |
| Avec le temps | [temps/](https://netbaren.github.io/DIY-digital/temps/) | non |

- **Web Radio** : poste façon Winamp, stations françaises et suisses, recherche dans l'annuaire
  libre [Radio Browser](https://www.radio-browser.info/) par pays et par genre, lecture de vos
  fichiers audio, spectre animé.
- **Marienbad** : le jeu de Nim contre l'ordinateur (trois niveaux), avec des allumettes.
- **2048** : glisser le doigt ou utiliser les flèches ; pilote automatique (touche A).
- **Jeu de la vie** : automate cellulaire (règles HighLife ou Conway), détection des boucles ;
  on peut dessiner des cellules.
- **Tables modulo** : les tables de multiplication tracées sur un cercle.
- **Avec le temps** : horloge crépusculaire (d'après la TwilightClock de J. Giesen), heure
  sidérale, jour julien, heure solaire, équation du temps, lever et coucher du Soleil, date de
  Pâques. Calculs d'après les formules de Jean Meeus, pour une centaine de villes ou la position
  de l'appareil.

## Structure du dépôt

```
index.html                page d'accueil (cartes vers les autres pages)
radio/index.html          Web Radio
jeux/marienbad/index.html Marienbad
jeux/2048/index.html      2048
jeux/vie/index.html       Jeu de la vie
jeux/tables/index.html    Tables modulo
temps/index.html          Avec le temps
```

Le site est publié par **GitHub Pages** (Settings → Pages → *Deploy from a branch*, `main`, `/ (root)`).
Toute modification déposée sur `main` est en ligne au bout d'une minute environ.

## Conditions de bon fonctionnement

### Navigateurs

| Navigateur | Jeux, Avec le temps | Web Radio |
|---|---|---|
| **Chrome** (ordinateur, Android) | oui | **oui — recommandé** |
| Firefox | oui | oui |
| Safari (iPhone, Mac) | oui | oui en principe (non testé) |
| **Microsoft Edge** | oui | oui, avec une particularité (voir ci-dessous) |

> **Edge et la radio** : Edge (version 159 testée, sous Windows) met **30 à 60 secondes** à démarrer
> un flux radio **MP3** en direct, alors qu'il lit immédiatement les flux **AAC** (et que Chrome lit
> les deux tout de suite). Ni le réseau ni les stations ne sont en cause : le son arrive, mais Edge
> tarde à le lire.
> La radio en tient compte : dans Edge, elle prend automatiquement la **version AAC** des stations
> qui en ont une (13 des 15 stations d'origine ; l'afficheur indique « AAC ») et patiente jusqu'à
> **90 secondes** pour les autres (BFM Radio, TSF Jazz), en affichant « EDGE : MP3 LENT ».
> Les stations ajoutées depuis l'annuaire en MP3 démarrent donc lentement dans Edge ; dans Chrome,
> tout démarre en une seconde, avec le vrai spectre.

### Sur téléphone

- Ouvrir le site **dans le navigateur** (Chrome sur Android) en tapant l'adresse,
  **pas** en touchant un fichier `.html` reçu par WhatsApp ou par mail : ouvert ainsi, le fichier
  n'a pas accès au réseau et la radio affiche « ERREUR : FORMAT OU ADRESSE REFUSÉS »
  (les jeux, eux, fonctionnent).
- Pour une icône sur l'écran d'accueil : menu **⋮ → Ajouter à l'écran d'accueil**.
- La page *Avec le temps* n'affiche qu'une horloge sur les écrans étroits.

### En local (fichiers copiés sur l'ordinateur)

- Double-cliquer sur `index.html` ouvre l'accueil. Les liens des cartes mènent à un **dossier** :
  sans serveur web, le navigateur affiche la liste du dossier (« Index of… ») et il faut cliquer
  encore sur `index.html`. Sur le site en ligne, ce détour n'existe pas.
- La radio fonctionne aussi en local dans Chrome (connexion Internet nécessaire).
- Le bouton « 📍 Ma position » d'*Avec le temps* peut être refusé en local : préférer le site en ligne.

### Mises à jour qui n'apparaissent pas

Le navigateur garde une copie des pages quelques minutes. Si une modification n'apparaît pas :
actualiser la page, ou ajouter `?v=2` (puis `?v=3`…) à la fin de l'adresse.
En dernier recours : icône à gauche de l'adresse → *Paramètres du site* → *Effacer les données*.

## Données gardées dans le navigateur

Rien n'est envoyé à un serveur. Chaque navigateur garde pour lui seul (stockage local) :
les stations ajoutées dans la radio, les records de 2048, le dernier lieu choisi dans
*Avec le temps*. Effacer les données du site les remet à zéro.
