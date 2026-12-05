# Site statique hors-ligne — Paysages A · B · C + Musique

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 1240_Paysages_A_B_C »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/1240_Paysages_A_B_C/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 1 · sous-dossiers (non versionnés) : 3 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Site purement HTML / CSS / JavaScript, sans framework, navigable depuis le système de fichiers local (`file://`). Conçu par Pascal Delfosse.

## Ouverture

Double-cliquer sur `index.html` à la racine. Aucun serveur, aucune installation requise.

Toutes les pages fonctionnent intégralement hors-ligne : le CSS et le JavaScript sont **inlinés dans chaque page**. Les ressources distantes (`filedn.eu`) sont des enrichissements (icônes sociales SVG, polices, etc.) — leur indisponibilité ne casse rien.

## Arborescence

```
.
├── index.html                              ← page d'accueil
├── README.md
├── image/
│   ├── index.html                          ← hub des trois séries
│   ├── 440_Paysages_A/
│   │   ├── index.html                      ← page 1 (50 médias)
│   │   ├── page-2.html ... page-9.html     ← pagination, 50 médias / page (40 sur la dernière)
│   │   └── *.jpg                           ← 440 images
│   ├── 440_Paysages_B/
│   │   ├── index.html ... page-9.html
│   │   └── *.jpg                           ← 440 images
│   └── 440_Paysages_C/
│       ├── index.html ... page-10.html
│       └── *.jpg                           ← 454 images
└── musique/
    ├── index.html                          ← lecteur audio
    └── *.mp3                               ← 7 pistes
```

## Fonctionnalités

### Trois menus, présents sur chaque page (centrés)

1. **Menu principal** (`nav.main-menu`) — 11 entrées vers le site Pascal Delfosse (ouverture dans un nouvel onglet).
2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (`header.toolbar`) — 4 boutons :
   - **Musique** : rectangle multicolore animé. Ouvre `/musique/index.html` dans une fenêtre flottante (480×380 px, persistante entre navigations grâce au nom de fenêtre `lecteurMusique`).
   - **Police** : cycle 5 polices (Calligraphique → Courier → Georgia → Trebuchet → Verdana). Persistance via `localStorage['font-idx']`.
   - **Accueil** : lien relatif vers la racine.
   - **Mode clair / sombre** : bascule l'attribut `data-theme` sur `<html>`. Persistance via `localStorage['theme']`.

Le centrage horizontal est garanti par un **triple verrouillage** : règles CSS `!important`, attribut HTML `style=""` sur chaque élément, et application JavaScript one-shot via `setProperty(..., 'important')` au `DOMContentLoaded`.

### Galeries images

- Grille adaptative (`grid-template-columns: repeat(auto-fill, minmax(180px, 1fr))`).
- **Formes de tuiles variées** par page : rectangle, rond, hexagone, losange, trapèze (variation déterministe par hash de l'identifiant de page).
- **Motifs de fond variés** : vagues japonaises, riz, poissons, sceaux rouges, baguettes (idem).
- **Lightbox plein écran** : clic sur image → ouverture ; flèches gauche/droite → navigation ; `Échap` → fermeture.
- Sous chaque média : nom du fichier (`word-break: break-all`) et taille en Ko/Mo.

### Pagination

50 médias maximum par page. Navigation avec « ‹ Précédent », numéros 1 · 2 · 3 …, « Suivant › ». La page courante est un `<span>` non cliquable distinct.

### Musique

Lecteurs HTML5 natifs (`<audio controls preload="none">`) — la bande passante n'est consommée qu'à la lecture. Le bouton **Musique** de la barre d'outils ouvre la page musique dans une fenêtre séparée nommée `lecteurMusique`, permettant la persistance audio entre les navigations dans la fenêtre principale.

### Charte visuelle

Couleurs : noir, rouge (#c62828), blanc, vert wasabi (#6B8E23). Motifs : poissons, baguettes, vagues japonaises, riz, sceaux rouges. Animations limitées à des transitions ≤ 300 ms (fade-in des tuiles, hover des liens) ; seule l'animation de gradient du bouton Musique est infinie (accent décoratif unique).

## Ressources externes

Toutes les balises `<link>` / `<script>` distantes portent `onerror="this.remove()"` et échouent silencieusement.

- `filedn.eu/.../Site_Web/style.css` — feuille de style générale (enrichissement).
- `filedn.eu/.../Site_Web/basedusite.css` — feuille de style additionnelle.
- `filedn.eu/.../Site_Web/script.js` — enrichit le menu social avec icônes SVG + effet ripple, met à jour `document.title`. **Audité** : compatible avec notre code (délégation d'événements sur `document`).
- `filedn.eu/.../Site_Web/menu.js` — **exclu** : ce script réécrit `header.innerHTML` et détruit les boutons de la barre d'outils. Le menu principal est inliné en HTML à la place.
- `filedn.eu/.../Site_Web/favicondepascal.png` / `.ico` — favicons.

## Compatibilité

Chrome, Firefox, Edge récents (≥ 2 ans). Encodage UTF-8 sans BOM. Langue `fr`.

## Récapitulatif chiffré

- **31 pages HTML** générées
- **1 334 images** indexées (440 + 440 + 454)
- **7 pistes audio**
- **4 collections** + 1 hub
- **Idempotence** : régénération produit un résultat strictement identique (vérifié par comparaison MD5 sur les 31 fichiers).

## Détails techniques internes

- Aucun framework. Aucun build pipeline.
- JS basé sur **un seul `addEventListener('click', …)` au niveau `document`** (délégation d'événements) — survit à toute mutation DOM externe.
- Aucun `MutationObserver` interne, aucun `setInterval`, aucun `element.style.cssText +=`. Application de style via `setProperty(name, value, 'important')` exclusivement.
- Chemins internes relatifs uniquement, espaces encodés via `urllib.parse.quote`.

— Site statique hors-ligne © Pascal Delfosse.
