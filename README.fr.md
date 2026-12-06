---
name: senangwebs
description: Entry-point skill for the SenangWebs family of 26 vanilla JavaScript UI libraries (senangwebs-animations through senangwebs-zero, globals SWA–SWZ, data-swa-* through data-swz-* attributes). Use it whenever you build with, debug, or change any senangwebs-* package. It tells you which library fits a task and links to that library's own SKILLS.md.
---

# SenangWebs Skills

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Cette traduction a été réalisée avec une assistance automatique. Le [README en anglais](README.md) fait référence. Les exemples de code et les identifiants de l’API sont conservés tels quels.

C'est la compétence principale pour toutes les bibliothèques SenangWebs. Il ne répète pas les détails de l'API. Il vous aide à choisir la bonne bibliothèque, puis vous envoie à la `SKILLS.md` de cette bibliothèques, qui est la référence autoritaire.

<a id="how-to-use-this-skill"></a>
## Comment utiliser cette compétence

1. **Trouvez la bibliothèque.** Utilisez le nom de l' emballage (`senangwebs-*`), le monde (`SWM`, `SWN`, ...), le préfixe d'attribut (`data-swm-*`), ou le préfixe CSS (`swm-`). Si vous commencez par une tâche, voir [Choisissez par tâche](#choose-by-task).
2. **Ouvrez son `SKILLS.md`** de la [le catalogue](#library-catalog). Chargez seulement les compétences dont vous avez besoin.
3. **Suivez cette compétence.** où il diffère de la [conventions partagées](#shared-conventions) Ci-dessous, la bibliothèque `SKILLS.md` Il gagne.

<a id="naming-scheme"></a>
## Système de dénomination

Il y a une bibliothèque pour chaque lettre de l'alphabet, et chaque préfixe est `sw` plus la première lettre du nom de la bibliothèques:

| Une pièce | Le modèle | Exemple (modèles) |
|---|---|---|
| Package / référencement | `senangwebs-<name>` | `senangwebs-modals` |
| Nom court / global | `SW` + première lettre | `SWM` |
| Attributs HTML | `data-sw<letter>-*` | `data-swm-btn` |
| Classes CSS | `sw<letter>-*` | `.swm-overlay` |
| Événements du DOM | `sw<letter>:<event>` | `swn:open`, `swe:tick`, `swf:change` |
| Fichiers dist | `dist/sw<letter>.js`, `.min.js`, `.css` | `dist/swm.js` |

Les exceptions sont énumérées sous [Connected quirks](#known-quirks).

<a id="library-catalog"></a>
## Catalogue de la bibliothèque

Chaque cellule **Skill** se connecte à la `SKILLS.md` de cette bibliothèque sur GitHub.

| La clé | Bibliothèque | Entrée / mondiale | Utilisez-le pour | Les compétences |
|---|---|---|---|---|
| A | Animations | `SWA.init()` | Animation d'éléments à mesure qu'ils se déroulent en vue, à l'aide des attributs de données | [Skilles.md](https://github.com/a-hakim/senangwebs-animations/blob/main/SKILLS.md) |
| B | Acheter | `SWB.refresh()` | Une boutique WhatsApp: catalogues de produits, chariots, filtrage, plusieurs magasins, paiement | [Skilles.md](https://github.com/a-hakim/senangwebs-buy/blob/main/SKILLS.md) |
| C | Chatbot | `new SWC.SenangWebsChatbot()` | Un chatbot de site Web qui répond par mot clé, via une IA compatible avec OpenRouter, ou les deux | [Skilles.md](https://github.com/a-hakim/senangwebs-chatbot/blob/main/SKILLS.md) |
| D | Deck | `new SWD()` | Des présentations de diapositives à partir de HTML, Markdown ou JSON, avec des thèmes, des transitions et des exportations | [Skilles.md](https://github.com/a-hakim/senangwebs-deck/blob/master/SKILLS.md) |
| E | Époque | `new SWE()` | Compte à rebours vers une date, des calendriers de durée et des horloges en direct | [Skilles.md](https://github.com/a-hakim/senangwebs-epoch/blob/main/SKILLS.md) |
| F | Cadre | `new SWF()` | Une personne facile à toucher carousel/slider avec le jeu automatique et les points de rupture | [Skilles.md](https://github.com/a-hakim/senangwebs-frame/blob/main/SKILLS.md) |
| G | Galerie | `new SWG()` | Une boîte à lumière d'image accessible avec des légendes et keyboard/swipe navigation | [Skilles.md](https://github.com/a-hakim/senangwebs-gallery/blob/main/SKILLS.md) |
| H | Troupeau | `new SWH()` | Un gestionnaire d' onglets qui charge les pages en iframes à la demande et se souvient des onglets ouverts | [Skilles.md](https://github.com/a-hakim/senangwebs-herd/blob/master/SKILLS.md) |
| I | Indice | `new SWI()` | Listes HTML recherchables et paginées construites à partir de JSON | [Skilles.md](https://github.com/a-hakim/senangwebs-index/blob/master/SKILLS.md) |
| J | Je ne sais pas. | `SWJ.init()` | Les boutons cliquer à copier avec copied/failed commentaires | [Skilles.md](https://github.com/a-hakim/senangwebs-jot/blob/main/SKILLS.md) |
| K | Le fourneau | `new SWK()` | Un éditeur de modélisation 3D construit sur Three.js (formes, transformations, exportation à GLTF/GLB/STL) | [Skilles.md](https://github.com/a-hakim/senangwebs-kiln/blob/master/SKILLS.md) |
| L | Chargement | uniquement à l'initiation automatique | Un écran de chargement complet (spinner, puls ou image) | [Skilles.md](https://github.com/a-hakim/senangwebs_loading/blob/main/SKILLS.md) |
| M | Models | `SWM.createModal()` | Les dialogues modaux avec votre propre contenu, définis en marquage ou JS | [Skilles.md](https://github.com/a-hakim/senangwebs-modals/blob/main/SKILLS.md) |
| N | Les avis | `new SWN()` | Alerte, confirmation et entretien de dialogue, toasts et files d'attente basées sur la promesse | [Skilles.md](https://github.com/a-hakim/senangwebs-notices/blob/main/SKILLS.md) |
| O | Une | `new SWO()` | Un live intégrable HTML/CSS/JS éditeur avec une vue d'avance en boîte à sable et une console | [Skilles.md](https://github.com/a-hakim/senangwebs-one/blob/master/SKILLS.md) |
| P | Boîte à photographies | `new SWP()` | Un éditeur d'image de navigateur avec des couches, des modes de mélange, des outils et des filtres | [Skilles.md](https://github.com/a-hakim/senangwebs-photobooth/blob/master/SKILLS.md) |
| Q | Quiz | `SWQ.init()` | Quiz avec 5 types de questions, 3 modes de rétroaction et temporisateurs | [Skilles.md](https://github.com/a-hakim/senangwebs-quiz/blob/main/SKILLS.md) |
| R | Rouleau | `new SWR()` | Une alimentation verticale et glissante de médias, au style de bobines ou de shorts | [Skilles.md](https://github.com/a-hakim/senangwebs-roll/blob/master/SKILLS.md) |
| S | Une histoire | `new SWS()` | Les romans visuels: scènes, personnages et dialogues de machine à écrire | [Skilles.md](https://github.com/a-hakim/senangwebs-story/blob/master/SKILLS.md) |
| T | Tournée | `new SWT.Tour()` | Des visites virtuelles à 360° (A-Frame), plus un éditeur visuel sans code | [Skilles.md](https://github.com/a-hakim/senangwebs-tour/blob/master/SKILLS.md) |
| U | Déployer | `new SWU()` | Un affichage et un éditeur de diagramme de flux JSON qui restent en synchronisation avec le texte brut | [Skilles.md](https://github.com/a-hakim/senangwebs-unfold/blob/master/SKILLS.md) |
| V | Verset | `data-swv-player` (composant A-Frame) | Contrôles de joueurs tiers dans A-Frame/WebXR scènes | [Skilles.md](https://github.com/a-hakim/senangwebs-verse/blob/main/SKILLS.md) |
| W | Plaque blanche | `SWW.init()` | Plaque blanche numérique pour le dessin vectoriel, avec couches et exportation | [Skilles.md](https://github.com/a-hakim/senangwebs-whiteboard/blob/master/SKILLS.md) |
| X | L'expérience | `new SWX()` | Jeux à grille, tutoriels et puzzles de style Sokoban | [Skilles.md](https://github.com/a-hakim/senangwebs-xperience/blob/master/SKILLS.md) |
| Y | Résultats | `SWY.initBarChart()` … | Tableaux de barres, de tartes et de lignes sans dépendances | [Skilles.md](https://github.com/a-hakim/senangwebs-yield/blob/main/SKILLS.md) |
| Z | Zéro | `new SWZ()` | Parcours d'intégration qui mettent en évidence des parties de la page étape par étape | [Skilles.md](https://github.com/a-hakim/senangwebs-zero/blob/master/SKILLS.md) |

<a id="extra-skill-files"></a>
### Dossiers de compétences supplémentaires

Le tour de Senangwebs a aussi des guides plus détaillés:

- [Architecture d'ensemble ](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/architecture.md): comment le spectateur (`SWT.Tour`) et l'éditeur s'intégrent
- [Création et configuration du tour](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/tour_creation.md): le format JSON pour les tours
- [ Développement de l'éditeur](https://github.com/a-hakim/senangwebs-tour/blob/master/.agent/skills/editor_development.md): comment modifier ou étendre l'éditor visuel

<a id="choose-by-task"></a>
## Choisissez par tâche

| Vous avez besoin... | Utilisation |
|---|---|
| Une boîte de dialogue qui affiche votre propre marquage ou contenu | **Models** (M) |
| `alert` / `confirm` / `prompt` remplacements, toasts ou résultats attendus | **Les avis** (N) |
| Un chargeur de page complète qui reste jusqu'à ce que la page soit chargée | **Chargement** (L) |
| Elements qui s' animent lorsque vous faites défiler | **Animations** (A) |
| Un bouton de copie à clipboard | **Je ne sais pas.** (J) |
| Un pas à pas de votre propre interface utilisateur | **Zéro** (Z). Ce n'est pas Tour. |
| Une visite panoramique à 360° d'un lieu | **Tournée** (T). Ce n'est pas Zéro. |
| Un carrosse horizontal de diapositives | **Cadre** (F) |
| Une boîte à lumière d'image en cliquant pour agrandir | **Galerie** (G) |
| Une alimentation verticale de balayage à écran complet | **Rouleau** (R) |
| Une présentation de diaporama | **Deck** (D) |
| Une histoire interactive avec un dialogue branché | **Une histoire** (S) |
| Une liste recherchable et paginée à partir de JSON | **Indice** (I) |
| Charts | **Résultats** (Y) |
| Une façon d'afficher ou de modifier une structure JSON en tant que graphique | **Déployer** (U) |
| Compte à rebours, temporisateurs ou horloges | **Époque** (E) |
| Une boutique qui vérifie sur WhatsApp | **Acheter** (B) |
| Un widget de chat, scripté ou soutenu par l'IA | **Chatbot** (C) |
| Un quiz ou une évaluation | **Quiz** (Q) |
| Plusieurs pages dans des onglets à l'intérieur d'une coquille | **Troupeau** (H) |
| Un terrain de jeux en direct | **Une** (O) |
| Modification d'image | **Boîte à photographies** (P) |
| Le dessin à main libre, la cartographie ou le tableau blanc | **Plaque blanche** (W) |
| Modélisation 3D | **Le fourneau** (K) |
| Une marcheuse 3D/WebXR avatar | **Verset** (V) |
| A 2D tile/grid jeu ou puzzle | **L'expérience** (X) |

<a id="shared-conventions"></a>
## Conventions partagées

Ces règles s'appliquent à toutes les bibliothèques, sauf si leur propre `SKILLS.md` déclare autrement.

<a id="workflow"></a>
### Flux de travail

- Chaque bibliothèque possède son propre référentiel Git (`github.com/a-hakim/senangwebs-<name>`). Travailler, exécuter des commandes et s'engager à l'intérieur de ce référentiel, un référential à la fois.
- Avant d'éditer, lisez `README.md`, `package.json` et les fichiers source que vous toucherez. Il correspond au style existant. Les bibliothèques n'utilisent aucun cadre. La plupart sont écrits en vanille JS; Zéro et Un sont écrits dans TypeScript.
- Les branches par défaut diffèrent: certains dépôts utilisent `main` et d'autres `master`. Le lien GitHub dans le point de catalogue à droite.

<a id="compatibility"></a>
### Compatibilité

- Gardez l'API documentée compatible vers l'arrière: attributs HTML, signatures de méthode, noms d'exportation, noms d"événements, classes CSS et noms de fichiers dist.
- Lorsque l'API ou le comportement public change, mettez à jour `README.md` et la `SKILLS.md` de cette bibliothèque aussi, et gardez les exemples copier-coller.

<a id="build-and-release"></a>
### Construire et libérer

- `dist/` est l'artefact publié. Exécutez `npm run build` après tout changement de source ou CSS.
- Certaines bibliothèques disposent également de contrôles de paquets tels que `check:package`, `verify:package`, `test:package` ou `npm pack --dry-run`. Exécutez-les lorsque vous touchez les points d'entrée ou `package.json`.
- Ne publiez jamais sur npm automatiquement.

<a id="testing"></a>
### Les essais

- **Demandez avant d' exécuter des tests unitaires** dans toute bibliothèque, à moins que l'utilisateur ne l'ait déjà autorisé pendant cette session. Cela inclut les scripts qui appellent les tests, tels que `prepublishOnly`, `check` ou `release`. Tout le monde `SKILLS.md` se termine par cette règle.
- Exécutez les commandes dans la section **Validation** de la bibliothèque `SKILLS.md`.
- Vérifiez les bibliothèques de rendu à l'œil dans un navigateur, car une construction passante ne prouve rien:
  - Le four (canvas WebGL)
  - Photobooth et tableau blanc (2D toile)
  - Tour et vers (scènes en A-frame)
  - Un (prévisualisation de l'iframe et console)
  - Roll (retour vidéo et touch)

<a id="security"></a>
### Sécurité

- Construisez une DOM dynamique avec `createElement` / `textContent`, et utilisez des auditeurs délégués plutôt que des manipulateurs en ligne.
- Options qui acceptent HTML (`html: true`, `data-swm-content-mode="html"`, `data-swz-tour`, attributs d'état Jot, etc.) ne prennent que le contenu de confiance. Le texte simple est la garantie par défaut.
- Deck et Chatbot désinfectent le HTML avec DOMPurify. Restez à votre place.
- Il ne sera autorisé que les URL `http`/`https` où les données des utilisateurs deviennent un lien (voir `isSafeUrl()` de Buy).
- Gardez des clés API réelles sur le serveur (Chatbot).

<a id="lifecycle"></a>
### Cycle de vie

- La plupart des bibliothèques s'initialisent automatiquement à partir de leur `data-sw*` Le conteneur sur DOM prêt. Pour le contenu ajouté ultérieurement, utiliser `refresh()` / `init()` / `autoInit()` pour faire une nouvelle analyse de la page.
- `destroy()` doit supprimer chaque écouteur, temporisateur, observateur, cadre d'animation et ressource WebGL de l'instance créée. Lorsque la bibliothèque le documente, `destroy()` est idempotent et l'élément peut être initialement réinitialisé par la suite.

<a id="shared-dependency"></a>
### Une dépendance partagée

- Les icônes viennent de `@bookklik/senangstart-icons`. Buy and Gallery copient les quelques icônes qu'ils utilisent dans leur propre source, et Kiln, One, Photobooth, Tour et Whiteboard dépendent de l'emballage ou le regroupent. Gardez l'attribution lorsque vous ajoutez des icônes.

<a id="known-quirks"></a>
## Des bizarreries connues

Ne les enlève pas. Ce sont des comportements documentés, et certains n'existent que si le code plus ancien continue de fonctionner.

- **L'expérience** lisent ses attributs de grille et de positionnement comme `data-swx-cols`, `data-swx-rows`, `data-swx-unit`, `data-swx-position` et `data-swx-size` à partir de 1.0.4. Les plus âgés `data-swc-*` Les orthographes (préfixe de Chatbot) sont toujours lus pour la compatibilité rétrospective. Écrivez `data-swx-*` dans un nouveau marquage, et lire le contexte avant d'assumer une ancienne `data-swc-*` L'attribut appartient à Chatbot.
- **Plaque blanche** commence par `SWW.init()`. La minuscule mondiale `sww` est un alias de `SWW` conservées pour des codes plus anciens.
- **Zéro** définit le global `SWZ` (le constructeur) à partir de 0,9.4, et les exportations `SWZ` comme alias de `SenangWebsZero`. L'ancien espace de noms global `swz` (`new swz.SenangWebsZero()`) fonctionne toujours. Son fichier final est `swz.umd.js`.
- **Acheter** crée une instance partagée automatiquement. À partir de 1.4.1, elle appelle ses méthodes par le biais des `SWB` à l'échelle mondiale (`SWB.refresh()`, `SWB.addToCart()`, ...), et obtenir l'instance elle-même avec `SWB.getInstance()`. Le cas est également exposé comme suit: `window.swb`, tellement plus vieux `window.swb.refresh()` Le code fonctionne toujours.
- **Verse** enregistre le composant A-Frame `data-swv-player`, que vous configurez avec la syntaxe de la propriété A-frame, et non des attributs de données distincts.
- **Tournée** et **Chatbot** utiliser des constructeurs à espace nommé: `SWT.Tour` et `SWC.SenangWebsChatbot`.

<a id="skillsmd-format"></a>
## Format SKILLS.md

Le `SKILLS.md` de chaque bibliothèque suit la même disposition, afin que les agents puissent trouver les mêmes informations au même endroit.

1. **Matériau de première main** avec exactement `name` (`senangwebs-<name>`), `description` (une phrase), `version` (devaient être égaux `package.json`) et `package`.
2. **Titre**: `# SenangWebs <Name> (SW<Letter>)`.
3. **`## Quick Reference`**: les balles `Purpose`, `Entry` (source → fichiers publiés), `Global`, `Types` (uniquement lorsque les déclarations sont expédiées), `Dependencies` (temps de fonctionnement) et `Scripts` (tous les scénarios dans `package.json`, dans l'ordre). Une option `Node.js (development)` La balle est la dernière.
4. **`## Workflow`**: commence par " Travailler à partir de la racine du référentiel. " Il nomme le préfixe CSS et, en gras, toute vérification visuelle dont la bibliothèque a besoin. Il ne contient jamais de pistes de fichiers locales.
5. **`## HTML Data Attributes`**: seulement lorsque la bibliothèque lit `data-sw<letter>-*` les attributs.
6. **`## JavaScript API`**, avec `###` sous-sections telles que les méthodes, événements, options ou cycle de vie.
7. Des sections spécifiques à la bibliothèque, telles que les contrôles ou un modèle de données, sont placées ici.
8. **`## Focus Areas`**, alors **`## Implementation Guidance`**.
9. **`## Validation`** dernier: a `bash` bloc de commandes, notes sur lesquelles les scripts exécutent les tests unitaires et cette ligne de clôture:
   > Demandez à l'utilisateur avant d'exécuter les tests unitaires, y compris les scripts qui les exécutent, sauf s'il a déjà autorisé cela dans cette session.

<a id="maintaining-this-index"></a>
## Maintenir cet indice

Lorsque vous ajoutez, renommez ou retirez une bibliothèque:

1. Ajouter ou mettre à jour sa ligne dans le [le catalogue](#library-catalog), avec la branche GitHub correcte, et dans [Choisissez par tâche](#choose-by-task).
2. Assurez-vous que la bibliothèque a un `SKILLS.md` à sa racine qui suit le format [SKILLS.md](#skillsmd-format).
3. Gardez les numéros de version dans le `SKILLS.md` de chaque bibliothèque, pas ici, pour que cet indice ne dérive pas.
