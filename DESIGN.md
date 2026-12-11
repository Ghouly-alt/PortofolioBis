# DESIGN.md — Portfolio Claude Bis

Direction : **papier et encre**. Fond papier chaud, encre presque noire, une seule couleur d'accent utilisée comme ponctuation (le point final des titres), jamais pour porter une information. Inspirée de l'étude de 21 portfolios Awwwards (`reference/etude-awwwards.md`).

## Couleurs (tokens dans `:root`)

| Token | Clair | Sombre | Rôle |
|---|---|---|---|
| `--paper` | `#ECEAE4` | `#0F0F0E` | Fond |
| `--paper-2` | `#E2DFD8` | `#181817` | Surfaces (cartes, préchargement) |
| `--ink` | `#121211` | `#ECEAE4` | Texte, traits forts |
| `--mute` | `#6B6963` | `#8E8B84` | Texte secondaire, métadonnées |
| `--line` | encre à 14 % | papier à 14 % | Filets, bordures |
| `--accent` | `#FF4F1F` | `#FF6A3D` | Point final des titres, curseur de progression. Décoratif uniquement. |

Loïc est daltonien : chaque état a un texte et un symbole (✔ terminé, ● en cours, ○ à venir, ★ nouveau). Un filtre actif est inversé (fond encre), pas seulement coloré.

## Typographie

- **Inter Tight** (variable 300–800) : titres et texte. Titres en 500, interlettrage serré (−0,045 em).
- **Instrument Serif italique** : un ou deux mots par titre, pour le contraste.
- **JetBrains Mono** : métadonnées (numéros de section, dates, étiquettes), en capitales, 12–12,5 px.
- Texte courant : 17 px, interligne 1,6. Texte secondaire en `--mute` (`#55534D` clair, `#A29F97` sombre), contraste d'environ 7:1.
- Chaque section ouvre sur une phrase d'explication (`.intro`) en langage simple.

## Mouvement

- Courbes : `--ease: cubic-bezier(.76,0,.24,1)` (rideaux), `--out: cubic-bezier(.16,1,.3,1)` (apparitions).
- Défilement amorti avec Lenis (repli sur le défilement natif si la librairie ne charge pas).
- Préchargement « connexion SSH » de 1,5 s, une fois par session.
- Titres qui montent ligne par ligne à travers un masque ; texte de présentation qui s'allume mot par mot au défilement.
- Projets : liste éditoriale avec la phrase de résumé de chaque projet, fiche plein écran ouverte en rideau. Dans les fiches, les schémas se construisent pièce par pièce, un point parcourt le schéma AGDLP et une jauge se remplit pour le volume du NAS.
- Kit motion (`[data-mo]`, déclenché à l'entrée dans l'écran) :
  - « Mon rôle, en un schéma » : 160 collaborateurs → moi → parc matériel, Active Directory, NAS, SharePoint, avec des points qui circulent sur les liaisons.
  - « Comment tout a commencé » (Parcours, avant « Mon trajet ») : trois cartes numérotées 01 → 03, jeux vidéo → sciences du numérique en 1ère (pas NSI : bac S 2020, ancien système) → premier PC monté soi-même, avec pictogrammes animés (manette, terminal, tour de PC au ventilateur qui tourne). Texte donné par Loïc le 10/12/2026.
  - « Mon trajet » : Troyes → Reims → Villeurbanne → objectif Allemagne · Suisse, ligne qui se trace et étapes qui apparaissent une à une (✔ fait, ● en cours, ○ objectif).
  - « Côté perso » : qualités et langues en pastilles qui rebondissent, centres d'intérêt avec pictogrammes animés (haltère, terminal, manette, égaliseur).
- Les contenus du kit viennent du CV de Loïc : ne rien y ajouter qu'il n'ait pas confirmé.
- Feuille de route : défilement horizontal épinglé (vertical sur mobile).
- Contact : pied de page qui se dévoile sous le contenu.
- Thème clair / sombre : révélation circulaire depuis le bouton (View Transitions API).
- `prefers-reduced-motion` : tout est affiché directement, sans préchargement ni défilement amorti.

## Fond et grille

- **Fond ASCII « topographie »** (choisi par Loïc le 11/12/2026, remplace les filets de colonnes, puis un premier champ de densité jugé pas beau) : `<canvas class="ascii-bg">` fixe derrière le contenu. Courbes de niveau d'un relief imaginaire (somme de trois ondes sinus), tracées en JetBrains Mono 14 px, interligne 18 px. Chaque courbe fait une case d'épaisseur et son caractère suit sa direction (`- \ | /`). Encre `--ink`, opacité `--ascii` (.11 en clair, .08 en sombre). Le relief dérive lentement (12 images/s, en pause quand l'onglet est caché) et se soulève autour du curseur sur souris ; image fixe si `prefers-reduced-motion`. Décoratif uniquement (`aria-hidden`).
- **Cases pleines** : tout élément encadré a un fond opaque, pour que l'ASCII ne passe pas au travers. Cartes (`.hob`, `.gauge`, `.rcard`, nœuds du schéma « Mon rôle ») en `--paper-2` ; pastilles, filtres et bouton secondaire en `--paper`.
- Mise en page : marge latérale 16 px sur mobile, 32 px au-delà de 900 px.

## Contenus

- **CV** : `cv.html` reprend l'artefact « CV Loïc Bodet » (A4, 794 × 1123 px). `CV Bodet Loic.pdf` est imprimé depuis cette page avec Chrome sans en-tête ni pied de page. Le surlignage jaune est un aplat (`box-shadow` inset) : un dégradé s'affiche en rose dans l'aperçu pdf.js.
- **Veille** : uniquement les 5 dernières actualités, chacune avec un résumé, « Ce que j'en retiens » et le lien vers la source.
