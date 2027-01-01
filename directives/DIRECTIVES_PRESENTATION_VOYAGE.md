# Cahier des Charges — Présentation Animée & Narrée de Road Trip (Réutilisable)

Ce document est la référence obligatoire à fournir à l'IA lors de la création de tout nouveau carnet de voyage interactif (ex. Bretagne, Péloponnèse, Autriche, Italie, Espagne…).

---

## 1. Synchronisation stricte & priorité absolue au texte (règle d'or)
- **Le texte narré est toujours prioritaire** : chaque étape du trajet, chaque photo et chaque marqueur sont associés d'abord au lieu prononcé dans la phrase.
- **Concordance exacte action ↔ verbe du récit** : le mode de transport et le déplacement commencent **au moment précis où le texte l'annonce**.
  - *Ex. « …nous rejoignons l'embarcadère en voiture »* → trajet `🚗` jusqu'à l'embarcadère.
  - *Ex. « La navette maritime nous dépose à… »* → **c'est là que démarre `⛵`**.
  - *Ex. « Après le déjeuner, traversée retour… »* → **c'est là que `⛵` revient**.
- **Barrière de complétion double (`speechDone && animDone`)** :
  - Le texte doit attendre la fin de l'animation ET l'animation doit attendre la fin du texte.
  - **Aucune phrase ni aucun déplacement ne doit être écourté.**
- **Aucune étape ne doit être zappée ni accélérée** :
  - Sur la dernière étape d'une journée en boucle, le véhicule arrive d'abord sur le lieu (`0 → 58 %`), marque une courte pause de mise en évidence (`58 → 72 %`), puis rentre de façon fluide vers l'hôtel/camping (`72 → 100 %`).
  - Sur un retour combiné (ex. bateau + voiture) ou un long retour (> 12 km), imposer une **durée minimale confortable** (ex. `8,2 s` pour un retour bateau + voiture, `6,2 s` pour un long retour routier) pour conserver une allure régulière identique à l'aller.
  - Si le texte de retour est trop court pour rester fluide, **ajouter explicitement *« puis retour à l'hôtel / au camping »*** et régénérer l'audio correspondant.
- **Pauses naturelles après chaque segment (`speechDone && animDone`)** :
  - **`1 120 ms` (~1,1 s)** entre deux lieux / photos d'une même journée.
  - **`0 ms` (aucun temps mort)** entre les 3 phrases / photos d'un même hébergement : dès qu'une phrase se termine, la suivante et sa photo s'enchaînent immédiatement.
  - **`1 540 ms` (~1,5 s)** entre deux journées ou entre une journée et un hébergement.

