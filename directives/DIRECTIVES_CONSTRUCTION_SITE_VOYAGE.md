# Directives Générales — Construction d'un Site Carnet de Voyage (Réutilisable)

Ce document est le **guide maître** à fournir à l'IA **avec le fichier HTML de référence** (`road_trip_bretagne_14_jours.html`) pour créer un nouveau carnet de voyage interactif de qualité strictement équivalente (ex. Péloponnèse, Autriche, Italie, Espagne…).

> **Documents compagnons (à appliquer uniquement en Phase 2, quand le circuit est presque figé) :**
> - Animation & narration vocale : [`DIRECTIVES_PRESENTATION_VOYAGE.md`](./DIRECTIVES_PRESENTATION_VOYAGE.md)
> - Brochure imprimée A4 : [`DIRECTIVES_BROCHURE_IMPRIMEE.md`](./DIRECTIVES_BROCHURE_IMPRIMEE.md)

---

## 1. Principe de travail & gain de temps (en 2 phases)
**Ne jamais générer la narration audio (`.mp3`) ni fignoler la brochure PDF tant que le circuit bouge encore.**

### Phase 1 — Itinéraire, site interactif & médias (à faire d'abord)
1. Copier le fichier HTML de référence comme base (conserver intégralement l'interface, la carte Leaflet, le routage OSRM, les modes de la barre latérale, la lightbox, la galerie complète, la météo/marées et l'auto-reload).
2. Remplacer **uniquement les données du circuit** (`HOME`, `HUBS`, `HOTELS`, `HOTEL_STAY_INFO`, `HOTEL_AFTER_DAY`, `DAYS_DATA`, `EXTRA_PLACES`, `IDEA_LINKS`, `DEFAULT_GENERAL_LINKS`, `TRIP_WATCHPOINTS`, `DEFAULT_STAYS_META`).
3. Vérifier les tracés routiers (OSRM) et maritimes/fluviaux (OpenStreetMap Overpass pour les rivières — jamais de bateau à travers les terres).
4. Intégrer les photos validées (3 photos/jour + 5 photos officielles/hébergement : 3 ambiance/espaces + 2 logement réservé).
5. Valider le site avec l'auteur (dates, hôtels, horaires, liens, marchés, parkings, points de vigilance).

### Phase 2 — Finitions finales (uniquement lorsque le circuit est pratiquement terminé)
1. **Brochure imprimée A4** : générer l'image de carte réelle (`photos/carte_itineraire_osrm.png`) et suivre [`DIRECTIVES_BROCHURE_IMPRIMEE.md`](./DIRECTIVES_BROCHURE_IMPRIMEE.md).
2. **Présentation animée & narrée (`▶ Play`)** : rédiger le script narratif, vérifier la prononciation, générer les `.mp3` avec `edge-tts` et suivre [`DIRECTIVES_PRESENTATION_VOYAGE.md`](./DIRECTIVES_PRESENTATION_VOYAGE.md).

---

## 2. Données d'entrée à rassembler avec l'auteur
Pour démarrer un nouveau circuit, demander (ou extraire des e-mails si autorisé) :
- **Origine & retour** : pays/ville de départ, coordonnées GPS (`HOME`).
- **Dates exactes** : du jour 1 au dernier jour (`dateLabel` sur chaque jour).
- **Hébergements / pôles** : nom exact, adresse, coordonnées GPS, nombre de nuits et dates d'arrivée/départ, prix total, formule (petit-déj., demi-pension, logement seul), référence de réservation, date limite d'annulation sans frais / échéances de solde, URL officielle de l'hôtel, lien de l'office de tourisme local et lien des bus/transports en commun.
- **Étapes jour par jour** : titre, distance & temps de route estimés, liste des visites (coordonnées GPS + note + `isBonus: true` si optionnel + `parking` si pertinent), timing heure par heure (`schedule`), conseils/idées (`suggestions`), caractère `interchangeable` selon météo, et type `isBoat` / `boatFirst` avec `roadCoords` + `boatCoords` si traversée.
- **Jours fixes & contraintes** : marchés hebdomadaires, jours fériés / fêtes locales, horaires de bateaux/navettes, réservations obligatoires (`TRIP_WATCHPOINTS`), matériel spécifique à emporter (ex. jumelles, transats…).
- **Étude des marées (obligatoire sur toute région côtière à fort marnage, ex. Bretagne, Normandie, baie du Mont-Saint-Michel…)** : récupérer les **horaires, hauteurs et coefficients officiels** (SHOM / `maree.info`) pour chaque jour côtier, les afficher **directement dans le site** (pas seulement en lien externe), indiquer la **meilleure heure pour la vue la plus spectaculaire**, et **ajuster le timing de la journée** si une marée haute ou basse met nettement mieux en valeur un site (chaos rocheux, moulin à marée, île, banc de sable, plage, criques).
- **Documents & liens utiles** : PDF statiques (plans) copiés dans `docs/`, liens permanents officiels pour les horaires saisonniers (jamais de PDF saisonnier qui expirera), liens touristiques généraux.

