# Cahier des Charges — Brochure Imprimée A4 (Réutilisable)

Ce document décrit la structure exacte de la brochure imprimable (« Carnet de Voyage ») à fournir à l'IA pour tout nouveau circuit afin d'obtenir un résultat digne d'une brochure touristique haut de gamme, **simple à utiliser au jour le jour** et sans page vide ni contenu tronqué.

---

## 1. Format général & règles d'impression
- **Format papier** : **A4 Portrait** (`print-page`, saut de page forcé avec `break-after: page`).
- **Hauteur de page** :
  - Pages fixes (Couverture, Organisation, Notes) : `height: 268mm`.
  - Pages de contenu (Carte/Tableau, Jours, Hôtels) : `min-height: 262mm` (**ne jamais mettre `overflow: hidden`**, pour éviter toute troncature si une étape a plus de lignes).
- **Couleurs d'impression** : toujours activer `print-color-adjust: exact` ; utiliser une **couleur distincte par pôle/hôtel** (reprise sur les badges `J1`, filets d'en-tête, titres de sections et bandeaux d'hôtels).
- **Zéro page vide ou quasi vide** : chaque bloc doit remplir harmonieusement sa page (en-tête en haut, contenu équilibré, pied de page discret en bas).
- **Cohérence du pied de page** : titre du carnet + dates à gauche, numéro de page / nom du jour ou de l'hébergement à droite.

---

## 2. Structure exacte page par page

### Page 1 — Couverture magazine (`268mm`)
- Photo emblématique **plein cadre** (`object-cover`) + dégradé sombre vertical pour une lisibilité parfaite du texte blanc.
- En haut : badge *« Carnet de Voyage • Édition [année] »* à gauche, trajet global (`Origine ↔ Destination`) à droite.
- En bas :
  - Dates du séjour.
  - Grand titre de la destination + sous-titre des régions phares.
  - 3 pastilles clés : **nombre de jours / nuits**, **kilométrage total**, **temps de route estimé**.
  - Bandeau récapitulatif en colonnes (`J1`, `J2–J4`, etc.) donnant l'ossature du voyage.

### Page 2 — Le trajet en un coup d'œil (`min-height: 262mm`)
- Bandeau d'en-tête en dégradé sombre avec titre, boucle complète, dates et km/durée.
- **Carte réelle du circuit (`height: 76mm`)** : image statique pré-rendue sur **vrai fond OpenStreetMap + vrais tracés routiers OSRM** (jamais de fond blanc ni de lignes droites).
  - En dessous : **légende colorée** des pôles (`1. …`, `2. …`, etc. + Retour).
- **Tableau compact des étapes** (colonnes : `Jour` badge coloré, `Date`, `Étape`, `Points forts`, `Route` km + durée).
  - Toutes les journées (ex. `J1` à `J15`) doivent **tenir intégralement sur cette seule page** sans débordement ni troncature (`py-[3px]`, police compacte `8.5px–9px`).

### Page 3 — Organisation du séjour (`268mm`)
- Bandeau d'en-tête *« Vue d'ensemble & Réservations »* (départ/retour, dates, jours/nuits).
- **Tableau récapitulatif des hébergements** : nom, nombre de nuits, prix total, moyenne/nuit, formule & conditions d'annulation (+ ligne total général).
  - **Pas de photos d'hôtels** sur cette page (elles sont réservées aux pages dédiées entre les étapes).
  - **Pas de mini-carte en double** sur cette page.
- **Points pratiques & réservations (`TRIP_WATCHPOINTS`)** : hôtels à confirmer, échéances de paiements, bateaux/excursions à réserver, horaires/marchés, rythme/permutes météo et **matériel à emporter** (ex. jumelles, transats).

### Pages Jour (`J1` → `Jn`, `min-height: 262mm`) — 1 page par journée
1. **En-tête du jour** : carré arrondi coloré **`J{n}`**, date + nom du pôle, titre du jour, km/durée, badge *« Interchangeable »* si applicable, et **badge `🌊 Coeff. XX / YY`** pour toutes les étapes côtières concernées par les marées.
2. **Mosaïque magazine de 3 photos** :
   - 1 grande photo principale **paysage (`height: 60mm`)** avec légende sur dégradé sombre.
   - 2 photos secondaires côte à côte en dessous (**`height: 34mm`** chacune) avec légende.
   - Coins arrondis, aucun étirement (`object-cover`).
3. **Programme heure par heure** (`schedule`) : encadré blanc net, lignes compactes (`9.5px`).
4. **Deux encadrés côte à côte en bas** :
   - Gauche : **Étapes & Parkings** (liste des visites + parkings éventuels + hébergement ou arrivée du soir).
   - Droite (fond ambré léger) : **Idées & Conseils** (suggestions pratiques, marchés, alternatives météo).

### Pages dédiées Hébergement (`min-height: 262mm`) — insérées le soir d'arrivée
- Placée **entre le jour d'arrivée et le lendemain** (uniquement la première nuit de chaque séjour, pour les hébergements disposant de photos officielles).
- **Bandeau coloré** aux couleurs du pôle : *« Votre hébergement • Soir du Jour X (Date) »*, nom, sous-titre/dates, prix total + prix moyen/nuit.
- **2 encadrés d'infos clés** : *Formule & prestation* | *Conditions d'annulation & paiement*.
- **5 photos officielles** en 2 groupes clairement titrés :
  - **Ambiance, espaces communs & piscines** : 1 grande photo (`height: 68mm`) + 2 photos côte à côte (`height: 44mm`).
  - **Votre logement réservé** (catégorie exacte de chambre/cottage) : 2 photos côte à côte (`height: 46mm`).

### Dernière page — Notes, adresses & souvenirs (`268mm`)
- Page carnet personnel lignée/structurée pour noter sur place bonnes adresses, coups de cœur et souvenirs.

---

## 3. Règles éditoriales & cohérence des données
- **Même source de données** que le site interactif (`DAYS_DATA`, `HOTELS`, `HOTEL_GALLERIES`, `DAY_GALLERIES`, `TRIP_WATCHPOINTS`, `getStaysMeta()`).
- **Ne jamais dupliquer manuellement** les dates, prix ou étapes : toute modification dans le site se reflète automatiquement à l'impression.
- **Photos de qualité brochure** : lumineuses, naturelles, ensoleillées, pas de peintures/illustrations/IA, licences vérifiées pour les photos web ou collection personnelle.
- **Sélection des hôtels** : photos officielles récupérées sur le site de l'établissement (3 ambiance/espaces + 2 logement exactement réservé).

---

## 4. Checklist de vérification avant impression PDF
1. Aperçu PDF dans Chrome/Edge avec *« Graphiques d'arrière-plan »* activé.
2. Page 1 : couverture pleine page nette, texte blanc parfaitement lisible.
3. Page 2 : carte **réelle** (jamais fond blanc) + **toutes** les étapes (`J1 → Jn`) visibles sans troncature.
4. Page 3 : pas de carte en double, pas de photos d'hôtels, tous les `TRIP_WATCHPOINTS` présents (incluant matériel).
5. Pages Jour : 3 photos cadrées sans déformation, timing complet, parkings/hébergement lisibles, zéro page presque vide.
6. Pages Hébergement : placées exactement après le jour d'arrivée correspondant, 5 photos officielles + formule + annulation.
7. Dernière page : Notes & souvenirs propres sur 1 seule page.