## 2. Narration, voix & prononciation
- **Récit fluide** : ouvrir chaque journée par une transition naturelle (*« En ce premier jour… »*, *« Le lendemain matin, cap sur… »*, *« Ce mardi matin… »*, *« En ce vendredi… »*, etc.).
- **Longues étapes de transit** : indiquer la durée approximative de route (*« Après environ deux heures trente de route… »*).
- **Origine** : ne pas nommer la commune exacte du domicile ; dire simplement *« depuis la Belgique »* / *« en Belgique »* (ou le pays / la région souhaitée).
- **Prononciation audio vs orthographe** : les sous-titres gardent toujours l'orthographe officielle, tandis que le script audio applique un dictionnaire phonétique (ex. `Ploumanac'h` → `Ploumanac`).
- **Voix neuronale pré-générée (`edge-tts`)** :
  - Voix masculine française **`fr-FR-HenriNeural`**, débit posé **`-10 %`**.
  - Tous les segments exportés en `.mp3` dans `audio/narration/` et lus par `<audio>` HTML5 (même voix dès le 1er mot sur tous les navigateurs).
  - La durée réelle du `.mp3` (`loadedmetadata`) pilote la durée de l'animation.
  - Garder `speechSynthesis` (voix masculine préchargée via `voiceschanged`) uniquement en secours automatique.

## 3. Carte, tracés réels, icônes terre/mer & zoom
- **Tracés réels obligatoires** :
  - Routes terrestres : géométrie réelle **OSRM** (jamais en ligne droite).
  - Rivières / fleuves remontés en bateau (ex. Odet → Quimper) : géométrie réelle du cours d'eau via **OpenStreetMap (Overpass)** — **le bateau ne doit jamais couper à travers les terres**.
  - Retour terrestre (bus/voiture) : suit la **route réelle OSRM**.
- **Bascule automatique voiture `🚗` ↔ bateau `⛵`** :
  - Terre → `🚗` • Mer / rivière → `⛵` (aller **et** retour).
  - Gérer les excursions mixtes terre → mer → terre (`roadCoords` + `boatCoords`) ET les allers simples fluviaux/maritimes (`boatFirst: true`).
- **Marqueurs filtrés et numérotés par journée** :
  - Sur chaque journée : **masquer les ronds des autres jours** (`opacity: 0`), afficher uniquement ceux de la journée en cours numérotés dans l'ordre du récit (`1`, `2`, `3`…).
  - **Tout lieu mentionné dans le texte doit être visible sur la carte** : rond numéroté pour les étapes principales, étoile **`★`** pour les lieux bonus / optionnels (ex. phare d'Eckmühl).
  - Sur un hébergement : afficher uniquement le repère lit de cet hébergement.
  - Intro & conclusion : vue d'ensemble de la boucle avec tous les repères (numéro du jour).
- **Suivi caméra & zoom adaptatif** :
  - Suivi continu centré sur le véhicule dans la partie droite visible de l'écran (à côté de la fiche photo).
  - Accélération / décélération douce (`easeInOutSmooth`) entre chaque arrêt.
  - **Aucun surlignage épais du tracé** pendant les déplacements (évite les bouts de ligne parasites sur les bords).
  - **Zoom calculé sur l'emprise réelle du trajet** (`getBoundsZoom(bounds.pad(0.22))`, borné entre **`6.5` et `13.0`**) : le trajet du jour doit toujours occuper une bonne partie de l'écran (~60–70 % de la zone carte visible), y compris pour une boucle locale compacte (ex. Bréhat, Pylos → Pylos).
  - Hébergements : **zoom 10** centré avec transition douce (`flyTo`).

## 4. Photos, fiche magazine & contrôles
- **Étapes (jours)** : 3 photos par journée dans **l'ordre exact du récit** ; le titre principal, la note descriptive et le badge d'étape mis en avant se mettent à jour dynamiquement à chaque photo.
- **Hébergements** : **3 photos officielles** (ambiance, espaces communs, chambre/cottage) avec **3 courtes phrases narrées** sans temps mort.
- **Intro & conclusion** : vue globale de la boucle complète et dates du voyage.
- **Contrôles obligatoires** : `⏮ Précédent`, `⏸/▶ Pause-Lecture`, `⏭ Suivant`, barre de progression cliquable, `🔊/🔇 Voix`, vitesse (`0.75×` / `1×` / `1.5×`), `× Quitter` + raccourcis clavier (`Espace`, `←`, `→`, `Échap`).

## 5. Checklist de vérification avant livraison
1. Syntaxe JS vérifiée (`node --check` → `RC: 0`) et absence d'erreur bloquante au démarrage (les 15 étapes, hôtels et icônes s'affichent).
2. Aucune étape mixte terre/mer ne garde l'icône `⛵` sur la route ou `🚗` sur l'eau.
3. Vérification manuelle de la concordance texte ↔ photo ↔ position pour **chaque** journée mixte (notamment les allers simples bateau/bus et les boucles embarcadère → île/port → retour).
4. Aucune traversée fluviale/maritime ne coupe à travers les terres.
5. Tous les lieux cités dans le texte ont un marqueur (`1, 2, 3…` ou `★`).
6. Les retours en fin de journée ne donnent pas d'effet d'accélération brusque.
7. Tous les `.mp3` sont régénérés à chaque modification du script de narration (avec application du dictionnaire de prononciation).