---

## 3. Architecture & conventions d'interface à conserver à l'identique
- **Fichier HTML unique** (Leaflet + OpenStreetMap + OSRM + Tailwind + Lucide + auto-reload local sur `127.0.0.1`/`localhost`, sans clé API payante ni serveur Node.js).
- **En-tête compact** : statistiques globales (`~km • ~temps`) discrètement sur la ligne du titre, dates globales en sous-titre.
- **Barre de boutons mutuellement exclusifs** (chaque mode occupe toute la hauteur de la colonne gauche) :
  - **`Étapes`** : liste chronologique **et** retour à la vue globale de la carte.
  - **Lit rouge de profil (`#btn-stays`)** : liste détaillée des hébergements (coût, moy./nuit, formule, annulation, total général) ; la carte n'affiche alors que les hôtels avec leur **ordre** (`1.`, `2.`, `3.`…) et le nombre de nuits.
  - **`i` (`#btn-general-links`)** : `TRIP_WATCHPOINTS` (points à surveiller / réservations / matériel) + liens généraux intégrés en dur + ajout `+` et glisser-déposer d'URL.
  - **Galerie (`#btn-all-photos`)** : toutes les photos du voyage dans l'ordre `J1 → Jn`.
  - **Imprimer (`#btn-print`)** : déclenche `renderPrintView()` (brochure A4).
  - **`▶ Play` (`#btn-play-tour`)** : lance la présentation animée et narrée.
- **Ordre chronologique dans la barre latérale** :
  - Chaque hôtel/camping (`HOTEL_AFTER_DAY`) est placé **le soir de son arrivée**, entre le jour d'arrivée et le lendemain.
  - **Couleur des jours** : un jour de transition entre deux bases porte la couleur du **pôle de départ** (jusqu'à l'arrivée au nouvel hôtel le soir).
  - **Fiches hébergement dépliables** (même comportement que les étapes de jour) : adresse, check-in/out, accès/transports, boutons **`Site hôtel`**, **`GPS`**, **`Site du lieu`**, **`Bus & transports`**, liens personnels (`+`), et vignettes des 5 photos officielles.
- **Fiches Jour** :
  - Timeline unifiée (`Timing` + étapes numérotées synchronisées avec la carte + idées liées + liens officiels `IDEA_LINKS` + liens personnels `+`/glisser-déposer).
  - Bouton **`⛅ Météo – Marées`** à la demande (Open-Meteo + Open-Meteo Marine + lien `maree.info`).
  - Clic sur un lieu mentionné dans le texte (`EXTRA_PLACES`) → zoom doux sur la carte.
  - Galerie **magazine** : 1 grande photo paysage (`16/10`) + 2 photos secondaires (`4/3`).
  - **Clic sur un lit de la carte** : zoom + flou de la carte + ouverture de la galerie photo de l'hôtel (retour fluide à la fermeture).
  - **Visionneuse (lightbox)** : flèches `‹`/`›`, clavier (`←`/`→`/`Échap`), tactile (swipe), compteur et crédit/licence.

---

## 4. Règles sur les médias & liens
- **Photos de lieux** :
  - Qualité brochure professionnelle (lumineuses, ensoleillées, naturelles, cadrage soigné, pas de peintures/illustrations/IA).
  - 3 photos complémentaires par jour stockées dans `photos/galerie/` (`j01_1.jpg`…), avec crédits et licences vérifiés (Wikimedia Commons, domaine public, CC0, CC BY, CC BY-SA, ou collection personnelle).
- **Photos d'hébergements** :
  - 5 photos officielles récupérées sur le site de l'établissement (**3 ambiance / espaces communs / piscines** + **2 catégorie exacte de logement réservé**).
- **Liens durables** :
  - Tous les liens validés sont **intégrés en dur** (`DEFAULT_GENERAL_LINKS`, `IDEA_LINKS`, `HOTEL_STAY_INFO`) — ne jamais dépendre uniquement du `localStorage`.
  - Plans PDF fixes → copiés dans `docs/` et liés en chemin relatif (`docs/...pdf`).
  - Horaires saisonniers (bus, navettes) → toujours lier la **page officielle permanente**, jamais un PDF daté (*hiver/été*).
  - Nettoyer les URL de tracking publicitaire (`gclid`, `gad_source`, etc.).

---

## 5. Vérifications obligatoires & maintenance des directives
- Après toute modification JS importante : vérifier la syntaxe avec **`node --check`** (`RC: 0`).
- Vérifier que `localStorage` ne casse pas les données mises à jour (dédoublonnage par URL normalisée).
- **Documents vivants** : tant que le circuit de référence (`Bretagne`) évolue, toute amélioration structurante validée par l'auteur doit être **répercutée** dans les 3 fichiers de directives :
  1. `DIRECTIVES_CONSTRUCTION_SITE_VOYAGE.md` *(ce fichier)*
  2. `DIRECTIVES_PRESENTATION_VOYAGE.md`
  3. `DIRECTIVES_BROCHURE_IMPRIMEE.md`
