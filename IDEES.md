# Idées et décisions en attente

Liste de travail du projet « Vols directs depuis Lyon ». On traite les points un par un.
Statuts : 💡 idée · ❓ questions à trancher · 🛠 en cours · ✅ fait · ⏸ en pause

## Le cap du site
Pour les gens **qui aiment partir mais ne savent pas où aller**. On part de leur période, leur
budget et leurs envies, depuis leur aéroport, en vol direct ; le site leur donne des idées de
destinations, puis prépare le séjour (activités selon leurs goûts, quartier idéal pour dormir,
hôtels). Revenus : commissions à chaque étape (vol, hôtel, activités…).

## Problèmes à régler (tous d'un coup, plus tard)

**Météo incomplète ou approximative (fiches villes)**
- Ensoleillement absent : Sétif, Koutaïssi, Batna (pas de pluie non plus), Béjaïa (décembre).
  → pas de type de temps affiché ces mois-là, seulement la température.
- Jours de pluie retirés (source au seuil ≥ 0,1 mm, trop « pluvieux ») : Bruxelles, Vilnius.
- Jours de pluie au seuil ≥ 0,1 mm gardés (un peu surestimés) : Francfort, Düsseldorf, Belgrade,
  Istanbul, Tel Aviv, Dubrovnik (et source ancienne : 1971–2000).
- Jours de pluie absents de la source : Stockholm → seulement la température.
- Montréal : jours de pluie seulement (neige non comptée), seuil ≥ 0,2 mm.
- Seuil non précisé dans la source : Athènes, Corfou, Tanger, Oslo, Prague (jours de pluie),
  Amman, Sétif.
- Sources plus faibles ou anciennes : Beyrouth (période inconnue), Corfou et Athènes (1955–2010),
  Tanger (1961–1990), Sétif (1976–2005).
- Piste : une source unique pour toutes les villes (ex. Open-Meteo, normales calculées).

**Photos à améliorer**
- (10/11/2026) 12 photos remplacées à la demande du propriétaire (peu attractives ou hors de la ville) : Marseille (Vieux-Port),
  Valence (place de la Vierge), Alger (Notre-Dame d'Afrique), Tunis (Sidi Bou Saïd), Annaba (basilique Saint-Augustin), Milan (Duomo),
  Palerme (cathédrale), Nantes (château), Héraklion (forteresse de Koules), Dakar (baie et pirogues), Djerba (plage et dromadaires),
  Casablanca (minaret de la mosquée Hassan II). Gardées faute de mieux sur Commons : Batna (Timgad), Sétif (Djémila), Biskra
  (palmeraie), Brest (pointe Saint-Mathieu : photos de la ville toutes grises), Bari (front de mer), Oujda (porte de la médina).
- Prochaine étape demandée : diaporama de 3-4 photos par ville (fiches de l'accueil ET haut de la page guide), à faire ensuite.
- Moins réussies / basse résolution : Djeddah, Bucarest, Essaouira (pas de plage).
- Monuments italiens (Colisée, Duomo…) : la loi italienne demande une autorisation pour un usage
  commercial des images de biens culturels → à remplacer si le site devient commercial.
- Las Palmas : photo recadrée → préciser « recadrée » dans les crédits (licence CC BY).

**Fonctionnement**
- Une nouvelle destination n'a pas de fiche automatiquement (photo, texte, météo) : à faire à la
  main à chaque fois. Piste : script qui signale les villes sans fiche.
- Fiches Oslo, Ajaccio, Annaba, Brest : enregistrées mais pas encore vues à l'écran (pas de vol
  au moment du test).
- Prix rares au-delà de 2-3 mois (limite des données gratuites, voir point 8).

**Incident à retenir**
- Deux assistants ont envoyé une fois l'adresse e-mail du propriétaire dans une requête vers
  Wikimedia (User-Agent). Corrigé aussitôt ; consigne ajoutée pour les suivants.

## À faire

### 16. 💡 Tester le site avec des clients simulés
Le propriétaire veut voir où des clients sans aucun contexte bloquent. Version conseillée :
6 profils variés (famille, senior, étudiant…), lecture du texte de la page + quelques captures,
modèle moins cher, ~20-30 min et ~1,5-3 millions de tokens ; bloquer `api/prix` (crédits Ignav).
Rapport : liste des blocages classés par gravité. À lancer dans une conversation à part.


### 17. 💡 Assurance voyage en lien partenaire (noté le 25/10/2026, à faire plus tard)
Obligatoire en Géorgie depuis 2026 (carte Vitale et carte européenne d'assurance maladie non valables hors UE) ;
utile partout. Où l'afficher : dans l'encadré rouge « À savoir avant de partir » des pays où elle est obligatoire, et
une ligne « Assurance voyage » à l'étape 5 « Réserver » pour toutes les villes.
- **Chapka** (courtier français, groupe Aon) — conseillé : 10 % du prix, suivi 90 jours, relevé et virement mensuels ;
  demande à communication@chapka.com (guide de l'affiliation : chapka.fr/img/textes/1431.pdf).
- **EKTA** (dans Travelpayouts) : 20 %, 30 jours ; vente aux Français et site en français non vérifiés.
- **Heymondo** (site en français) : taux non publié, 30 jours.
- Règles : un statut est nécessaire (auto-entrepreneur, association, société) ; l'affilié n'a **pas le droit de vanter
  ni de vendre** l'assurance (profession réglementée, ORIAS), seulement dire qu'il faut être assuré et que des solutions
  existent ; mention « lien partenaire » / « publicité » à côté du lien.
- À faire par le propriétaire : s'inscrire (Chapka ou EKTA) et récupérer son lien ; ensuite affichage + captures.

### 11. ⏸ Nom et logo (mis de côté le 16/10/2026)
- **Piste du propriétaire (25/10/2026) : « Vaya »**, avec une nouvelle direction artistique (à venir). Domaines vérifiés
  le 25/10/2026 (registre Vercel) : **pris** vaya.com (Mada Communications, télécoms), vaya.fr, vaya.eu, vaya.travel,
  vaya.app, vaya.io, vaya.co, vaya.me, vaya.ai, getvaya.com, govaya.com, vayatravel.com, vayavoyage.com, vayavoyages.com,
  myvaya.com, heyvaya.com. **Libres** : vaya.voyage (≈ 10 $ la 1re année puis ≈ 52 $/an), vaya.vacations, vaya.holiday,
  vaya.guide, vaya.club, vaya.fun, vaya.flights, vaya-voyage.com et vaya-travel.com (≈ 11 $/an), vayavoyage.fr,
  vayavoyages.fr, vaya-voyages.fr, govaya.fr, vayaapp.fr, vayalyon.fr/.com. Rien acheté. Le critère « le .com doit être
  libre » n'est pas rempli pour vaya.com. À faire avant de choisir : marques (INPI, EUIPO), App Store et Google Play.
On reprendra quand la vision « voyage clé en main » et l'application seront plus claires
(le nom doit coller à tout le voyage, pas seulement aux vols).
- Souhait : un mot inventé, court, facile à dire dans toutes les langues, qui « sonne classe »
  (comme Amazon, Rolex) ; le sens viendra du logo et du slogan. **Le .com doit être libre.**
- Constat : tous les mots agréables de 5 lettres sont pris en .com → viser 6-7 lettres.
- Écartés : Envolo (.com pris, trop français), Voloko (.com pris depuis 2016),
  Voloco (.com pris, et appli de chant très connue).
- Libres en .com et .fr le 16/10/2026 : Livaka (cache « vaca(nces) »), Tovako, Vantoli,
  Lozava, Zolako, Jonura, Volokko, Voluko, Volakko.
- Avant de choisir : vérifier les marques (INPI, EUIPO) et la disponibilité du nom sur
  l'App Store et Google Play.
- Logo : 3 pistes déjà dessinées pour Envolo (pastille ronde, traînée en « E », étiquette de
  bagage) ; à refaire avec le nom retenu.

### 12. 💡 Application sur les stores (App Store, Google Play)
Le propriétaire compte sortir une vraie application. À décider : comment la fabriquer à partir
du site actuel, et à quel moment (avant ou après le « clé en main »).

### 10. 💡 Donner envie (inspiration)
Pour quelqu'un qui ne sait pas où aller, un prix ne suffit pas. Pistes :
- choisir par **envie** plutôt que par pays : soleil & plage, ville, nature, fête, culture,
  dépaysement… ;
- sur chaque fiche : une **photo**, une phrase « pourquoi y aller », la **météo** du mois choisi,
  la durée de vol ;
- un mode « Surprends-moi ».
- 🛠 (21/10/2026) `envies.json` : les 95 villes classées par envie (soleil, ville, gastronomie, nature,
  fête ; « ville » remplacée par « culture » = Culture et histoire). Maquettes A/B/C du formulaire montrées (destination en dernier, en filtre,
  ou remplacée par « Vous avez envie de quoi ? ») : choix du propriétaire en attente.

### 1. ✅ Recherche par jour / fourchette de dates
Pouvoir chercher un jour précis ou une fourchette (« du 10 au 15 nov. ») au lieu du mois entier.
- Plan proposé : le script récupère le prix le moins cher **par jour de départ** et par destination
  (Travelpayouts `grouped_prices`, vols directs) ; sur le site, un bloc « Quand ? » avec dates
  « du … au … » + raccourcis (ce week-end, mois…).
- Limite : certains jours n'auront pas de prix repéré (données issues des recherches des voyageurs).
- Questions : horizon **6 ou 12 mois** ?

### 2. ✅ Allers-retours en vols directs
- Plan proposé : aller-retour = **deux vols directs séparés** (Lyon → X, puis X → Lyon), comme
  vendent les low-cost. Le script récupère aussi les prix jour par jour dans le sens retour.
- Le site combine le meilleur aller + le meilleur retour selon les critères, affiche le total et le
  détail des deux vols. Destinations sans retour direct masquées en mode aller-retour.
- Vérification en direct au clic sur les **deux** vols ; lien Kiwi.com en aller-retour.
- Questions : durée sur place en **nuits** (« 2 à 4 nuits ») ou fourchette de dates de retour ?
  Mode par défaut : aller simple ou aller-retour ?

### 3. ✅ (première version) Deux façons de chercher : « période d'abord » ou « destination d'abord »
- **J'ai des vacances (la période prime)** : je donne ma période (ex. 2 semaines), je veux partir
  à coup sûr pendant ce créneau, peu importe où → toutes les destinations dont l'aller **et le
  retour** tiennent dans la période, triées du moins cher au plus cher.
- **J'ai une destination en tête (le prix prime)** : je choisis la destination, je suis flexible
  sur les dates → un calendrier des prix sur les mois à venir pour repérer les jours les moins
  chers (et la meilleure combinaison aller + retour pour une durée donnée).
- **Les deux combinés** : « pendant mes 2 semaines de vacances, quand partir à Lisbonne pour
  payer le moins cher ? » → je donne la destination, la période (aller et retour doivent y tenir)
  et le nombre de nuits voulu ; le site donne la meilleure combinaison aller + retour et son prix.
- **Suggestions d'autres durées** : proposer aussi des séjours un peu plus courts ou plus longs
  (toujours dans la période) s'ils sont moins chers. Ex. « 5 nuits : 120 € · 4 nuits : 85 € ».
- Idée d'interface : **un seul formulaire** qui couvre tous les cas — destination (facultative),
  période (du … au …), nuits souhaitées. Sans destination = « où partir ? » ; période large =
  « quand partir ? » ; les deux = combinaison.
- **Sans période (« je pars quand je veux »)** : pour ceux qui sont totalement flexibles →
  destination facultative, aucune date : le site trouve les meilleures combinaisons sur tout
  l'horizon (avec la durée de séjour souhaitée).
- Dépend des points 1 et 2 (prix jour par jour, retours).
- ✅ Validé par toi : la compréhension des deux modes est bonne.

### 4. 💡 VISION FINALE — préparer tout le voyage, pas seulement le vol
Reproduire et automatiser ta façon de préparer un voyage :
1. trouver la période / la destination → 2. trouver le vol → 3. repérer les activités à faire
(aujourd'hui : TikTok, forums, points sur Google Maps) → 4. choisir l'hébergement dans la zone
la plus proche de toutes les activités (« pile au milieu »).
- **Activités par ville**, préparées à l'avance pour chaque destination et livrées « prêtes ».
- **Sur-mesure selon les préférences** du voyageur :
  - centres d'intérêt : musées / culture, sport, tournée des bars, restaurants, … ;
  - gamme d'activités : haut de gamme, moyenne gamme, gratuites ;
  - **kids friendly** (adapté aux enfants) ;
  - gamme d'hôtel : haut, moyen, bas de gamme.
- **Carte** : les activités choisies en points, et la **zone idéale pour dormir** calculée au
  centre de ces points, avec des hébergements proposés dans cette zone.
- À découper en étapes (activités d'abord, puis zone + hébergement, puis préférences).
- 🛠 **Décidé le 16/10/2026 : on commence par Barcelone.** Organisation retenue : une **page
  guide par ville** (vol, incontournables, carte, quartiers, hôtels) avec, dedans, un bouton
  « Préparer mon séjour sur mesure » qui lance le parcours en 3 étapes (envies → activités
  cochées → quartier idéal + hôtels).
- Chaque activité affiche son **prix** et s'il faut **réserver à l'avance** (et combien de temps
  avant). Fiche détaillée : prix détaillés, conseils pratiques, bouton « Réserver » (partenaire,
  commission) **et** bouton « Site officiel » (pour garder la confiance).
- Le propriétaire connaît bien Barcelone : il relira la liste des activités avant mise en ligne.
- Commissions activités (via Travelpayouts) : **Tiqets accepté** ✅ ; GetYourGuide refusé pour
  l'instant (pas assez de trafic) → redemander quand les pages guides auront des visiteurs ;
  Viator à tenter.
- 🛠 **Page guide en ligne (première version)** : `ville.html?c=BCN`, accessible depuis le
  panneau « Voir » de Barcelone. Liste filtrable, fiche par activité (réservation, prix,
  pratique, site officiel), carte des activités. Liens Tiqets à ajouter dans `PARTNER_LINKS`
  (`ville.js`). Le bouton « Préparer mon séjour sur mesure » est marqué « Bientôt ».
- 🛠 **Devis (16/10/2026)** : on coche les activités (+), une barre « Mon séjour » donne le
  total ; le devis compte les **voyageurs** (adultes + âge de chaque enfant, choisis dans le
  formulaire de l'accueil, champ « Voyageurs ») avec les tarifs enfants (`tarifs` dans
  `guides/BCN.json`) et, si on vient d'un vol, le prix repéré du vol × voyageurs.
  Carte = même style que la carte des vols. Crédits photo dans « Crédits et mentions ».
- ✅ Les 12 prix douteux vérifiés sur les sites officiels (16/10/2026) ; tarifs enfants complétés
  quand le site les donne (sinon l'enfant est compté au prix adulte). Photo libre pour chaque
  activité, crédits dans « Crédits et mentions » > Photos > Photos des activités.
- 🛠 **Hôtels (16/10/2026)** : partie « Où dormir ? » sur la page guide. Quartier idéal = celui
  qui a le plus d'activités cochées à moins de 20 min à pied (cercle sur la carte), 5 quartiers
  dans `guides/BCN.json` (ne pas parler de quartiers « à éviter »). Gammes en mots : Juste pour
  dormir / Confort / Haut de gamme / Grand luxe. Dates = celles du vol (sinon à choisir).
  Prix réels aux dates : carte Stay22 (option C) dès que le propriétaire aura son identifiant
  `aid` (à mettre dans `STAY22_AID`, `ville.js`) ; en attendant, bouton vers Booking déjà rempli
  (dates, voyageurs, âges, étoiles), sans commission. Le prix de l'hôtel choisi se note à la
  main dans le devis (une carte externe ne peut pas renvoyer son prix au site).
- 🛠 **Hôtels en direct, « comme pour les vols »** : `api/hotels.js` (Vercel) interroge LiteAPI
  (clé dans la variable Vercel `LITEAPI_KEY`, à créer par le propriétaire) : hôtels autour du
  quartier, aux dates et pour les voyageurs (âges des enfants), filtrés par gamme (étoiles).
  Sur la carte : activités choisies en couleur, les autres en gris ; hôtels en pastilles de prix
  par nuit vert / orange / rouge (tiers les moins chers / milieu / plus chers). On touche un
  hôtel → « Choisir cet hôtel » → son prix entre tout seul dans le devis. Recherche seulement sur
  le bouton « Voir les hôtels », gardée 30 min. Sans clé : lien Booking déjà rempli.
  À faire ensuite : bouton « Réserver » (site de réservation LiteAPI à nos couleurs = commission).
- Travelpayouts « Drive » (script qui ajoute tout seul des liens et encarts partenaires) :
  **pas pour l'instant** (perte de contrôle sur le design, script tiers à déclarer pour les
  cookies, peu utile sans trafic). On place les liens Tiqets à la main.

### 13. 🛠 Matchs et événements pendant le séjour
- ✅ (18/10/2026) **Matchs faits** : foot, basket, rugby dans toutes les destinations, source
  gratuite SofaScore (MatchEnDirect et Flashscore n'ont pas d'API ; TheSportsDB gratuit ne donne
  qu'un match ; ESPN n'a pas la Pologne), via `matchs/CODE.json`, mis à jour à la main depuis une session Claude (SofaScore bloque GitHub). Les
  matchs du séjour apparaissent dans « Sport » comme des activités (prix estimé, lien billets).
  Reste : F1/MotoGP, tennis, et les grandes fêtes ci-dessous.
- ✅ (19/10/2026) **Mise à jour automatique** : tâche Claude programmée chaque lundi (Sonnet), car
  SofaScore bloque GitHub et Vercel (403) et l'offre gratuite d'API-Sports ne donne que
  hier/aujourd'hui/demain (payant ≈ 19 $/mois par sport : à reconsidérer si le site rapporte).
  Matchs reportés ou annulés : **retirés** du site (choix du propriétaire : « on n'est pas un site
  de foot »). **Pas de promesse** du genre « d'autres matchs seront annoncés »
  (refusé par le propriétaire).
Sur la page d'une ville, selon les dates du voyageur : « Pendant votre séjour : Barça – Real,
sam. 14 nov. ». À Barcelone : FC Barcelona et Espanyol (foot), Barça et Joventut Badalona
(basket) ; plus F1/MotoGP à Montmeló, tennis en avril. Le match devient une activité à cocher.
- ❓ Source des calendriers : le propriétaire veut **éviter un abonnement payant**.
  Testé : TheSportsDB gratuit = trop limité (5 matchs), complet ≈ 9 $/mois ;
  football-data.org gratuit = foot seulement (clé gratuite à mettre dans les secrets GitHub).
  Pistes gratuites à étudier : calendriers publiés par les clubs/ligues (fichiers .ics),
  sites de calendriers téléchargeables, Euroligue (site officiel).
- À faire **après** la page Barcelone.
- Aussi les **grandes fêtes** aux dates du séjour : Thanksgiving, marchés de Noël (Alsace,
  Allemagne, Europe de l'Est), 14 juillet, Fallas, Oktoberfest…

### 14. 💡 Idées notées après le test du circuit (propriétaire et sa femme)
- **Passeport et documents** nécessaires selon la destination (ex. Londres : passeport +
  autorisation ETA), à afficher dans « Mon voyage ».
- **Restaurants** classés par **moyenne bayésienne** (méthode IMDb, déjà utilisée par le
  propriétaire pour Lyon) : score = v/(v+m) × R + m/(v+m) × C, avec R = note Google,
  v = nombre d'avis, C = note moyenne de l'échantillon (≈ 4,5), m = avis « de référence »
  (≈ 1 000 à 1 500). Peu d'avis → ramené vers C ; beaucoup d'avis → la vraie note compte.
  Exigence : couvrir **presque tous** les restaurants, au minimum tous ceux de plus de
  2 000-3 000 avis (pas seulement une vingtaine de recherches comme pour Lyon).
  Piste : Google Places « Nearby Search » sur une grille qui couvre toute la ville, cases
  redécoupées là où c'est dense ; lancé par une GitHub Action (clé dans les secrets GitHub,
  jamais dans le code) ; attention aux règles Google (mention « Google », pas de stockage
  durable des notes → rafraîchir chaque mois).
  **Méthode retenue (oct. 2026, Barcelone) :** le classement brut favorise les restaurants qui
  demandent des avis en masse (grills argentins, pizzerias touristiques). On part donc des
  adresses **réputées** (guides, Michelin Bib Gourmand, presse), on garde celles dont la note
  Google est bonne (≥ 4,4 en général), et le propriétaire choisit le top 10 à la main. Pas
  d'étoiles Google affichées sur le site ; mise à jour une fois par an.
  Précision du propriétaire : c'est un site de **voyage**, pas un guide culinaire → privilégier
  les adresses **connues et photogéniques** (Instagram, TikTok), avec la note comme garde-fou ;
  3 gammes de prix × 3 restaurants, pas deux restaurants du même genre dans une gamme, pas de
  tapas dans les trois gammes.
- À proposer au fur et à mesure, quand c'est pertinent.

### 5. 💡 Changer d'aéroport de départ (Genève, Marseille…)
Déjà prévu dans le script (variable `ORIGIN`), reste à l'exposer sur le site.

### 6. 💡 Alertes de baisse de prix
Être prévenu quand un prix baisse sur une destination ou une période suivie.

### 7. 💡 Protéger le site (usage perso)
Mot de passe simple à l'ouverture, pour éviter que des inconnus consomment les recherches Ignav.

### 8. 💡 Combler les trous au-delà de 2-3 mois
Les prix « repérés » (Travelpayouts) sont nombreux sur les 2-3 prochains mois, puis rares
(ex. 252 prix aller en novembre, 19 en avril, 2 en août). Idée : pour une destination + une
période courte, un bouton « Chercher en direct sur toute la période » qui interroge Ignav jour
par jour (aller + retour). Coût : environ 2 recherches par jour de la période
(ex. 14 jours ≈ 28 recherches ≈ 0,06 $).

### 9. 🛠 Direction artistique
Pop retenu et appliqué par défaut, version épurée : 3 couleurs (encre bleu nuit, papier
crème, accent corail), avion qui décolle à la place du soleil. Les autres essais restent
visibles via ?da=… (barre d'essai seulement dans ce cas) ; à supprimer une fois validé.

## En attente d'un tiers

- ⏸ **Affiliation Kiwi.com** : demande en cours d'examen chez Travelpayouts (plusieurs jours).
  Si acceptée : coller le modèle de lien dans `KIWI_AFFILIATE_TEMPLATE` (app.js).
  Pas bloquant : le site est pour un usage perso pour l'instant.

## À surveiller

- Ryanair : la vérification en direct (Ignav) n'a pas trouvé le vol Ryanair Lyon → Dublin
  (Aer Lingus proposé à la place). Couverture Ryanair à confirmer.
- Crédit Ignav : 1 000 recherches gratuites, puis ~2 $ / 1 000.
- Tunis (`guides/TUN.json`) : le 1er janvier 2027, les entrées des musées et sites tunisiens augmentent (Bardo 45 dinars,
  Carthage, El Jem et Kairouan 30, billet combiné Bardo + Carthage 70) : mettre à jour les prix de la fiche.

## Fait

- ✅ (08/12/2026) **Page guide d'Essaouira** (`guides/ESU.json`, `transport` = « le petit taxi », `transport_loin` = grand taxi), préparée en autonomie :
  18 activités (Skala de la Ville, Skala du Port 60 DH, port et barques bleues, médina et souks, Mellah et synagogues, Bayt Dakira (gratuit), galeries,
  grande plage, île de Mogador (vue seulement, réserve fermée), kitesurf (Explora 660 DH les 2 h), surf (330 DH), cheval ou dromadaire à Diabat (≈ 23 €),
  Bordj El Berod et Diabat, hammam en riad (250 à 450 DH), Sidi Kaouki, Imsouane (journée surf ≈ 80 €), coopératives d'argan d'Ounagha, Festival Gnaoua
  (24-26 juin 2027)), 18 restaurants (note pondérée, C = 4,38, 142 restaurants via ~36 listes Wanderlog ; Heure Bleue Palais = Relais & Châteaux ; pas
  de Michelin ni de Gault&Millau à Essaouira), 5 quartiers, passeport (Maroc). Source principale des prix : **essaouira.org** (pages datées d'oct.-nov. 2026).
  **Pas d'Apify** (destination moyenne) : badges Tendance d'après les blogs et le nombre de listes Wanderlog. Écartés : musée Sidi Mohammed Ben Abdallah
  (fermé, sans date de réouverture), La Table by Madada, Retro Corner et La Coupole (fermés temporairement), quad et buggy (interdits par la loi sur les
  plages et dunes), Taros, Il Mare, Salut Maroc, Chez Sam (notes ≤ 3,9), stands du port (4,0 : cités dans l'activité du port), golf, souk de Had Draa et
  ateliers de thuya (pas de photo libre). Prix estimés : grand taxi pour Sidi Kaouki, petit taxi pour Diabat, Seafood Corner, Taverna Bolognese,
  La Licorne, Zahra's Grill, Heure Bleue Palais (d'après le menu homard à 900 DH). Photos des restaurants : toutes d'illustration, reprises d'autres villes.
- ✅ (08/12/2026) **Page guide de Catane** (`guides/CTA.json`, `ville` = « Catane » : pas de vol en ce moment, ligne saisonnière ; `transport` = « le métro ou le bus » ; `prix_match` = 16 €), préparée en autonomie :
  24 activités (piazza Duomo, cathédrale Sant'Agata (12 € le parcours complet), coupole de la Badia, Pescheria, monastère des Bénédictins (10 €),
  San Nicolò, théâtre antique (8 €), amphithéâtre, via Crociferi, via Etnea et jardin Bellini, foire du marché, palais Biscari, Aci Trezza,
  plage de La Playa, match du Catania FC (Serie C, virage 16 €), Etna par le téléphérique (54 €, 82 € jusqu'à 3 000 m), cratères Silvestri,
  vins de l'Etna, Taormine, Syracuse, Noto, gorges de l'Alcantara (avril à octobre)), 18 restaurants (note pondérée, C = 4,30, 696 lieux
  via 52 listes Wanderlog ; Michelin 2027 : Sapio, Coria et Zash 1 étoile, Turiddu Bib Gourmand, Materia sélectionné ; institutions :
  Savia, Antica Marina, Razmataz), 5 quartiers, pas de formalités (Union européenne). **Réseaux sociaux (Apify, 1 passage, 0,48 $ ;
  Reddit en échec)**. Écartés : Castello Ursino (fermé jusqu'en 2027), Teatro Massimo (fermé jusqu'au 31/12/2026, cité seulement dans la
  soirée), Acqualavica, Gambero Pazzo et Munnu Arancinu (fermés temporairement), restaurants de viande de cheval de la via Plebiscito
  (sanctions d'hygiène). Prix estimés : Badia, Alcantara, dégustations de vins, château d'Aci Castello, cars, tarifs enfants de l'Etna.
  18 photos d'illustration pour les restaurants (8 reprises d'autres villes).
- ✅ (06/12/2026) **Page guide de La Rochelle** (`guides/LRH.json`), préparée en autonomie : 24 activités (les 3 tours 9,50 € (gratuit avant 18 ans,
  et avant 26 ans pour les résidents UE), Vieux-Port, rue du Palais et Grosse Horloge, Aquarium 18,50 €, musée Maritime, Muséum et musée du Nouveau Monde 8 €
  (gratuits avant 18 ans), Bunker 9,50 €, bus de mer 3 €, Minimes et phare du Bout du Monde, plages de la Concurrence et des Minimes, Saint-Martin-de-Ré (bus 150,
  2,50 € le trajet), phare des Baleines 4,80 €, croisières Inter-Îles (Fort Boyard 23,50 €, île d'Aix 32,50 €, 3 ports et base sous-marine 22 €, Oléron 27,50 € ;
  pas de bateau l'hiver, reprise en avril 2027), Rochefort et Corderie royale 10 €, Brouage, Marais poitevin (≈ 14 €, estimation), Châtelaillon-Plage, match du
  Stade Rochelais (estimation 35 €, stade presque toujours complet), Francofolies (60-80 € en 2026)), 18 restaurants (note pondérée, C = 4,443, ~140 restaurants
  lus via les listes Wanderlog, complétés par Google Maps ; Michelin 2026 : seul Christopher Coutanceau, 3 étoiles (L'Hysope a perdu la sienne) ; Gault&Millau
  pour les autres récompenses : Les Flots 14,5, Impressions 14, Marah 13,5, Le Mail, DIJO et La Yole de Chris 12,5, Annette et Host 12 ; institution : Les 4 Sergents ;
  tendance (recherche web, pas d'Apify) : Iséo, La Storia), 5 quartiers (Vieux-Port, centre historique, Saint-Nicolas et Gabut, Concurrence, Minimes), `transport` =
  le bus, pas de formalités. Écartés : musée des Beaux-Arts (fermé pour travaux), Moule Shop, A 2 Pas du Marché, Opaline, La Cabane de Pampin (définitivement fermés),
  L'Écailler (La Flotte, fermé pour l'hiver), Bar André et Café de la Paix (notes Google trop basses). `ville.js` : « à La Rochelle » (le « La » garde sa majuscule).

- ✅ (06/12/2026) **Page guide de Beyrouth** (`guides/BEY.json`, `ville` = « Beyrouth » : pas de vol en ce moment ; `transport` = « un taxi ou un VTC (Uber, Bolt) », pas de métro ; `prix_match` = 5 €), préparée en autonomie :
  23 activités (centre-ville, corniche, musées, quartiers, plus les sorties d'une journée : Jeita, Harissa, Byblos, Batroun, Beiteddine, Qadisha et cèdres, Baatara, ski à Mzaar),
  18 restaurants (6 par gamme, notes Google pondérées avec C = 4,34 ; Tawlet, Enab et Fekharit el Sultan écartés car fermés), 5 quartiers. Baalbek, Anjar et Saïda écartés
  (zones rouges de France Diplomatie). Encadré « À savoir » très prudent (pays déconseillé sauf raison impérative, aéroport qui peut fermer, visa gratuit à l'arrivée,
  refus avec un tampon israélien, paiement en dollars). Plusieurs prix de musées en livres libanaises sont des estimations (`estimation`). Apify non lancé.
- ✅ (05/12/2026) **Page guide de Palerme** (`guides/PMO.json`, `ville` = « Palerme » : pas de vol en ce moment, ligne saisonnière ; `transport` = « le bus »), préparée en autonomie :
  25 activités (cathédrale et toits 12 €, palais des Normands et chapelle Palatine 19 € / 15,50 € mar.-mer., Quattro Canti et fontaine Pretoria, Martorana + San Cataldo,
  Gesù de Casa Professa, Santa Caterina et ses terrasses ≈ 10 €, Teatro Massimo 14 €, catacombes des Capucins 5 €, San Giovanni degli Eremiti, Zisa, Abatellis, Salinas,
  Steri, oratoires de Serpotta, palais Butera, opéra des pupi, jardin botanique, Kalsa, soirée à la Vucciria, Mondello, mont Pellegrino, match du Palermo (Serie B,
  `club` = « Palermo », `prix_match` 22), Monreale, Cefalù, Ségeste 12 €), 18 restaurants (C = 4,30 ; Michelin 2027 : MEC et Charleston 1 étoile, Osteria Mercede
  Bib Gourmand ; institutions Chiluzzo, I Segreti del Chiostro, Ai Cascinari, Maestro del Brodo), 5 quartiers. Réseaux sociaux (Apify, 1 passage, 0,62 $ ; Reddit en échec) :
  tendance pour cathédrale, palais des Normands, Quattro Canti, Martorana, Casa Professa, Santa Caterina, Teatro Massimo, Mondello, Monreale, Cefalù ; restos Ke Palle,
  I Segreti del Chiostro, BIGA. Écartés : Antica Focacceria San Francesco (3,9), Nni Franco U Vastiddaru (4,1), Ferro di Cavallo (4,0), Nino 'u Ballerino (4,1),
  Osteria dei Vespri (4,1), Buatta (4,1, pourtant Bib Gourmand), Gagini (4,2, plus étoilé), Dolce Capo (fermé temporairement), réserve du Zingaro (incendie de 2025,
  réouverture partielle). Prix estimés : billets des toits de Santa Caterina, palais Butera (« à partir de 11,50 € »), spectacle des pupi (grille 2025), menus de MEC,
  Charleston, A'Cuncuma et Bye Bye Blues, car pour Ségeste. Pas de lien Tiqets (Zisa 11 € au lieu de 8 €). 17 photos d'illustration (plats, rues voisines).
- ✅ (04/12/2026) **Page guide de Florence** (`guides/FLR.json`, `transport` = « le tram ou le bus », pas de métro), préparée en autonomie : 26 activités
  (Duomo gratuit, coupole avec le Brunelleschi Pass 30 €, campanile, Offices 29 € réservé, David 16 + 4 €, Palazzo Vecchio 18 € et tour 20 € depuis la hausse
  du 01/02/2026, corridor de Vasari 47 €, Pitti + Boboli 22 €, Bardini, Bargello, chapelles des Médicis, Santa Croce, Santa Maria Novella et sa pharmacie,
  Brancacci 15 €, Strozzi, Galilée, buchette del vino, Oltrarno, toit-terrasse, Fiesole, Pise, Sienne/Chianti en excursion, match de la Fiorentina
  (`prix_match` 40, stade en travaux jusqu'en 2027)), 18 restaurants (C = 4,478 ; Pinchiorri 3 étoiles, Gucci Osteria, Borgo San Jacopo et Atto 1 étoile ;
  Gucci Osteria gardée malgré sa note de 4,2 pour l'étoile), 5 quartiers. Réseaux sociaux (Apify, 1 passage) : tendance pour Duomo, coupole, Offices, David,
  Ponte Vecchio, Piazzale Michelangelo, Santa Maria Novella, buchette, toits, Fiorentina ; restos All'Antico Vinaio, Vivoli, Sostanza, Zà Zà, Brindellone,
  Cibrèo, Atto, Buca Lapi, Golden View. Écartés : Trattoria Dall'Oste, La Bistecca, Ciro and Sons (avis en masse), Trattoria Cammillo (fermée temporairement),
  Santa Elisabetta (2 étoiles, fermée temporairement), Sergio Gozzi (trop proche de Trattoria Mario). Pas de lien Tiqets (comme Rome, Naples, Milan).
- ✅ (04/12/2026) **Page guide de Toulouse** (`guides/TLS.json`), préparée en autonomie : 26 activités (Capitole, Saint-Sernin et sa nouvelle
  rosace, Jacobins, musée des Augustins rouvert fin 2025, fondation Bemberg, Saint-Raymond, Abattoirs, Muséum, Cité de l'espace, Aeroscopia, visite
  d'Airbus, Halle de La Machine et Minotaure, Envol des Pionniers, quais de la Garonne, canal du Midi, jardin japonais, jardin des Plantes, croisière,
  cathédrale Saint-Étienne, Bazacle, Château d'Eau, place Saint-Pierre, excursions Carcassonne et Albi, matchs du Stade Toulousain et du TFC) ;
  18 restaurants (Le Détaillant, La Fiancée, Prima Lova, Le Grenier de Pépé, Jiao Zi Guan, Le Magret ; Les Sales Gosses, Émile, Aux Pieds Sous la
  Table, L'Air de Famille, Agapes, IORI ; Py-R, Michel Sarran, Sept, L'Écorce, Acte 2, Au Pois Gourmand) ; 5 quartiers. Pas d'Apify (destination moyenne) :
  badges « tendance » d'après la presse locale et les blogs. Note moyenne pondérée de la ville C = 4,377 (648 restaurants notés). Jardins de l'Opéra (4,1)
  et Le Bibent (4,2) écartés par le garde-fou malgré leur renommée. Prix des trains Toulouse-Albi/Carcassonne estimés (site liO illisible d'ici).
- ✅ (04/12/2026) **Page guide de Tel Aviv** (`guides/TLV.json`), préparée en autonomie : 24 activités (vieux Jaffa, port et marché aux puces de
  Jaffa, musée Ilana Goor, Ville blanche et boulevard Rothschild, musée d'Art, ANU, MUZA, Neve Tzedek, Nahalat Binyamin, plages, promenade à vélo, port de
  Tel Aviv, parc HaYarkon, surf, Florentin, Sarona, parc Midron Yafo, Safari de Ramat Gan, excursions Jérusalem, Massada et mer Morte, Césarée, Haïfa, match
  du Maccabi) ; 18 restaurants (Abu Hassan, HaKosem, Saluf & Sons, HaMalabiya, Café Puaa, Prozdor ; Haachim, Nam, Onza, Ouzeria, Hôtel Montefiore,
  Teder.fm ; OCD, Mashya, Claro, Pastel, Taizu, George & John) ; 5 quartiers ; encadré « À savoir avant de partir » : **France Diplomatie déconseille
  Israël sauf raison impérative** (mise à jour du 15/09/2026), passeport valable 6 mois, ETA-IL 25 ₪. Écartés : Manta Ray et Alma Beach (fermés), HaSalon,
  Miznon, Dr Shakshuka, Old Man and the Sea, Alena (notes trop basses). Visites guidées du Bauhaus Center suspendues. Pas d'Apify (tendances à faire plus
  tard). 42 photos libres Commons (restaurants surtout en photos d'illustration).
- ✅ (03/12/2026) **Page guide de Brest** (`guides/BES.json`), préparée en autonomie : 24 activités (Océanopolis 22,90 € en ligne, château et musée
  national de la Marine 12 € (gratuit avant 26 ans, fermé le mardi d'octobre à mars et de début janvier à début février), Ateliers des Capucins, téléphérique
  2,20 € aller-retour, musée du 70.8 9 €, tour Tanguy, rue Saint-Malo, cours Dajot, Conservatoire botanique (serres 6 € pendant les vacances), Petit Minou,
  pointe Saint-Mathieu (phare 5 €), Ouessant (≈ 36 € l'aller-retour, estimation : site Penn Ar Bed refusé), presqu'île de Crozon (bateau Brestoa 36 €), tour de la
  rade 22 €, goélette La Recouvrance 59 € (mai à septembre), phare de l'île Vierge 25 €, FHEL de Landerneau 10 € (Warhol jusqu'au 24/01/2027), abbaye de Daoulas
  11 €, Plougastel, match du Stade Brestois (`club`), Vag sauna 25 €, Moulin Blanc, Le Conquet, Jeudis du Port), 18 restaurants (note pondérée, C = 4,241,
  ~209 restaurants lus via les listes Wanderlog ; Michelin 2026 : L'Embrun, Hostellerie de la Pointe Saint-Mathieu et La Butte 1 étoile, Peck & Co Bib Gourmand ;
  Le M, La Tentation des Mets et Château de Sable sélection ; institutions : Crêperie Moderne (1922), Le Tour du Monde, La Maison de l'Océan, Le Crabe Marteau),
  5 quartiers (centre, port de commerce, Recouvrance, Saint-Martin, Moulin Blanc), `transport` = le tram, pas de formalités. Pas d'Apify (destination moyenne) :
  badges tendance d'après une recherche web. Écarté : Hinoki (fermeture temporaire). 17 photos de restaurants d'illustration (vraie : Saint-Mathieu).

- ✅ (02/12/2026) **Page guide de Corfou** (`guides/CFU.json`, champ `ville` = Corfou : ligne d'été, pas de vol en ce moment), préparée en
  autonomie : 27 activités (vieille ville vénitienne, Vieux Fort 10 €, Nouveau Fort 5 €, Liston, Saint-Spyridon, musées asiatique et
  archéologique, Mon Repos, Kanoni, Achilleion (7 € : intérieur fermé pour restauration, jardins seulement), Casa Parlante, Paleokastritsa
  et ses grottes en bateau, Angelokastro, Porto Timoni, Canal d'Amour, Kassiopi, Pelekas, Glyfada, Pantokrator et vieille Perithia,
  Paxos et Antipaxos (45 €, lien Tiqets), Albanie (Saranda et Butrint, carte d'identité), bateau à louer, Aqualand, lagune de Korission,
  balade à dos d'âne). Prix des sites d'État relevés sur tickets.hh.gr (gratuit pour les moins de 18 ans). 18 restaurants (note pondérée,
  C = 4,49, ~680 lieux Wanderlog + Google Maps) ; pas de Michelin en Grèce hors Athènes : récompenses = Toques d'or Athinorama 2026
  (Etrusco, meilleur restaurant de Grèce, Venetian Well, Makris) et Greek Cuisine Awards 2026. Apify lancé une fois (~0,5 $).
  `ile: true` ; 5 lieux : Corfou-ville, Gouvia-Dassia, Kassiopi, Paleokastritsa, Pelekas-Glyfada. Beaucoup de restaurants fermés
  l'hiver (Etrusco, Toula's…) : saison notée dans les textes. Photos des restaurants : d'illustration sauf White House et Venetian Well.
- ✅ (01/12/2026) **Page guide du Caire** (`guides/CAI.json`, champ `ville` = Le Caire : pas de vol en ce moment), préparée en autonomie : 26 activités
  (pyramides de Gizeh et Sphinx 700 livres ≈ 11 € (intérieur de Khéops 1 500 livres en plus) ; Grand Musée égyptien 1 830 livres ≈ 30 € depuis le 01/11/2026,
  920 pour les enfants, créneau à réserver sur tickets.gem.eg ; musée de Tahrir 550 ; musée de la Civilisation (momies royales) 550 ; Saqqarah 600 ; Dahchour 200 ;
  citadelle 550 ; sultan Hassan et Al-Rifaï 220 ; Ibn Touloun (gratuit) et Gayer-Anderson 100 ; Khan el-Khalili ; rue Al-Muizz ; Caire copte (musée 280) ;
  musée d'Art islamique 340 ; parc Al-Azhar ; felouque ; tour du Caire 350 ; derviches de la Wekalet El-Ghouri 90 ; Zamalek ; centre-ville khédivial ; église
  troglodyte du Mokattam ; palais du baron Empain 220 ; palais Manial 220 ; dromadaire face aux pyramides ; match d'Al Ahly (`club` = Al Ahly FC, `prix_match` 5 €,
  Fan ID sur Tazkarti) ; Alexandrie ; Fayoum et Wadi el-Hitan (France Diplomatie : pas plus loin dans le désert)), tarifs officiels sur egymonuments.gov.eg
  (taux : 1 € ≈ 62 livres). 18 restaurants (note pondérée, C = 4,289, 732 restaurants lus via 139 listes Wanderlog ; pas de Michelin en Égypte : MENA's 50 Best 2026,
  Khufu's 1er, Zööba 32e, Sachi 37e ; Kazoku (25e) et Reif Kushiyaki (20e) écartés, à New Cairo, à 25 km), 5 quartiers (centre-ville et Garden City, Zamalek, Gizeh,
  Caire islamique, Héliopolis), `transport` = un taxi (Uber ou Careem), formalités comme Hurghada (visa 30 $ à l'arrivée). **Réseaux sociaux (Apify) lancés**
  (un lancement, 0,48 $ ; Reddit vide) : tendance si 2 réseaux et au moins 4-5 citations (pyramides, GEM, musée de Tahrir, Saqqarah, citadelle, Khan el-Khalili,
  Al-Muizz, Caire copte, parc Al-Azhar, felouque, tour du Caire, Zamalek, centre-ville, dromadaire ; Abou Tarek, Zööba, Khufu's, 9 Pyramids Lounge).
  Écartés : Sequoia (Zamalek, **définitivement fermé** d'après Google Maps), Felfela (3,6), Abou El Sid (3,8), El Fishawy (3,8 ; cité dans le texte du souk),
  Café Riche (4,0 ; cité dans le centre-ville), Kebabgy (3,9), Taboula (doublon libanais/syrien avec Abou al Zouz). Prix estimés : parc Al-Azhar, felouque,
  tour du Caire, derviches, dromadaire, match, excursions et tous les restaurants (cartes non publiées). 16 photos de restaurants d'illustration (vraies : la façade d'Abou Tarek,
  la Grand Nile Tower du Revolving Restaurant). Correction au passage dans `ville.js` (`cityIn`) : « Que faire au Caire ? », « Photo du Caire »,
  « dans tout le Caire » au lieu de « à Le Caire ».

- ✅ (10/11/2026) **Prix vérifié en direct reporté partout** : après « Vérifier le prix en direct », la fiche de la liste
  (« Prix vérifié en direct »), le point de la carte et le lien vers le circuit prennent le prix vérifié (gardé 30 min) au lieu de
  l'ancien prix repéré. Test du propriétaire : Valence 18 déc. → 3 janv., 284 € repérés, 390 € vérifiés (vacances de Noël, prix
  repérés vus jusqu'à 5-6 jours plus tôt par d'autres voyageurs).
- ✅ (08/11/2026) **Page guide de Djeddah** (`guides/JED.json`, `transport` = « un taxi (Uber ou Careem) », pas de métro), préparée en
  autonomie : 19 activités (Al-Balad Unesco, maisons Nassif, Al-Matbouli et Baeshen (gratuites d'après Visit Saudi), musée de la mer
  Rouge à Bab Al-Bunt (ouvert en déc. 2025, gratuit, fermé le lundi), teamLab Borderless (150 riyals, 115 de 13 à 17 ans, 50 de 4 à 12 ans,
  fermé le lundi), souks Al-Alawi et Bab Makkah, marché aux poissons, fontaine du roi Fahd, corniche et Waterfront, sculptures de la
  corniche, mosquée flottante Al-Rahma, Yacht Club, île de Bayada en bateau (≈ 360 riyals, Platinumlist), plages et clubs d'Obhur (dès
  150 riyals), aquarium Fakieh (69/57 riyals), match de l'Al-Ittihad (50-125 riyals, WeBook ; champ `club` mais pas de `matchs/JED.json` :
  l'Arabie saoudite n'est pas dans le script des matchs), musée Al-Tayebat (80 riyals), excursion à Taïf (dès ≈ 106 €)), 18 restaurants
  (note pondérée, C = 4,29, ~550 restaurants lus via 66 listes Wanderlog + Google Maps en affichage limité ; **Michelin 2026** (nouveau
  guide saoudien) : Bib Gourmand The Lucky Llama, sélection Kuuru, Niyyali, Rasoi by Vineet, Meez, Tamees House ; **Gault&Millau 2026**
  (sa.gaultmillau.com, prix des cartes lisibles) : Lola Brasserie 15/20, Shang Palace 14, Tofareya 13 ; MENA's 50 Best 2026 : Kuuru 6e),
  5 quartiers. Formalités : visa électronique 395 riyals assurance comprise (visitsaudi.com, page « visa-regulations », pays = France),
  passeport valable 6 mois après le séjour. Taux : 1 € = 4,19 riyals (BCE en dollars × 3,75). `prix_match` 15 €. **Sans Apify**
  (destination peu couverte en Europe ; crédit du mois épuisé de toute façon) : badges tendance d'après le web. Écartés : Samia's Dish
  (Bib Gourmand, fermé définitivement) et Yaza (fermé temporairement), Karamna (3,9), Alieia (3,7), centre d’art Hayy Jameel (pas de photo libre),
  Maison des arts islamiques (prix incertain). 21 photos d'illustration (plats), dont teamLab (photo de Tokyo).

- ✅ (09/11/2026) **Page guide de Milan** (`guides/MIL.json`), préparée en autonomie : 27 activités (Duomo et terrasses (Duomo Pass 22 € à pied,
  26 € en ascenseur ; moitié prix de 6 à 18 ans), Cène de Léonard (15 € ; 2 € de 18 à 25 ans ; gratuit avant 18 ans ; ventes par trimestre +
  places ajoutées le mercredi à midi), Galerie Victor-Emmanuel II, château des Sforza (10 € depuis la hausse des musées municipaux du
  10/05/2026), parc Sempione, Pinacothèque de Brera (15 €), ruelles de Brera, Navigli à l'apéritif, Porta Nuova et Bosco Verticale, musée de la
  Scala (12 € ; 8 € de 6 à 18 ans), Fondation Prada (15 €), San Maurizio, San Satiro, Sant'Ambrogio, cimetière monumental, villa Necchi
  (15 € ; 9 € de 6 à 18 ans), musée du Novecento (10 €), Ambrosienne (17 €), musée des sciences (10 €), match à San Siro (`club` = Inter, visite
  du stade 30 €), lac de Côme et Bergame en train, HangarBicocca, tram de 1928 (2,20 €, paiement sans contact depuis 2026), QC Termemilano,
  Quadrilatère de la mode, colonnes de San Lorenzo), 18 restaurants (note pondérée, ~1 200 lieux lus via 87 listes Wanderlog, géo 9624 ;
  Michelin 2026 : Enrico Bartolini al Mudec 3 étoiles, Seta 2 étoiles, IYO et Il Luogo di Aimo e Nadia 1 étoile, Trippa Bib Gourmand),
  5 quartiers, pas de formalités (Union européenne), `prix_match` 40 €. **Réseaux sociaux (Apify) non lancés** (crédit du mois épuisé) :
  badges tendance d'après le web (sources citées par Wanderlog). Écartés : Cracco (note 3,7), Giacomo Arengario (4,1), Spontini (4,2),
  Antica Trattoria della Pesa (4,2), Terrazza Aperol (3,7), Casa degli Atellani / vigne de Léonard (fermée aux visites depuis 2023).
  Prix estimés (sites officiels bloqués ou muets) : Duomo (billetterie protégée, prix d'une source de juillet 2026), Prada, Ambrosienne
  (enfants), musée des sciences, San Siro, QC Termemilano (≈ 70 à 90 €), trains Trenord, et les restaurants sans carte en ligne.
  16 photos d'illustration (plats) ; Luini et Terrazza Gallia (hôtel Excelsior Gallia) en vraies photos.
- ✅ (08/11/2026) **Page guide de Dubrovnik** (`guides/DBV.json`), préparée en autonomie : 21 activités (remparts (40 € ; 15 € de 7 à 18 ans ;
  le Dubrovnik Pass 1 jour coûte aussi 40 € et ajoute musées et bus), Stradun, forteresse Lovrijenac (15 €, comprise avec les remparts),
  téléphérique du Srđ (30 € ; 8 € de 4 à 12 ans ; fermé de décembre à mars), île de Lokrum (30 € ; 5 € de 7 à 18 ans), palais du Recteur
  (15 €, billet 10 musées 20 €), monastère franciscain, musée de l'histoire rouge (10 €), visite Game of Thrones (25 €), kayak (35 €),
  plages de Banje et Sveti Jakov, Buža, vieux port et Porporela, Lapad, îles Élaphites, Cavtat (bus 4 € l'aller), Ston (murailles 5 €),
  Trsteno (8 €), Kotor et Mostar (excursions, carte d'identité valable)), 18 restaurants (note pondérée, C = 4,50, ~570 lieux lus via
  57 listes Wanderlog ; Michelin 2026 : 360 1 étoile, Taj Mahal Bib Gourmand, sélection Nautika, Proto, Stara Loza, Restaurant Dubrovnik,
  Marco Polo), 5 quartiers, pas de formalités (Union européenne), `ville` = Dubrovnik (pas de vol en ce moment, ligne d'été),
  `transport` = le bus. **Réseaux sociaux (Apify) non lancés** (crédit du mois épuisé) : badges tendance d'après le web (sources
  citées par Wanderlog). Écartés : War Photo Limited (pas de photo libre ; fermé de novembre à mars), Holy Burek (chaîne), Buffet
  Kamenice (3,9), Lokanda Peskarija (4,0), Lady Pi-Pi (4,3, doublon « vue »), monastère dominicain, trésor de la cathédrale et synagogue
  (prix incertains). Prix estimés : monastère franciscain (≈ 10 €), Élaphites, Kotor, Mostar, verre au Buža, et les restaurants sans carte
  en ligne (Barba, Peppino's, El Pulpo, Tabasco, Urban & Veggie, Kopun, Marco Polo, Proto, 360, Above 5). 12 photos d'illustration.

- ✅ (23/11/2026) **Réseaux sociaux (Apify) pour Milan, Stockholm et Édimbourg** (un lancement chacun, ≈ 0,60 $ ; TikTok, Instagram et YouTube
  ont répondu, Reddit a échoué) : badges « tendance » revus avec la règle des 2 réseaux. Milan : + parc Sempione, lac de Côme, Scala, Cène,
  château des Sforza, Pinacothèque de Brera ; − San Maurizio, villa Necchi, Luini, Marchesi, Ravioleria Sarpi, Trippa, Gloria, Langosteria,
  Terrazza Gallia. Stockholm : + Södermalm, Djurgården, hôtel de ville, archipel, palais royal, Moderna Museet, Skansen, Kungsträdgården,
  Gröna Lund, Pelikan, Nystekt Strömming, Lisa Elmqvist ; − Hellasgården, Hermans, Hantverket, Astoria, Gondolen. Édimbourg : + Scott Monument,
  Leith, Holyrood, fish and chips, Scran & Scallie ; − Arthur's Seat et Johnnie Walker (seulement sur YouTube), Bross Bagels, The Dome,
  Colonnades. Adresses très citées absentes des fiches, à regarder à la prochaine révision : All'Antico Vinaio (Milan) ; Bunzy, Spesso,
  Street Food Labs (Stockholm) ; Harkness Pies, Uplands Roast, The Palmerston, The Little Chartroom, The Milkman, Tipo, Dogstar (Édimbourg).
  Attention : le filtre « publicité » du comptage doit lire la légende, pas le champ `isSponsored` (présent dans toutes les vidéos TikTok).
- ✅ (30/11/2026) **Page guide de Palma de Majorque** (`guides/PMI.json`), préparée en autonomie : 27 activités (cathédrale 10 € (Tiqets 11 €, sans lien),
  terrasses 25 € de mars à novembre, fermée aux visites le dimanche ; Almudaina 8 € (gratuit mercredi et dimanche 15-18 h pour l'UE ; Tiqets 9,50 €, sans lien) ;
  Bellver 4 € (gratuit le dimanche, avant 14 ans) ; bains arabes (≈ 3 €) ; Sant Francesc (≈ 5 €) ; Es Baluard 8 € (vendredi au choix) ; fondation Miró 10 €
  (lien Tiqets, même prix) ; parc de la Mar ; vieille ville et patios ; Santa Catalina et Es Jonquet ; Portixol à vélo ; Illetas ; aquarium 30,50 € (lien Tiqets,
  même prix) ; voilier ≈ 95 € (outil Booking) ; match du RCD Mallorca (`club` = Mallorca, **descendu en 2e division**, `prix_match` 25 €) ; train de Sóller
  30 € A/R, 40 € avec le tramway (**fermé du 23/11/2026 au 01/02/2027**, dit dans la fiche) ; Valldemossa (chartreuse ≈ 12,50 €) ; Deià ; Sa Foradada ; Fornalutx ;
  Sa Calobra ; Formentor ; Pollença ; Alcúdia ; grottes du Drach 18,50 € en ligne (11,50 € de 3 à 12 ans) ; Caló des Moro ; Es Trenc), 18 restaurants (note pondérée,
  C = 4,385, ~645 restaurants lus via ~190 listes Wanderlog ; Michelin 2026 : Marc Fosh, DINS Santi Taura et Zaranda 1 étoile (Zaranda fermé de novembre à mars),
  La Vieja, Adrián Quetglas et La Bodeguilla sélection ; pas de Bib Gourmand dans Palma), 5 quartiers (vieille ville, Santa Catalina, Portixol, Illetas, Sóller),
  `ile` = true, pas de formalités (Union européenne). **Réseaux sociaux (Apify) lancés** (un lancement, 0,61 $ ; Reddit vide comme d'habitude) : tendance si 2 réseaux
  et au moins 5 citations (cathédrale, Almudaina, Bellver, parc de la Mar, Santa Catalina, Sóller, Valldemossa, Deià, Formentor, Sa Calobra, Alcúdia, Caló des Moro ;
  El Camino, La Rosa, marché de l'Olivar, La Bodeguilla). Écartés : Celler Sa Premsa (4,2), Ca n'Eduardo (4,2), Patrón Lunares (4,2), Aromata (4,2), Botànic (changement
  de chef en cours, prix inconnus), Bar Espanya (doublon tapas avec La Rosa). Prix estimés : bains arabes, Sant Francesc, chartreuse, voilier, match, et les restaurants
  sans carte en ligne. 16 photos de restaurants d'illustration (vraies : Ca'n Joan de s'Aigo, marché de l'Olivar). Photo de Bellver sous licence GPL (libre).

- ✅ (01/12/2026) **Page guide de Biarritz** (`guides/BIQ.json`), préparée en autonomie : 26 activités (Rocher de la Vierge, phare 5 € (3 € de 4 à 11 ans),
  Grande Plage, Côte des Basques, Port des Pêcheurs, Port-Vieux et villa Belza, aquarium 17 € (billet commun avec la Cité de l'Océan 28 €), Cité de l'Océan 15 €
  (fermée en janvier), cours de surf ≈ 50 €, Asiatica 10 €, musée historique 8 €, cesta punta au Jaï Alaï 17 € (surtout l'été), match du Biarritz Olympique
  (`club`, Pro D2), Aviron Bayonnais (Top 14, sans `club` : ses matchs manquent dans `matchs/BIQ.json`, Jean-Dauger n'est pas couvert par la source de secours),
  sentier du littoral Bidart–Guéthary, Anglet, Bayonne, musée basque 11 € (gratuit avant 26 ans), Saint-Jean-de-Luz, train de la Rhune 26 € (fermé du 2/11 au 27/03),
  Espelette, Ainhoa, grottes de Sare 10 €, villa Arnaga 10 € (fermée l'hiver), Abbadia 11,50 €, Saint-Sébastien), 18 restaurants (note pondérée, C = 4,354,
  ~200 restaurants lus via 48 listes Wanderlog ; Michelin 2026 : L'Impertinent et La Table d'Aurélien Largeau 1 étoile, Léonie et Ahpé Bib Gourmand ; Marius,
  La Rotonde, Frenchie, Dialogues sélection), 6 quartiers (centre, Port-Vieux, Côte des Basques, Miramar, Anglet, Bayonne), `transport` = le bus, pas de formalités.
  **Réseaux sociaux (Apify) lancés** (crédit renouvelé, un lancement, 0,53 $ ; Reddit vide) : tendance si 2 réseaux et au moins 3-4 citations (Rocher, phare,
  Grande Plage, Côte des Basques, Port des Pêcheurs, aquarium, surf, Guéthary, Bayonne, Saint-Sébastien ; Etxola Bibi, Belloteka, Contrebandiers, Chéri Bibi,
  Plancha d'Ilbarritz). Écartés : Bar Jean (3,9, pourtant très cité), Chez Albert (4,2), Le Surfing (4,1), Miremont (3,9), Les Rosiers (fermé début 2026),
  Maison Pariès (boutique sans salle). Prix estimés : surf, cesta punta, matchs, et les restaurants sans carte en ligne. 16 photos de restaurants d'illustration
  (vraies : Hôtel du Palais pour La Rotonde, hôtel Regina pour Frenchie) ; Cité de l'Océan en photo d'illustration (bâtiment de Steven Holl, 2011 : pas de liberté
  de panorama en France).

- ✅ (30/11/2026) **Page guide de Valence** (`guides/VLC.json`), préparée en autonomie : 27 activités (cathédrale 12 € (6 € de 8 à 17 ans) et tour du Micalet 2 € ;
  Lonja 2 €, Torres de Serranos 2 €, Almoina 2 €, musée des Fallas 2 € (musées municipaux : gratuits le dimanche et avant 16 ans) ; San Nicolás 16 € en ligne (18 € au
  guichet, fermée le lundi) ; palais de Dos Aguas 3 € ; centre d'art Hortensia Herrero 12 € (ouvert fin 2023) ; Beaux-Arts gratuit ; IVAM 5 € ; Centre del Carme gratuit ;
  Cité des arts (balade gratuite, musée des sciences 8,90 €) ; Oceanogràfic 37 à 43 € en ligne selon la date (lien Tiqets, même prix) ; Bioparc dès 29,50 € (lien Tiqets,
  même prix ; enfant à 1 € jusqu'au 06/01/2027) ; jardin du Turia ; Carmen ; Ruzafa ; Cabanyal ; Malvarrosa ; Saler ; Albufera (barque ≈ 6 €) ; match du Valencia CF
  (`club` = Valencia CF) et du Valencia Basket au Roig Arena (`club` = Valencia Basket) ; Sagonte (gratuit) ; Xàtiva 6 €), 18 restaurants (note pondérée, C = 4,381,
  ~820 restaurants lus via 91 listes Wanderlog ; Michelin 2026 : Ricard Camarena 2 étoiles, La Salita, Kaido et Fierro 1 étoile, 2 Estaciones Bib Gourmand ; Flores Raras
  (2 étoiles) écarté pour ne pas avoir deux grandes tables du même genre), 5 quartiers (Ciutat Vella, Ruzafa, Eixample, bord de mer, Cité des arts), pas de formalités
  (Union européenne). **Réseaux sociaux (Apify) lancés** (un lancement, 0,48 $ ; Reddit vide) : tendance si 2 réseaux et au moins 5 citations (cathédrale, Micalet, Lonja,
  San Nicolás, Serranos, Cité des arts, Oceanogràfic, Turia, Carmen, Ruzafa, Cabanyal, Malvarrosa, Albufera, Bioparc ; Casa Carmela, Voltereta). Écartés : La Pepica (3,9),
  Horchatería de Santa Catalina (4,2, remplacée par Daniel), La Pilareta (4,0), Bodega La Pascuala (4,2), La Más Bonita (4,1), marché central et marché de Colón (halles :
  rôle des restaurants, via Central Bar et Daniel). Prix estimés : barque de l'Albufera, matchs, location de vélo, et les restaurants sans carte en ligne.

- ✅ (23/11/2026) **Page guide de Málaga** (`guides/AGP.json`), préparée en autonomie : 26 activités (Alcazaba 7 € et Gibralfaro 7 €, billet
  commun 10 € (nouvelle grille), gratuits le dimanche dès 14 h et avant 6 ans ; cathédrale 10 € (toits suspendus pour travaux) ; musée Picasso 13 €
  (gratuit avant 17 ans) ; maison natale 3 € ; Pompidou 9 € (fermé le mardi) ; Thyssen 12 € (fermé le lundi) ; musée de Málaga gratuit pour
  les Européens ; théâtre romain ; calle Larios ; Muelle Uno ; Malagueta ; Pedregalejo ; jardin de La Concepción 5,20 € ; Soho ; musée de
  l'Automobile (≈ 10 €) ; hammam Al Ándalus (≈ 45 €) ; toit-terrasse de l'AC Palacio ; flamenco au tablao Alegría (29 €) ; catamaran (14 €) ;
  match du Málaga CF (`club`, remonté en Liga) ; Caminito del Rey 10 € (+ navette 2,50 €) ; Nerja (grotte 16 € en ligne) ; Frigiliana ; Ronda
  (excursion ≈ 32 €) ; El Torcal), 18 restaurants (note pondérée, C = 4,40, ~530 restaurants lus via 86 listes Wanderlog ; Michelin 2026 :
  José Carlos García (installé dans l'ancien Café de París, menu 159,50 €), Kaleja, Blossom (140/190 €) et Palodú (115/135 €) 1 étoile, La Cosmo
  et Base9 Bib Gourmand, Ta-Kumi et Beluga sélection), 5 quartiers, pas de formalités (Union européenne), `transport` = le bus, `prix_match` 40 €.
  **Réseaux sociaux (Apify) lancés** (crédit renouvelé, un lancement ; Reddit vide) : badges tendance quand le lieu sort sur 2 réseaux (La Tranca,
  Casa Aranda, Casa de Guardia, Los Marangos, La Cosmo ; Alcazaba, Gibralfaro, Caminito, Nerja, Frigiliana, Muelle Uno, Larios, Soho, rooftop).
  Écartés : El Pimpi (note 4,1, pourtant très cité), El Tintero (4,2), Trocadero Casa de Botes (4,1), Antonio Martín (4,1), La Cosmopolita
  (fermée, remplacée par La Cosmo), Taberna Mitjana (fermée), La Taberna de Mike Palmer (Bib Gourmand mais hors de la ville, club hippique),
  Alhambra de Grenade (trop loin pour la journée ; une source signale la fermeture de l'Alcazaba de Grenade après un séisme en août 2026,
  non recoupée). Prix estimés : musée de l'Automobile, hammam, toit-terrasse, catamaran, Ronda, match, et les restaurants sans carte en ligne.
  16 photos de restaurants d'illustration (vraies photos : Casa de Guardia, Casa Aranda).

- ✅ (18/11/2026) **Page guide de Dakar** (`guides/DKR.json`), préparée en autonomie : 22 activités (Gorée : chaloupe 6 000 + 500 FCFA de taxe pour les
  étrangers, Maison des Esclaves 1 500 FCFA (fermée le lundi) ; Monument de la Renaissance 6 500 FCFA ; musée des Civilisations noires (fermé le lundi) ;
  musée Théodore-Monod ; le Plateau à pied ; marché Kermel ; marché HLM (wax, tailleurs) ; retour des pirogues à Soumbédioune ; corniche Ouest au coucher
  du soleil ; phare des Mamelles ; mosquée de la Divinité ; pointe des Almadies ; île de Ngor (pirogue ≈ 1 000 FCFA) ; cours de surf (≈ 25 €) ; îles de la
  Madeleine (1 000 + 4 000 FCFA + guide) ; lac Rose (avertissement : couleur revenue par épisodes depuis 2022, récolte du sel reprise en juillet 2026) ;
  réserve de Bandia (12 000 / 7 000 FCFA + guide) ; combat de lutte à l'Arène nationale ; Village des Arts ; soirée mbalax au Just 4 U ; plage de Yoff),
  18 restaurants (Chez Fatou, Le Bideew, Casa Teranga, Le Bazoff, Melo, Le Djoloff ; La Cabane du Pêcheur, Terrasse Farid, Le Ngor Timiss, YouYou au BOMA,
  Yoka Lounge, Le Cabanon ; Le Lagon 1, La Fourchette, La Terrasse du Terrou-Bi, Alkimia, La Parrilla, Beluga), 5 quartiers, `transport` = le taxi,
  formalités Sénégal (passeport valable 6 mois, pas de visa, fièvre jaune recommandée, paludisme). Pas de Michelin ni de palmarès : aucun badge `recompense`.
  Notes : ~350 lieux Wanderlog + Google Maps, C = 4,09, garde-fou abaissé à ~4,0 (notes dakaroises plus basses). Écartés : Chez Loutcha (3,9, pourtant très
  cité), La Calebasse (fermée définitivement), Noflaye Beach (doublon de Chez Fatou), Le Kermel (doublon de genre avec Le Cabanon), Accrobaobab (prix adulte
  introuvable), maison Senghor (pas de photo libre). Prix des restaurants : prix moyens de SénéGuide ; estimés : musées, lutte, Just 4 U, surf, lac Rose.
  **Apify non lancé** (plafond mensuel atteint) : badges tendance d'après le web. Photos : 16 restaurants d'illustration (vraies photos : Le Lagon 1,
  Institut français) ; 2 activités d'illustration (wax, lutte à Thiès). À surveiller : liberté de panorama au Sénégal pour le Monument de la Renaissance
  et le musée des Civilisations noires (œuvres récentes) si le site devient commercial.
- ✅ (18/11/2026) **Page guide de Fès** (`guides/FEZ.json`), préparée en autonomie : 24 activités (médina de Fès el-Bali avec guide officiel ≈ 300-400 DH,
  Bab Boujloud, tanneries Chouara (terrasses, pourboire), médersas Bou Inania, al-Attarine et Cherratine (≈ 20-30 DH), Quaraouiyine (vue des portes),
  place Seffarine, musée Nejjarine 20 DH, Dar Batha 60 DH (rouvert en 2025, fermé le mardi), palais Glaoui (≈ 25-50 DH au gardien), portes du Palais royal,
  Mellah et synagogue Ibn Danan, Jnan Sbil, tombeaux mérinides, Borj Sud, hammam, atelier de zellige à Aïn Nokbi (Art d'Argile), match du MAS (`club` « MAS Fès »,
  `prix_match` 5), bains de Moulay Yacoub 25 DH, Volubilis 100 DH (tarif officiel du ministère, enfants 7-13 ans 50 DH), Meknès, Ifrane et singes d'Azrou,
  Chefchaouen), 18 restaurants (Café Clock, Dar Hammad, Fondouk Bazaar, Veggie Pause, Cinema Café, bissara de Chez Adil ; Darori, La Cave, Dar Hatim,
  Bistro Laaroussa, Dar Roumana (menus 300-400 DH + 10 %), Dar Tajine ; Gayza au Riad Fès (carte lue sur riadfes.com, menu signature 780 DH), La Maison Bleue,
  Eden au Palais Amani, Amaraz à l'hôtel Sahrai, Le Karawan, MB), 5 quartiers, `transport` = le petit taxi, formalités Maroc (passeport). Pas de Michelin
  restaurants ni de MENA's 50 Best à Fès : badge `recompense` seulement pour les tables de riads distingués par une Clé Michelin 2026 (Riad Fès, Laaroussa,
  Karawan). Notes : 191 restaurants Wanderlog, C = 4,34. Écartés : Nur (note Google 3,2), The Ruined Garden (4,2), L'Amandier du Palais Faraj (4,1),
  Mezzanine (4,0), Fez Café du Jardin des Biehn (4,2), Borj Nord (ouverture du musée non confirmée). Prix estimés : la plupart des restaurants (cartes non
  publiées), médersas et musées (pas de grille officielle en ligne), billets du MAS. **Apify non lancé** (plafond mensuel atteint) : badges tendance d'après
  le web. 17 photos de restaurants d'illustration (seul Dar Roumana a une vraie photo libre).
- ✅ (17/11/2026) **Page guide de Nice** (`guides/NCE.json`), préparée en autonomie : 25 activités (promenade des Anglais, colline du Château
  (ascenseur gratuit), Vieux-Nice, cours Saleya, place Masséna et Promenade du Paillon, musée Matisse 10 €, musée Chagall 12 € pendant l'exposition
  « Chagall Couture » jusqu'au 18/01/2027 (10 € sinon), monastère de Cimiez, cathédrale russe (accès libre, visite guidée 10 €), palais Lascaris 5 €,
  villa Masséna 10 € (musées municipaux gratuits < 18 ans, fermés le mardi, pass 4 jours 15 €), Sainte-Réparate, port Lympia, Coco Beach, plages,
  mont Boron, match de l'OGC Nice (`club`, `prix_match` 25, estimation), Villefranche, villa Ephrussi 18 €, sentier du cap Ferrat, Èze et jardin
  exotique 10 €, Monaco et Musée océanographique 22,50 €, Saint-Paul-de-Vence, Grasse et Fragonard (visite gratuite), soirée rue Bonaparte),
  18 restaurants (Chez Pipo, Fenocchio (fermé de mi-novembre à mi-février environ), Les Amoureux, Café Fino, Chez Acchiardo, La Femme du Boulanger ;
  La Merenda et Bistrot d'Antoine (Bib Gourmand), Peixes, Onakaya, La Rotonde (sélection Michelin), Lavomatique ; Flaveur (2 étoiles 2026), JAN,
  Le Chantecler, Les Agitateurs (1 étoile), La Réserve de Nice (sélection), Le Plongeoir (fermé l'hiver, réouverture le 11/03/2027)), 5 quartiers
  (Vieux-Nice, promenade des Anglais, Port, Jean-Médecin, Cimiez), `transport` = le tramway. Pas de formalités. Notes : 566 restaurants Wanderlog,
  C = 4,33. Écartés : MAMAC (fermé pour travaux 2024-2028), Castel Plage (fermé l'hiver), Chez René Socca (4,1), Lou Pilha Leva (4,0), Le Safari (4,1),
  Zendoner (avis en masse douteux), petit train et croisière Trans Côte d'Azur (pas de photo libre). Prix estimés : JAN (menu non publié), billets de
  l'OGC Nice, restaurants hors étoilés. **Apify non lancé** (plafond mensuel atteint) : badges tendance d'après le web et les sources Wanderlog.
  Photos de restaurants d'illustration sauf Le Plongeoir, Le Chantecler et La Rotonde (façade du Negresco).
- ✅ (17/11/2026) **Page guide de Naples** (`guides/NAP.json`), préparée en autonomie : 28 activités (Spaccanapoli et San Gregorio Armeno, chapelle
  Sansevero 12 €, MANN 20 €, Naples souterraine ≈ 15 €, cathédrale et chapelle de San Gennaro, cloître de Santa Chiara 7 €, Plebiscito et galerie
  Umberto Ier, Palais royal 15 €, Castel Nuovo 10 €, visite du San Carlo ≈ 9 €, galerie des Bourbons 15 €, Castel dell'Ovo, Sant'Elmo 5 € + San Martino
  6 €, fresque de Maradona, Capodimonte 15 €, catacombes de San Gennaro 11 €, cimetière des Fontanelle 6 € (rouvert en avril 2026), station Toledo,
  match du Napoli (club « SSC Napoli », `prix_match` 50), Gaiola et Marechiaro, soirée à Chiaia, excursions Pompéi 20 € (Express) / 25 € (Pompeii+),
  Herculanum 16 €, Vésuve ≈ 12 €, Capri, Procida, côte amalfitaine, Caserte 18 €), 18 restaurants (da Michele, La Masardona, Attanasio, Tandem,
  Nennella, PUOK ; 50 Kalò, Locanda Gesù Vecchio (Bib Gourmand), 'A Figlia d''o Marenaro, Mimì alla Ferrovia, Di Martino Pasta Bar, Osteria della
  Mattonella ; George (2 étoiles), ARIA, Veritas et Alain Ducasse Napoli (1 étoile), Palazzo Petrucci, Caruso Roof Garden), 5 quartiers (centre
  historique, Toledo-Quartiers espagnols, Santa Lucia, Chiaia, Vomero), `transport_loin` = train ou bateau. Pas de formalités (Union européenne).
  Notes : 430 restaurants Wanderlog, C = 4,36. Écartés : Concettina ai Tre Santi (3,9), Di Matteo (4,2), Gambrinus (4,0), Da Dora (4,2), Rosiello
  (4,1), Zi Teresa (4,0), Sorbillo Lievito Madre al Mare (3,8), Il Comandante (fermé, remplacé par Alain Ducasse), champs Phlégréens (fermetures
  liées au bradyséisme). Prix estimés : Naples souterraine (site injoignable), visite du San Carlo, Vésuve (frais de vente compris), bateaux, billets
  du Napoli, la plupart des restaurants hors étoilés. **Apify refusé** (17/11/2026 : le jeton marche de nouveau mais plafond mensuel de 19 $ atteint,
  0 $ dépensé) : badges tendance d'après le web. 17 photos d'illustration (plats, rues voisines).
- ✅ (17/11/2026) **Page guide de Las Palmas et de Gran Canaria** (`guides/LPA.json`, `"ile": true`), préparée en autonomie : 29 activités (Las Canteras,
  Vegueta et Triana, cathédrale Santa Ana 8 €, Casa de Colón ≈ 4 €, Museo Canario 6 €, CAAM gratuit, Poema del Mar 29 €, jardin canarien gratuit, Castillo de
  la Luz 2 €, Bandama, cours de surf ≈ 40 €, match de l'UD Las Palmas, basket du Gran Canaria, Arucas et rhumerie Arehucas 10 €, Teror, Cueva Pintada 6 €,
  Agaete, Roque Nublo (réservation gratuite obligatoire de 9 h à 17 h depuis février 2025, navette depuis Cruz de los Llanos), Pico de las Nieves, Tejeda,
  Guayadeque, dunes de Maspalomas, Palmitos Park 39 €, Aqualand 41 €, Puerto de Mogán, sous-marin ≈ 38 €, Amadores, Tamadaba, Azulejos de Veneguera),
  18 restaurants (Mercado del Puerto, Tasca Galileo, Tagoror, Dulcería Nublo, Organic Jungle, Bululú ; El Senador, Casa Brito, El Equilibrista 33 (Bib
  Gourmand), Fuji (premier japonais d'Espagne, 1967), Canario de Oro, Casito Mediterráneo ; Poemas, Los Guayres et Tabaiba (étoilés), Casa Romántica,
  Rías Bajas, Deliciosamarta), 5 secteurs où dormir (Las Canteras, Vegueta-Triana, Maspalomas-Playa del Inglés, Mogán-Amadores-Puerto Rico, Tejeda).
  Pas d'encadré formalités (Union européenne). Notes Google : 198 listes Wanderlog (~2 000 lieux, note moyenne pondérée 4,33). Écartés : Casa Montesdeoca
  (nom repris par un autre restaurant, doute sur l'adresse), Cofradía de Arguineguín (4,2), La Marinera (4,0), Las Nasas (3,1), Muxgo (étoilé mais sans avis
  lisibles, même hôtel que Poemas). Prix estimés : Casa de Colón (site du Cabildo inaccessible), navette du Roque Nublo, cours de surf, sous-marin, matchs
  et la plupart des restaurants hors étoilés (cartes non publiées). Tendances Apify non lancées (jeton à renouveler) : badges tendance d'après les guides.
- ✅ (16/11/2026) **Page guide d'Héraklion et de la Crète** (`guides/HER.json`, `"ile": true`, champ `ville` : pas de vol en ce moment), préparée en
  autonomie : 30 activités (Knossos 20 €, musée archéologique 20 €, forteresse de Koules 10 €, vieille ville, remparts et tombe de Kazantzakis,
  musée historique 8 €, muséum d'histoire naturelle 12 €, CretAquarium, Agia Pelagia, Archanes et la route des vins, voilier vers Dia, Acqua Plus
  30 €, match de l'OFI, Phaistos 15 €, Matala, plateau du Lassithi et grotte de Zeus 15 €, Spinalonga 20 € + bateau, Agios Nikolaos, palais de
  Malia 10 €, plage de Voulisma, Réthymnon, Arkadi, Preveli, lac de Kournas, La Canée, Balos (croisière 36 à 45 €), Elafonissi, gorges de Samaria
  10 €, journée à Santorin, soirée à Héraklion), 18 restaurants (Phyllosophies, Chagiati, Karnagio, Ippokampos, atelier Hatziparaschos, Vegera ;
  Peskesi, Merastri, Hasika, Tamam, Ferryman, Ntounias ; The Walls, Kouzeineri, Mákris Elounda, Avli, Scala, AlmyVita), 5 secteurs où dormir
  (Héraklion, Hersonissos-Malia, Agios Nikolaos-Elounda, Réthymnon, La Canée). Pas d'encadré formalités (Union européenne). Récompenses : pas de
  guide Michelin en Crète, on cite les palmarès grecs (FNL Best Restaurant Awards 2026, Toques d'or d'Athinorama). Écartés : Old Mill (note 3,7),
  Salis (4,4), Saradari (4,3), Thalassino Ageri (fermé), île de Chrissi (accès restreint), Vai (2 h 45 de route). Prix estimés : CretAquarium,
  Arkadi, Fortezza, voilier vers Dia, Santorin, dégustations (sites sans tarif lisible). Distances indiquées dans chaque fiche : l'ouest (La Canée,
  Balos, Elafonissi, Samaria) est à 2 h et plus d'Héraklion. Tendances Apify non lancées (jeton à renouveler) : badges tendance d'après les guides.
- ✅ (16/11/2026) **Page guide d'Oslo** (`guides/OSL.json`), préparée en autonomie : 29 activités (Opéra et son toit, MUNCH 220 NOK, Musée
  national 220 NOK, parc Vigeland, forteresse d'Akershus, Fram et Kon-Tiki 180 NOK, Folkemuseum 200 NOK, Holmenkollen 200 NOK, palais royal et
  relève de 13 h 30, hôtel de ville, Centre Nobel (moitié prix jusqu'au 12/12), Aker Brygge, Astrup Fearnley, croisière électrique Brim 690 NOK
  (587 en hiver), ferry pour Hovedøya au prix d'un ticket, sauna flottant Oslo Badstuforening 260 NOK, Grünerløkka, Akerselva, Damstredet,
  Ekebergparken, bibliothèque Deichman, jardin botanique, Sognsvann, luge de Korketrekkeren, bain de Sørenga, musée de la technique, musée
  d'histoire, match de Vålerenga), 18 restaurants (Haralds Vaffel, Syverkiosken, Tim Wendelboe, Illegal Burger, Mathallen, Mamma Pizza ; Fiskeriet,
  Den Glade Gris, Elias, The Salmon, Arakataka, Engebret Café ; Maaemo 3 étoiles, Statholdergaarden, Hot Shop, Sabi Omakase, Theatercaféen,
  Sjømagasinet), 5 quartiers. 1 € ≈ 10,57 NOK. Formalités : carte d'identité (Schengen) + conseil Oslo Pass. Écartés : musée des bateaux vikings
  (fermé jusqu'en 2027), SALT (fermé), Kontrast (pas de photo libre, et doublon avec Maaemo), Kaffistova et Dovrehallen (notes ≤ 4,0), Lorry et
  Schrøder (4,2). Prix estimés : Sjømagasinet, The Salmon, Fiskeriet, Elias (cartes non publiées en ligne). Tendances Apify non lancées (jeton à
  renouveler) : badges d'après les listes Wanderlog (98 listes, ~700 restaurants, moyenne pondérée 4,31) et la presse.
- ✅ (16/11/2026) **Page guide de Strasbourg** (`guides/SXB.json`), préparée en autonomie : 30 activités (cathédrale et horloge astronomique 4 €,
  plateforme 10 €/6 €, Petite France, Ponts Couverts et barrage Vauban, bateau Batorama 16,20 €, Grande Île, palais Rohan, musées de la Ville
  à 9 € — Œuvre Notre-Dame, MAMCS, Historique, Tomi Ungerer, Zoologique —, Neustadt, Orangerie, Parlement européen (gratuit, pièce d'identité),
  jardin des Deux Rives et passerelle vers Kehl, marché de Noël du 27/11 au 24/12/2026, cave des Hospices, Le Vaisseau 12 €, Bains municipaux,
  Saint-Thomas, vélo Vélhop 7 €, château Vodou 14 €, place du Marché-Gayot, matchs du Racing (club « RC Strasbourg ») et de la SIG (club
  « SIG Strasbourg »), excursions Colmar, Haut-Kœnigsbourg 12 €, Obernai, Europa-Park 67 à 76 €), 18 restaurants (La Fignette, Le Meteor,
  Tonton Gâteau, Houmous & Co, Vélicious Burger, East Canteen ; Chez Yvonne, La Corde à Linge, La Cloche à Fromage, Le Banquet des Sophistes,
  Blue Flamingo, Le Grand Tigre ; Au Crocodile, 1741, Umami, de:ja, Buerehiesel, Les Haras), 5 quartiers, champ `transport` « le tram ».
  Notes : 427 restaurants Wanderlog, C = 4,28. Michelin 2026 : 1 étoile pour Au Crocodile, 1741, Umami, de:ja (et Les Funambules, Guillaume
  Scheer, non retenus) ; Bib Gourmand pour Chez Yvonne (et Au Pont Corbeau, Au Coin des Pucelles) ; Buerehiesel n'a plus d'étoile (sélection).
  Écartés : musée Alsacien (fermé pour travaux jusqu'au 1er juin 2028), planétarium (tarifs variables selon la séance), maison Kammerzell
  (note 4,2 ; citée dans la balade de la Grande Île), Au Pont Saint-Martin (3,6), Le Gruber (3,7), L'Ancienne Douane (3,9), S'Kaechele (fermé).
  Prix estimés : Bains municipaux (≈ 6 €, pas de grille officielle lisible), billets du Racing et de la SIG, trains pour Colmar, Sélestat et
  Obernai, Unterlinden, et les restaurants Meteor, Tonton Gâteau, Vélicious, East Canteen, Corde à Linge, Grand Tigre ; Au Crocodile, 1741 et
  de:ja d'après Gault&Millau. Pas de lien Tiqets (site illisible d'ici, et les billets officiels sont bon marché). Tendances Apify non
  lancées (jeton à renouveler) : badges « tendance » d'après les sources citées par Wanderlog. 14 photos d'illustration pour les restaurants.
- ✅ (15/11/2026) **Page guide d'Antalya** (`guides/AYT.json`), préparée en autonomie ; ville sans vol en ce moment (champ `ville`) : 26 activités
  (Kaleiçi, porte d'Hadrien, vieux port et balade en bateau ≈ 10 €, minaret cannelé, tour Hıdırlık, plages de Konyaaltı et de Lara, cascades de
  Düden — basse gratuite, haute ≈ 2 € —, aquarium ≈ 44 €, Pergé 11 €, Aspendos 15 €, Termessos ≈ 5 €, Kurşunlu ≈ 2 €, Sidé, Phaselis 10 €,
  Olympos 10 €, flammes de Yanartaş ≈ 2 €, téléphérique du Tahtalı ≈ 55 €, rafting de Köprülü, canyon de Tazı, The Land of Legends ≈ 50 €,
  Suluada, Kekova et Myra, Pamukkale, match d'Antalyaspor), 18 restaurants (Piyazcı Sami depuis 1933, Can Can Pide, Paşa Bey Kebap, Çıtır Balık,
  Milklaç, Rokka ; Ayar Meyhanesi, İşliyen Balık Evi, Çömlekçi, Luna Garden, Sıralı Kebap, Pastorale ; Seraser, Vanilla, Terrace Steak House,
  Sauvignon, Fatma Sultan, Kalamar Balık), 5 quartiers (Kaleiçi, Işıklar, Konyaaltı, Lara, centre), 2 liens Tiqets (aquarium, Land of Legends).
  1 € ≈ 55,7 livres. Prix officiels : sites antiques sur muze.gov.tr (en euros), parcs naturels = tarif 2026 du ministère (95 livres).
  Formalités Turquie (carte d'identité valable 150 jours). Notes : ~430 restaurants Wanderlog, C = 4,31. Pas de guide Michelin à Antalya :
  aucun badge « récompense ». Écartés : musée d'Antalya (démoli, nouveau bâtiment en construction), téléphérique de Tünektepe (fermé depuis
  l'accident de 2024), théâtre de Sidé (en restauration), 7 Mehmet (4,1), Topçu Kebap et Piyazcı Ahmet (4,2), Börekçi Tevfik (3,9, fermé),
  Castle Café (4,1), Arma (fermé). Prix estimés (pas de tarif officiel lisible) : balade en bateau, téléphérique du Tahtalı, rafting, canyon
  de Tazı, Suluada, Kekova, Pamukkale, billets d'Antalyaspor (`prix_match` 5), et les restaurants sauf Seraser et Vanilla (cartes en ligne).
  Tendances Apify non lancées (jeton à renouveler) : badges « tendance » d'après les sources citées par Wanderlog (Düden, Tazı, Suluada,
  Luna Garden, Sıralı Kebap, Milklaç).
- ✅ (15/11/2026) **Page guide de Stockholm** (`guides/STO.json`), préparée en autonomie ; ville sans vol en ce moment (champ `ville`) : 28 activités
  (musée Vasa 195/240 SEK, Skansen, Gamla Stan, palais royal, hôtel de ville — tour fermée jusqu'en 2029 —, ABBA, Fotografiska, Nobel, Moderna,
  Nationalmuseum, musée d'Histoire, Junibacken, Drottningholm, croisière dans l'archipel, Vaxholm avec un simple ticket de métro, Fjäderholmarna,
  métro-galerie d'art, Monteliusvägen, sauna de Hellasgården, SkyView, Gröna Lund, patinoire de Kungsträdgården, match de Hammarby), 18 restaurants
  (Lillebrors, Vete-Katten, Nystekt Strömming, Kajsas Fisk, Hermans, Günters ; Pelikan, Aifur, Lisa Elmqvist, Hantverket, Brasserie Astoria,
  Omnipollos Hatt ; Frantzén 3 étoiles, Ekstedt, Operakällaren, Den Gyldene Freden, Gondolen, Lilla Ego), 5 quartiers. 1 € ≈ 11,1 SEK.
  Écartés : bibliothèque municipale (fermée jusqu'en 2028), Centralbadet (travaux toute l'année 2026), visite des toits (pas de saison à Stockholm),
  Meatballs for the People et Tak (notes Google 4,2). Pas de formalités (Union européenne). Tendances Apify non lancées (jeton à renouveler) :
  badges « tendance » posés d'après les listes Wanderlog et la presse.
- ✅ (15/11/2026) **Page guide d'Alicante** (`guides/ALC.json`), préparée en autonomie ; ville sans vol en ce moment (champ `ville`) : 30 activités
  (château de Santa Bárbara gratuit, ascenseur 2,70 € ; Explanada ; Santa Cruz ; plages du Postiguet et de San Juan ; bateau pour Tabarca 24 € A/R
  (Kontiki) ; MARQ 5 € (3 € le dimanche) ; MACA, MUBAG et musée The Ocean Race gratuits ; co-cathédrale 8 € ; basilique Santa María 6 € ; Lucentum 3 € ;
  abris de la guerre civile 4,95 € ; château de San Fernando ; criques du cap de las Huertas ; rue des Champignons ; El Barrio ; Hogueras (20-24 juin) ;
  excursions : Elche (palmeraie, match de Liga `club` Elche, `prix_match` 40 €), Guadalest, Fuentes del Algar 5 €, Altea, Villajoyosa, Canelobre,
  Calp, Benidorm, lagune rose de Torrevieja). 18 restaurants (note pondérée, C = 4,33, ~540 restaurants via ~100 listes Wanderlog ; **Michelin 2026** :
  Baeza & Rufete 1 étoile, Tábula Rasa Bib Gourmand, sélection Nou Manolín, Manero, Monastrell, La Ereta, Piripi, Espacio Montoro, El Portal).
  Écartés : La Taberna del Gourmet et El Buen Comer (doublon de genre / note 4,2), Dársena (4,1), César Anca (4,2), Alba (Bib Gourmand, adresse et
  notes non recoupées). 5 quartiers. Pas de formalités (Union européenne). Liens Tiqets non cherchés (presque tout est gratuit ou vendu sur place). **Apify non lancé** (jeton à renouveler) : badges
  tendance d'après le web et les listes Wanderlog. Musée des Fogueres fermé jusqu'à nouvel ordre (pluies d'octobre 2026) : non proposé, signalé dans
  la fiche Hogueras. Prix estimés : catamaran, Canelobre (site illisible), Huerto del Cura, Guadalest, Algar hors saison, match d'Elche, tarifs
  enfants des églises, et les restaurants sans carte en ligne (seuls Tábula Rasa 49-52 € et Baeza & Rufete 95-165 € sont relevés).
- ✅ (15/11/2026) **Page guide de Marseille** (`guides/MRS.json`), préparée en autonomie : 28 activités (Notre-Dame-de-la-Garde, Vieux-Port et ombrière,
  Mucem 11 € (gratuit < 18 ans, fermé le mardi), Panier, Vieille Charité (collections gratuites), La Major, château d'If 7 € + bateau 17,70 € (26 € If + Frioul,
  grille RTM du 01/11/2026), Frioul, croisière dans les calanques ≈ 26-38 € (prix officiel illisible, estimation), Sugiton (réservation gratuite l'été, J-3),
  Sormiou-Morgiou, Cassis et En-Vau, vallon des Auffes, Corniche et Malmousque, Les Goudes, palais Longchamp (musée des Beaux-Arts fermé jusqu'à nouvel ordre),
  Cosquer 19 €, Saint-Victor, Cours Julien, match de l'OM (`club`, `prix_match` 35 €), visite du Vélodrome dès 16 €, Cité radieuse, plages des Catalans et du
  Prado, petit train 11 €, kayak ≈ 45 €, L'Estaque, Citadelle (fort Saint-Nicolas, visites guidées 12 €), Friche la Belle de Mai). 2 liens Tiqets (Mucem,
  entrée du château d'If : même prix qu'en direct ; Cosquer et Vélodrome plus chers chez Tiqets, pas de lien). 18 restaurants (note pondérée, C = 4,34,
  ~780 restaurants via 79 listes Wanderlog ; **Michelin 2026** : Le Petit Nice et AM 3 étoiles, Une Table au Sud et Belle de Mars 1 étoile, sélection
  Michel, Peron, Sépia, La Mercerie, Les Bords de Mer). Écartés : Chez Fonfon (4,2), Le Miramar (3,8), Chez Jeannot (3,9), Le Môle Passédat (fermé
  définitivement), L'Épuisette (fermée). 5 quartiers. Pas de formalités. **Apify non lancé** (15/11 : jeton toujours refusé, 401, 0 $) : badges tendance
  d'après le web et les sources Wanderlog. Prix estimés : croisières, kayak, la plupart des restaurants sans carte en ligne. 18 photos de restaurants
  d'illustration.
- ✅ (14/11/2026) **Page guide de Funchal (Madère)** (`guides/FNC.json`), préparée en autonomie : 27 activités (téléphérique du Monte 22 € A/R,
  descente en panier d'osier 30 € seul / 40 € à deux, jardin Monte Palace 18 €, jardin botanique 10 € (12,50 € en 2027), vieille ville et portes
  peintes, cathédrale, cave Blandy's 23 €, musée CR7 5 €, Cabo Girão 5 €, Câmara de Lobos, lever du soleil au Pico do Arieiro, PR1 Arieiro → Ruivo
  (rouvert en 2026, 10,50 €), levadas 25 Fontes/Risco, Caldeirão Verde, Balcões, pointe de São Lourenço (4,50 € par sentier, réservation
  obligatoire sur SIMplifica depuis 2026), Fanal, Porto Moniz 3 €, Seixal, Santana, Eira do Serrado, dauphins 52 €, Porto Santo dès 58,90 €,
  canyoning 65 €, match du Marítimo, Praia Formosa, feu d'artifice du Nouvel An). Tarifs officiels des sentiers et du jardin botanique : portaria
  n.º 48/2026 (PDF sur ifcn.madeira.gov.pt). Grottes de São Vicente écartées (fermées depuis 2020). 18 restaurants (note pondérée, C = 4,45,
  ~560 restaurants lus via 92 listes Wanderlog Funchal + Madère ; **Michelin 2026** : Il Gallo d'Oro 2 étoiles (rouvert début novembre 2026 après
  travaux), William et Desarma 1 étoile, Casal da Penha Bib Gourmand, sélection Ákua, Avista, Audax). 5 lieux (`ile: true`, voiture de location) :
  centre, Zona Velha, Lido, Caniço, Calheta. Pas de formalités (Union européenne), `prix_match` 20 €. **Apify non lancé** (jeton invalide depuis
  le 13/11) : badges tendance d'après le web. Prix estimés (pas de carte en ligne) : la plupart des restaurants, billets du Marítimo, piscines de
  Porto Moniz (3 €, presse de mars 2026). 14 photos de restaurants d'illustration.
- ✅ (13/11/2026) **Page guide de Malte** (`guides/MLA.json`), préparée en autonomie : 29 activités (La Valette, jardins Upper Barrakka et canon de midi
  (batterie 3 €), co-cathédrale Saint-Jean (15 €, Caravage), palais des Grands Maîtres (12 €), fort Saint-Elme (10 €), Lascaris War Rooms (20 €),
  Trois Cités en dgħajsa, fort Saint-Ange (10 €), croisière dans le Grand Port (≈ 20 €), Mdina, catacombes Saint-Paul (6 €), hypogée de Ħal Saflieni
  (35 €, 80 visiteurs par jour, à réserver 2-3 mois avant), Ħaġar Qim et Mnajdra (10 €), grotte Bleue (≈ 10 €), Marsaxlokk, St Peter's Pool, Lagon Bleu
  de Comino (pass gratuit obligatoire de mai à octobre, 4 000 personnes par créneau), Gozo et citadelle (ferry 4,65 €), Dwejra, Ramla, Ġgantija (10 €),
  Golden Bay, Popeye Village (15-16 € l'hiver, 25 € l'été), Dingli, Mosta (≈ 5 €), Sliema et Saint-Julien, Paceville, plongée, festa). Prix Heritage Malta
  lus sur heritagemalta.mt. 18 restaurants (note pondérée, C = 4,45, ~1 600 lieux lus via ~150 listes Wanderlog ; **Michelin 2026** : ION Harbour
  2 étoiles, Noni, De Mondion, Rosamì 1 étoile, Rubino et Grain Street Bib Gourmand, sélection AKI, Tmun, Le Majoliche, Caviar & Bull, Tartarun),
  5 lieux (`ile: true`, `transport` = le bus), pas de formalités (Union européenne), `prix_match` 7 €. **Apify refusé** : le jeton `APIFY_TOKEN`
  est rejeté (« User was not found or authentication token is not valid », 0 $ dépensé) → à renouveler par le propriétaire dans les secrets GitHub ;
  badges tendance d'après le web. Écartés : Fernandõ (1 étoile, fermé pour déménagement), Coogi's (notes très nombreuses, sans doute réclamées),
  Caffe Cordina (4,1), Gululu (4,1), Ta' Kris (4,4 mais score sous la moyenne). Prix estimés : Noni, Rosamì (≈ 180-220 €, une seule source), De Mondion,
  AKI, Grain Street, Tmun, Le Majoliche, Nenu, Sotto, Forty Fishes, Balance Bowl, grotte Bleue, ferry de Comino. 16 photos de restaurants d'illustration.
- ✅ (10/11/2026) **Page guide de Faro** (`guides/FAO.json`), préparée en autonomie : 24 activités sur tout l'Algarve (vieille ville,
  cathédrale et sa tour (≈ 5 €), chapelle des os du Carmo, musée municipal, bateau dans la Ria Formosa, Ilha Deserta (bateau ≈ 10 €),
  plage de Faro, Olhão et Culatra (bateau public ≈ 4 €), Tavira, plage du Barril et cimetière des ancres, grotte de Benagil (règles de 2024 :
  pas de débarquement), Marinha et Sept Vallées suspendues, Carvoeiro et Algar Seco, Falésia, Albufeira, Ponta da Piedade, Lagos, Sagres
  (forteresse 10 € depuis 2025), Silves, Monchique, dauphins, Zoomarine (28,90 € sur Tiqets), Aquashow (30,60 €), surf à Sagres).
  Liens Tiqets : Benagil (bateau depuis la plage, 20 €), Zoomarine, Aquashow. 18 restaurants (note pondérée, C = 4,33, ~2 400 lieux
  Wanderlog Faro + Algarve) : Alameda (1re étoile Michelin de Faro, 2026), Pearl (recommandé Michelin 2026), A Ver Tavira, Gusto, Vila Joya
  (2 étoiles), Casa do Lago, Noélia (Cabanas), Vai e Volta (rodízio 20 €, Olhão), Ramires (poulet piri-piri, Guia)… `ile: true` (côte de
  150 km, voiture de location) ; 5 « lieux » : Faro, Tavira, Albufeira, Carvoeiro, Lagos. Écartés : Estaminé (Ilha Deserta, détruit par un
  incendie en mars 2026, réouverture non confirmée), Faz Gostos et Gengibre e Canela (fermés), ruines de Milreu (travaux, prix incertain),
  Gigi's (note 4,1). **Apify non lancé** (crédit épuisé). Prix estimés (pas de carte en ligne) : A Venda, Pastelaria Coelho, Gula, Outro Lado,
  Bica Velha, 2 Passos, Noélia, Casa do Lago ; prix de la cathédrale et de la chapelle des os d'après des guides (2 à 5 €). Photos des
  restaurants : toutes d'illustration (aucune photo libre des lieux eux-mêmes).
- ✅ (10/11/2026) **Page guide de Hurghada** (`guides/HRG.json`), préparée en autonomie : 16 activités (île de Giftun et Mahmya (≈ 35 €),
  Orange Bay (tendance), Dolphin House, marina, mosquée El Mina, souk d'El Dahar, musée de Hurghada (300 livres ≈ 5 €), Grand Aquarium
  (32 $ en ligne), baptême de plongée (≈ 45 €), épaves d'Abu Nuhas (plongeurs confirmés), quad et dîner bédouin, El Gouna, Sahl Hasheesh,
  parachute ascensionnel, Louxor en 2 jours (France Diplomatie déconseille la route de nuit), Le Caire en avion). 18 restaurants (note
  pondérée, C = 4,42, ~260 lieux Wanderlog + quadrillage Google Maps ; 9 à Hurghada, 9 à El Gouna où se trouvent les meilleures tables).
  Écartés : Thai Garden et Corsini (fermés temporairement), Sky Restaurant (réservé aux clients de l'hôtel), Syake Sushi (surtout
  livraison), sous-marin Sindbad (accident de 2025), Sand City et Mini Egypt (pas de photo libre / prix contradictoires).
  `ile: true` + taxi (côte de 40 km). **Apify non lancé** (crédit épuisé). Prix estimés (pas de carte en ligne) : la plupart des
  restaurants sauf Nihon (carte PDF), Zia Amelia, MerBey, Le Garage, Tandoor (guide Breadfast 2026). 6 photos reprises de Charm el-Cheikh.
- ✅ (09/11/2026) **Page guide de Charm el-Cheikh** (`guides/SSH.json`), préparée en autonomie : 17 activités (Ras Mohammed en bateau
  (≈ 30 € ; taxe du parc ≈ 7 €, tarif 2026 de Circle Divers), île de Tiran, Naama Bay, Soho Square, vieux marché et mosquée Al-Sahaba,
  cathédrale copte, snorkeling à Ras Um Sid (plage El Fanar ≈ 10 $), baptême de plongée (≈ 55 €, 63 € chez Circle Divers), épave du
  Thistlegorm (plongeurs confirmés, ≈ 145 €), quad et dîner bédouin (≈ 30 €), monastère Sainte-Catherine (de jour : France Diplomatie
  déconseille le trajet de nuit, donc pas de montée nocturne du mont Sinaï), Dahab et Blue Hole, Canyon coloré, Le Caire en avion
  (≈ 330 €), Nabq, parachute ascensionnel, semi-sous-marin). Prix des excursions : fourchettes relevées sur Booking (attractions),
  Musement, Expedia et les opérateurs locaux. 18 restaurants (note pondérée, C = 4,37, ~600 lieux : 19 listes Wanderlog + quadrillage
  Google Maps de 72 points ; pas de Michelin en Égypte, donc pas de badge récompense ; restaurants « à la carte » des hôtels tout compris
  de Nabq écartés, réservés à leurs clients). 5 quartiers ; `ile: true` (côte de 25 km de Ras Um Sid à Nabq : recherche d'hôtels autour
  du lieu choisi) avec `transport` = un taxi : le message « prévoyez … » de l'étape Hôtel reprend maintenant `transport` sur une île
  (`ville.js`, « une voiture de location » par défaut, Lanzarote et Tenerife inchangés). Formalités : passeport ou carte d'identité
  valable 6 mois, visa 30 $ à l'arrivée (visa « Sinaï » gratuit possible mais limité). **Apify non lancé** (crédit du mois épuisé) : badge
  tendance seulement pour le Farsha Café. Écartés : El Masrien (4,0), Abo Ali (3,9), Buddha-Bar (4,1), Fares Seafood (4,2, doublon
  poisson avec Mahony et Fish Mart), Seaweed Sushi (adresse incertaine), musée de Charm (pas de photo libre), croisière au coucher du
  soleil (pas de photo). Prix estimés (pas de carte en ligne) : la plupart des restaurants sauf Pomodoro (carte lue : pâtes ≈ 845 livres).
  17 photos d'illustration (plats et vues), dont le pain de German Bakery et la baie de Sharks Bay pour Basata.
- ✅ (08/11/2026) **Page guide de Düsseldorf** (`guides/DUS.json`), préparée en autonomie : 22 activités (vieille ville et « plus long
  comptoir du monde », promenade du Rhin, MedienHafen et tours de Gehry, Rheinturm (12,50 € ; 9 € de 6 à 13 ans, 10 € de 14 à 17 ans),
  Königsallee, façade végétale du Kö-Bogen II, coucher de soleil à Oberkassel, K20 (10 €, combiné K20 + K21 21 €), K21 et « in orbit »
  (9 €), Kunstpalast (17 €, gratuit avant 18 ans), château de Benrath (14 € en ligne, 15 € sur place, 6 € de 7 à 17 ans ; fermé mercredi
  et jeudi), Aquazoo (11 €/6 €), jardin japonais, temple de l'EKŌ-Haus (5 €, espèces), Kaiserswerth, Hofgarten, Classic Remise (gratuit),
  croisière KD (20 €/10 €), match de la Fortuna (en 3e division en 2026-2027 : pas dans les matchs automatiques, prix estimé 25 €),
  marchés de Noël (19/11 - 30/12/2026), escapade à Cologne (cathédrale payante depuis le 1er juillet 2026 : 12 €, gratuit jusqu'à 13 ans ;
  train estimé), musée de Néandertal (14 €)), 18 restaurants (note pondérée, C = 4,43, ~590 lieux lus via 51 listes Wanderlog ; Michelin
  2026 : Nagaya, Setzkasten, LA VIE by Thomas Bühner et Agata's 1 étoile, Bib Gourmand Münstermann Kontor et EssBar, sélection Rubens,
  Yabase et Brasserie Stadthaus ; institutions : Zum Uerige, Carlsplatz, Heinemann), 5 quartiers, pas de formalités (Union
  européenne), pas de lien Tiqets. **Réseaux sociaux (Apify) non lancés** (crédit du mois épuisé) : badges tendance d'après le web.
  Écartés : Im Schiffchen (1 étoile, fermé fin 2026 après 49 ans), Zum Schiffchen (note 3,6), Yoshi by Nagaya et Jae (doublons avec
  Nagaya), Wildpark, Little Tokyo (pas de photo libre convenable), Insel Hombroich (prix enfants introuvable), DEG (hockey, 2e division).
  Prix estimés : Fortuna, train pour Cologne, Nagaya, LA VIE, Setzkasten, QOMO, EssBar, MEERBAR, Xiao Long Kan, Yabase, et les
  restaurants « petit » (menus et presse). 12 photos d'illustration (plats).
- ✅ (07/11/2026) **Page guide de Cracovie** (`guides/KRK.json`), préparée en autonomie : 26 activités (Grand-Place et Halle aux
  draps, basilique Notre-Dame (20 zł ; tour d'avril à octobre seulement), salles d'apparat du Wawel (57 zł), cathédrale du Wawel (26 zł),
  musée souterrain du Rynek (45 zł), musée Czartoryski et la Dame à l'hermine (65 zł, gratuit le mardi), Collegium Maius (visite guidée
  26 zł, en français à 10 h 30 du mardi au vendredi), Barbacane et Planty (22 zł), Kazimierz, usine Schindler (60 zł, gratuit le lundi),
  Podgórze (place des Héros du ghetto, Bernatka), MOCAK (30 zł), tertres de Kościuszko (34 zł) et de Krakus, lac de Zakrzówek, bords de
  la Vistule et croisière, Nowa Huta, Tyniec, mine de sel de Wieliczka (143 zł en langue étrangère), Auschwitz-Birkenau (visite guidée en
  français 150 zł, grille du 2/1/2026), Zakopane, Ojców, matchs du Wisła (club « Wisła Kraków », 55-80 zł) et du Cracovia (« KS Cracovia »),
  marché de Noël, concert Chopin), 18 restaurants (note pondérée, C = 4,51, ~1 360 lieux lus via les listes Wanderlog ; Michelin 2026 :
  Bottiglieria 1881 2 étoiles, Bib Gourmand MOLÁM, Folga et Bufet KRK, sélection Karakter, Copernicus, Fiorentina et Amarylis ;
  institutions : Kiełbaski z Niebieskiej Nyski, Chimera, Pod Wawelem, Starka, Wierzynek), 5 quartiers, pas de formalités (Union
  européenne), pas de lien Tiqets. Taux : 1 € = 4,39 zł (BCE, 07/11/2026), `prix_match` 15 €. **Réseaux sociaux (Apify) refusés**
  (crédit du mois épuisé) : badges tendance d'après le web. Écartés : Endzior (zapiekanki, note 4,2, cité dans le texte de Kazimierz),
  bar à lait Pod Temidą (4,1), Lody na Starowiślnej (fermeture d'hiver incertaine), Gospoda Koko et U Babci Maliny (4,1). Prix estimés :
  croisière, Cracovia, Zakopane, Ojców, Tyniec, concerts Chopin, et la plupart des restaurants (menus et presse). 10 photos
  d'illustration (plats, rues).
- ✅ (06/11/2026) **Page guide de Tenerife** (`guides/TCI.json`, `"ile": true`, champ `ville`), préparée en autonomie : 29 activités
  (téléphérique du Teide 43 €/21,50 € de 3 à 13 ans, Roques de García, étoiles au Teide (≈ 79 €, prix d'agences), Masca (ravin dès 40,66 €
  avec navette obligatoire depuis Santiago del Teide, bateau en plus), falaises de Los Gigantes, baleines et dauphins (≈ 28 €), Loro Parque
  et Siam Park (44 €/32 € de 3 à 11 ans, jumelé 78 €), forêt d'Anaga, Benijo, Las Teresitas, La Laguna, La Orotava (Casa de los Balcones
  ≈ 5 €), Puerto de la Cruz et Lago Martiánez (7 €), Garachico, dragonnier d'Icod (5 €), Cueva del Viento (25 €, 8,50 € de 5 à 12 ans),
  Barranco del Infierno (16 €), pyramides de Güímar (18 €), Candelaria, Santa Cruz et l'Auditorio, MUNA (5 €, gratuit ven./sam. dès 16 h),
  El Médano, kayak et tortues, parapente, excursion à La Gomera, carnaval (19-28/02/2027) ; matchs du CD Tenerife (2e division, club
  « CD Tenerife ») et du CB Canarias (club « La Laguna Tenerife »)), 18 restaurants (note pondérée, C = 4,40, ~2 040 restaurants de toute
  l'île lus via 288 listes Wanderlog (géo 9632) ; Michelin 2026 : El Rincón de Juan Carlos et M.B 2 étoiles, San-Hô, Haydée (installé à
  Costa Adeje depuis 2025) et Donaire 1 étoile, El Rebojo, San Sebastián 57, Furancho La Zapatería et El Secreto de Chimiche Bib
  Gourmand, Etéreo, Kiki et Codeso sélectionnés ; institutions : El Cine (1987), Bodegón Tocuyo, Mesón El Monasterio ; un guachinche),
  5 lieux pour dormir (Costa Adeje, Los Cristianos/Las Américas, Puerto de la Cruz, Santa Cruz, Los Gigantes), pas de formalités (Union
  européenne), pas de lien Tiqets (seulement des combinés plus chers). **Réseaux sociaux (Apify) pas lancés** (crédit épuisé) : badges
  tendance d'après le web. Centre de Tenerife déplacé à Santa Cruz dans `matchs-cache.json` (il était au milieu de l'île, à plus de
  25 km des stades) : `matchs/TCI.json` sera créé par la tâche du lundi. Écartés : El Taller Seve Díaz (étoilé, fermé pour travaux),
  Palmelita/Café Melita (chaîne), Casa del Vino (changement d'exploitant incertain), La Hierbita et les Cofradías (notes 3,9-4,1).
  Prix estimés : menus des tables étoilées (non publiés), étoiles au Teide, sorties en mer, kayak, parapente, ferry de La Gomera,
  billets de foot et de basket, tarifs enfants du Barranco del Infierno et des pyramides.
- ✅ (06/11/2026) **Page guide de Francfort** (`guides/FRA.json`), préparée en autonomie : 24 activités (Römerberg, nouvelle vieille ville
  DomRömer, tour de la cathédrale (3 €), plateforme de la Main Tower (9 €), Eiserner Steg et quais, Alt-Sachsenhausen, Städel (19 €,
  10 € le mardi), maison de Goethe (12 €), musée historique (8 €), musée juif + Judengasse (12 €), Senckenberg (12 €), musée du cinéma
  (8 €), Palmengarten (10 € jusqu'au 7/2/2027 puis 9 €), zoo (12 €), Lohrberg, Goetheturm, croisière Primus-Linie (16 €), Ebbelwei-Express
  (8 €), concerts à l'Alte Oper, marché de Noël (23/11-22/12/2026), matchs de l'Eintracht (club « Eintracht Frankfurt », `prix_match` 40 €)
  et des Skyliners (club « Fraport Skyliners Frankfurt »), excursions Heidelberg et Rhin romantique (Hessenticket 43,50 € + bateau 29 €,
  avril-octobre seulement)), 18 restaurants (note pondérée, C = 4,37, ~1 470 lieux lus via 96 listes Wanderlog ; Michelin 2026 : Lafleur
  2 étoiles, MAIN TOWER Restaurant, Seven Swans, Erno's Bistro et Bidlabu 1 étoile, Bornheimer Ratskeller et YALDY Bib Gourmand, Medici
  sélection ; institutions : Kleinmarkthalle, Atschel), 5 quartiers (avertissement sur le Bahnhofsviertel et les salons), pas de
  formalités, pas de lien Tiqets (les sites officiels sont moins chers). **Réseaux sociaux (Apify) pas lancés** (destination moyenne sur
  les réseaux) : badges tendance d'après le web (2 sources au moins). Écartés car fermés : Schirn (travaux jusqu'en 2027-2028), MMK
  (jusqu'au début de 2027), Liebieghaus (rouvre le 18/11/2026). Écartés : Adolf Wagner (note 4,1), Zenzakan et Margarete (4,2), Taunus
  Therme (3,9), Tigerpalast (pas de photo libre, billets dès 89 €). Prix estimés : billets de l'Eintracht et des Skyliners, Alte Oper,
  trains pour Heidelberg, bateau enfants, menus de Seven Swans, Lafleur et Erno's (presse). 14 photos d'illustration (plats, vue).
- ✅ (27/10/2026) **Matchs placés au centre-ville** (repéré sur Munich : le basket du Bayern au centre au lieu du BMW Park) :
  quand SofaScore ne donne pas la position d'une salle (surtout au basket), `scripts/fetch-matchs.mjs` la cherche désormais une
  fois dans OpenStreetMap (`chercherStade`, gardée dans `matchs-cache.json`). Corrigé tout de suite pour 54 salles et ~750 matchs
  (Athènes, Istanbul, Berlin, Madrid, Barcelone, Paris…). Restent au centre, faute de position trouvée : salle Simon János
  (Budapest), Chérif-Bellamine (Tunis), Shlomo Arena et Gaon (Tel-Aviv), Eden (Prague), Mega Factory (Belgrade), Rhénus
  (Strasbourg) ; le script réessaiera chaque lundi.
- ✅ (27/10/2026) **Page guide de Munich** (`guides/MUC.json`), préparée en autonomie : 27 activités (Marienplatz et carillon, tour
  du Alter Peter (5 €), Frauenkirche et sa tour sud (7,50 €), Residenz (15 € musée + trésor), Odeonsplatz et Hofgarten, Asamkirche,
  Englischer Garten et surfeurs de l'Eisbach, Nymphenburg (16 € l'hiver, 20 € l'été), BMW Welt et musée (17 €), visite de l'Allianz
  Arena (25 €), parc olympique, Deutsches Museum (16 €), Alte Pinakothek (9 €), Pinakothek der Moderne (10 €, 1 € le dimanche),
  centre de documentation sur le nazisme, Dachau, excursions Neuschwanstein (Bayern-Ticket 34 € + 21 €), Zugspitze (78 € + train)
  et Salzbourg, zoo de Hellabrunn (23 € depuis le 1/10/2026), Therme Erding (52 €), plages de l'Isar, Oktoberfest (18/09-03/10/2027),
  marché de Noël (20/11-24/12/2026), Opéra d'État ; matchs du Bayern (club « FC Bayern München », `prix_match` 45 €) et du Bayern
  basket (club « Bayern München »)), 18 restaurants (note pondérée, C = 4,42, ~1 130 restaurants lus via 126 listes Wanderlog ;
  Michelin 2026 : JAN 3 étoiles, Tantris, Alois et THE CLOUD by Käfer 2 étoiles, Gasthaus Waltz Bib Gourmand ; institutions :
  Hofbräuhaus, Café Frischhut, Großmarkthalle, Augustiner-Keller, Käfer-Schänke), 5 quartiers, pas de formalités (Union
  européenne), pas de lien Tiqets (Neuschwanstein 44 € au lieu de 23,50 €, Residenz et Allianz Arena aussi plus chers).
  **Réseaux sociaux (Apify) pas lancés** (crédit du mois épuisé) : badges tendance d'après les guides et la presse.
  Écartés car fermés : tour olympique (travaux jusqu'au début de 2027), Neue Pinakothek (2029). Écartés :
  Café Luitpold (note 3,8), Andechser am Dom (4,2), Schumann's (3,7), Giorgia Trattoria (14 000 avis : avis en masse probables).
  Prix estimés : billets du Bayern (foot et basket), Opéra (10 à 165 € selon la catégorie), menus de Tantris et THE CLOUD (pas
  publiés sur leur site), Käfer-Schänke. 9 photos d'illustration (plats).
- ✅ (27/10/2026) **Page guide de Bastia** (`guides/BIA.json`), préparée en autonomie : 24 activités (tendance d'après le web,
  2 sources au moins : Vieux-Port, Erbalunga, tour du Cap Corse, Nonza, plage du Lotu ; musée 5 €, petit train 9 €, Légendines 25 €
  le mardi, train Bastia–Corte 10,10 € l'aller, navette Speed Mare vers le Lotu dès 30 €, match du SC Bastia en Ligue 3 dès 15 €
  (`club` = « SC Bastia »)), 18 restaurants (note pondérée, C ≈ 4,47, ~380 lieux : Wanderlog 12 listes + quadrillage Google Maps ;
  Michelin 2026 : ADN, Radiche, Le Pirate à Erbalunga, La Table de la Roya à Saint-Florent, Boccafine à Nonza (coup de cœur) ;
  institution : glacier Raugi depuis 1937), 5 quartiers, pas de lien Tiqets. **Apify non lancé** (ville moyenne, peu couverte :
  pas de badge tendance pour les restaurants ; à lancer plus tard si le propriétaire le souhaite). Nouveau champ `transport` du
  guide (« le bus » à Bastia et Ajaccio) : la page Hôtel disait « le métro vous y emmène vite » dans des villes sans métro.
  Écartés : Chez Huguette (institution mais note 4,1), navettes Popeye et Spassighj'Agriate (plus de navette / site fermé en 2026),
  écomusée du Fortin (annoncé fermé). Lignes saisonnières : Le Pirate, La Corniche et La Roya ferment l'hiver.
- ✅ (24/10/2026) **Formalités « À savoir avant de partir »** étendues (validé par le propriétaire) : Londres (passeport +
  ETA 20 £), Tunis (passeport), Marrakech (passeport, tampon à vérifier), Dubaï (passeport 6 mois), Istanbul (carte
  d'identité ou passeport valable 150 jours), d'après France Diplomatie (pages du 15/09 et 05/10/2026). Étape ajoutée à la
  recette de `CLAUDE.md` pour les prochains guides hors Union européenne.
- ✅ (24/10/2026) Gammes de restaurants : la fourchette de prix affichée au-dessus de chaque gamme est calculée sur les
  restaurants de la ville (`gammeRange`, `ville.js`) au lieu d'être la même partout (« moins de 30 € », « à partir de 50 € ») :
  Annaba « 8 à 18 € » en gamme moyenne, Paris « 30 à 70 € ». Rien à faire pour les nouvelles villes.
- ✅ (24/10/2026) **Visa et prix des matchs** (validé par le propriétaire) : nouveau champ `avant_de_partir` du guide,
  affiché à l'étape Vol dans un encadré « À savoir avant de partir » ; rempli pour Alger, Annaba et Oran (visa
  obligatoire pour les Français, ≈ 110 €, dépôt au consulat, compter jusqu'à 3 semaines). `prix_match` ajouté à Tunis
  (8 €) et Tirana (4 €), comme le prix de l'activité du club local.
- ✅ (25/10/2026) **Forfait Vercel « Deployment storage » à 100 %** (10 Go gratuits ; une copie du site ≈ 180 Mo, plus de
  200 mises en ligne en octobre, et une copie gardée par branche GitHub). Fait : copies d'essai des branches désactivées
  (seule `main` est mise en ligne), photos recompressées (182 → 152 Mo, qualité 72). À faire par le propriétaire :
  supprimer sur GitHub les 9 vieilles branches (toutes inutiles : déjà dans `main` ou brouillons de villes terminées).
- ✅ (25/10/2026) **Dates fixes ou flexibles** : les clients croyaient donner leurs dates exactes alors que le site les
  prenait pour une période (Barcelone du 13 au 15 pour « 13 → 16 »). Choix du propriétaire (options A + B) : le
  calendrier demande « J'ai mes dates » ou « Je suis flexible » ; avec des dates fixes, on montre les vols à ces dates
  et on suggère moins cher à 1-2 jours près, sans l'imposer.
- ✅ (25/10/2026) **Parcours guidé à l'arrivée** (choix du propriétaire) : à chaque nouvelle visite, 1. dates ou
  période, 2. durée (si dates flexibles), 3. voyageurs, 4. budget (champ libre, facultatif), 5. une idée de lieu
  (facultatif), puis les résultats ; style actuel (à reprendre avec la direction artistique de Vaya).
- ✅ (25/10/2026) Encadré « À savoir avant de partir » en **fond rouge, texte blanc** (demande du propriétaire : l'orange
  pâle ne se remarquait pas). Koutaïssi : « assurance voyage » précisé (la carte Vitale ne marche pas en Géorgie).
- ✅ (25/10/2026) **Page guide de Koutaïssi** (`guides/KUT.json`, champ `ville` : pas de vol en ce moment), préparée en
  autonomie : 20 activités (Bagrati, Gelati, Motsameta, pont Blanc, fontaine de Colchide, téléphérique, musée, jardin
  botanique, quartier juif, dîner chez Baia ; grotte de Prométhée, Sataplia, canyons de Martvili et d'Okatse, Kinchkha,
  excursion organisée « canyons et grotte » ; sanatoriums et bain de la source n° 6 de Tskaltoubo ; Chiatoura et pilier de
  Katskhi ; match du Torpedo), 18 restaurants (note pondérée, C = 4,51, ~240 lieux lus sur Google Maps + 135 via 12 listes
  Wanderlog ; Gault & Millau Géorgie : Palaty 2 toques, Paolo sélection 2026 ; pas de Michelin en Géorgie), 5 quartiers,
  formalités (carte d'identité ou passeport, **assurance maladie obligatoire** depuis 2026, 30 000 lari). Prix des aires
  protégées relevés pour avril 2026 (Prométhée et Martvili 40 lari, Sataplia et Okatse 30, Kinchkha 20 ; 1 € ≈ 2,91 lari).
  **Réseaux sociaux (Apify) sautés** (petite destination) : badges tendance d'après les guides (Wander-Lush, Wanderlog).
  Écartés : Sisters et El Depo (note 4,2, service en baisse), Sormoni (fermé l'hiver, prix flous). Prix estimé : match du
  Torpedo (billetterie géorgienne illisible d'ici). Sanatorium Medea fermé depuis un accident en juillet 2026.
- ✅ (27/10/2026) **Page guide de Bucarest** (`guides/BUH.json`), préparée en autonomie : 22 activités (Palais du Parlement, centre
  historique et Lipscani, librairie Cărturești Carusel, Stavropoleos, passage Macca-Vilacrosse, concert à l'Athénée, Calea Victoriei,
  musée national d'art, musée du Village, parc Herăstrău, Cișmigiu, maison Ceaușescu, Therme, musée du Paysan (rouvert en entier en
  juin 2026), muséum Antipa, colline de la Métropole, palais Cotroceni, excursion Peleș et Bran, Văcărești, soirée dans le centre ;
  matchs du FCSB et du Rapid, `prix_match` 8 €), 18 restaurants (note pondérée, C = 4,46, ~560 restaurants lus via 97 listes Wanderlog
  + ~700 lieux Google Maps en affichage limité ; pas de guide Michelin en Roumanie : récompenses = sélection 50 Best Discovery pour
  Kaiamo et The Artist, Relais & Châteaux pour Le Bistrot Français), 5 quartiers, pas de formalités (Union européenne), pas de lien
  Tiqets (rien trouvé pour Bucarest). **Réseaux sociaux (Apify) pas lancés** (crédit du mois épuisé depuis le 26/10) : badges tendance
  d'après les guides et la presse. Prix (1 € ≈ 5,35 lei, BCE du 26/10) relevés sur les sites officiels (village 40 lei, Paysan 20 lei,
  Antipa 32 lei, maison Ceaușescu 85 lei, Therme 141/151 lei, Peleș 100 lei, concerts de l'Athénée dès 55-155 lei, cartes de Caru' cu
  Bere, Hanu' lui Manuc, Le Bistrot Français, Kané). Prix estimés : musée d'art (32 lei, tarif de la Nuit des musées), Cotroceni (sources
  contradictoires : 50-70 lei), billets FCSB/Rapid, excursion Peleș-Bran (≈ 80 € + entrées), Osho, Nor Sky. À savoir : Peleș fermé du
  2/11 au 1/12/2026 ; cathédrale du Salut de la Nation écartée (intérieur fermé pour travaux jusqu'en 2027) ; le FCSB joue aussi à
  Ghencea. Écartés : Shaormeria Băneasa (notes 3,3-3,9), Lacrimi și Sfinți (4,2), AveForchetta (avis en masse), Zexe (3e adresse
  roumaine), Kané (même genre que Kaiamo), Isoletta (prix introuvables). 12 photos d'illustration (plats).
- ✅ (26/10/2026) **Page guide d'Édimbourg** (`guides/EDI.json`, champ `ville` : pas de prix repéré en ce moment), préparée en
  autonomie : 30 activités (château, Royal Mile, Holyrood, Arthur's Seat, Calton Hill, Victoria Street, Dean Village, Stockbridge et
  Circus Lane, musée national, Scottish National Gallery, Camera Obscura, Saint-Gilles (payante pour les touristes depuis
  septembre 2026 : 12 £), Mary King's Close, souterrains de Blair Street (Mercat Tours), Scotch Whisky Experience, Johnnie Walker
  Princes Street, Gladstone's Land, Greyfriars, yacht Britannia, jardin botanique (serres rouvertes le 2/10/2026), Scott Monument,
  Leith, Portobello, zoo, Rosslyn, excursion Loch Ness et Glencoe, pont du Forth ; matchs des Hearts et d'Hibernian (clubs « Heart of
  Midlothian » et « Hibernian »), soirée chez Sandy Bell's), 18 restaurants (note pondérée, C = 4,46, ~940 restaurants lus via 127
  listes Wanderlog ; Michelin 2026 : The Kitchin, Timberyard (+ étoile verte) et Lyla 1 étoile, Scran & Scallie et Noto Bib Gourmand),
  5 quartiers, formalités Royaume-Uni (passeport + ETA), 2 liens Tiqets (souterrains : même prix ; Loch Ness : 81 € contre ≈ 90 € en
  direct). **Réseaux sociaux (Apify) pas lancés** (crédit du mois épuisé, lancement du 26/10 refusé, 0 $) : badges tendance d'après
  les guides et la presse. Écartés : Dynamic Earth (prix contradictoires), Holyrood Distillery (3e visite whisky), The Elephant House
  (note 3,9), Ondine (4,3, doublon fruits de mer). Prix estimés : billets des Hearts et d'Hibernian (≈ 35 €), Johnnie Walker (≈ 30 £),
  Scott Monument (8 £), Rosslyn (12 £), tarifs enfants de Holyrood et du Whisky Experience. Peu de photos libres des restaurants :
  12 photos d'illustration (plats).
- ✅ (26/10/2026) **Page guide de Vilnius** (`guides/VNO.json`), préparée en autonomie : 23 activités (vieille ville et rue Pilies,
  cathédrale avec clocher et cryptes, palais des Grands-Ducs, tour de Gediminas, Užupis, Sainte-Anne, porte de l'Aurore, université,
  Saints-Pierre-et-Paul, colline des Trois-Croix, musée des Occupations (ex-KGB), MO Museum, tour de télévision, rue des Écrivains,
  jardin des Bernardins, cimetière de Rasos, musée litvak et synagogue chorale, prison de Lukiškės 2.0, vol en montgolfière (140 €),
  falaise de Pūčkoriai, Europos Parkas, château de Trakai ; basket : match du Rytas, club « Rytas Vilnius »), 18 restaurants (note
  pondérée, C = 4,41, ~430 restaurants lus via 84 listes Wanderlog ; Michelin 2026 : Džiaugsmas, Nineteen18 et Deep Roots 1 étoile,
  Gaspar's, El Gato Negro, Augustin et Le Travi Bib Gourmand), 5 quartiers, 2 liens Tiqets (clocher de la cathédrale : même prix ;
  Europos Parkas : 12 € au lieu de 14 €). Pas d'encadré formalités (Union européenne). **Réseaux sociaux (Apify) pas lancés** (crédit
  du mois épuisé) : badges tendance d'après les guides et blogs. Écartés : Demo (étoilé, mais absent du site Michelin et de Google Maps
  sous ce nom), musée du Jouet (horaires trop réduits), opéra et bières (pas de photo libre convenable), Kernavė (prix introuvable).
  Prix estimés : visite de Lukiškės (22 €, tarif 2025), billets du Rytas, tarifs enfants de Trakai et du musée juif. À savoir : clocher
  Saint-Jean fermé l'hiver et travaux dans la grande cour de l'université jusqu'à fin 2027 ; la salle du Rytas s'appelle désormais
  « Arena Vilnius » (Ozo g. 14).
- ✅ (25/10/2026) **Page guide de Dublin** (`guides/DUB.json`), préparée en autonomie : 28 activités (Trinity et Livre de Kells,
  Guinness, Temple Bar, Kilmainham, EPIC, cathédrales Saint-Patrick et Christ Church, musée d'archéologie, National Gallery,
  Little Museum, 14 Henrietta Street, MoLI, distilleries Jameson et Teeling, St Stephen's Green, Merrion Square, Phoenix Park, zoo,
  Glasnevin, Howth, phare de Poolbeg, Killiney et Dalkey, Malahide ; excursions Glendalough et falaises de Moher (Wild Rover Tours,
  43 et 75 €) ; Croke Park, match du Leinster (club « Leinster Rugby »), soirée musique traditionnelle), 18 restaurants (note
  pondérée, C = 4,41, ~1 000 restaurants lus via 250 listes Wanderlog ; Michelin 2026 : Chapter One et Patrick Guilbaud 2 étoiles,
  Variety Jones et Glovers Alley 1 étoile, Pichet et BIGFAN Bib Gourmand), 5 quartiers, 6 liens Tiqets (Guinness, EPIC,
  Saint-Patrick, Little Museum, MoLI, Teeling : même prix qu'en officiel ; Jameson et Christ Church plus chers sur Tiqets, sans lien).
  Pas d'encadré formalités (Union européenne : carte d'identité suffit). **Réseaux sociaux (Apify) pas lancés** : crédit du mois
  toujours épuisé (lancement du 25/10 refusé, 0 $ dépensé) ; badges tendance d'après les guides et la presse.
  Écartés car fermés : **château de Dublin et Chester Beatty** (fermés jusqu'au 31/12/2026 pour la présidence irlandaise de l'UE :
  **à ajouter en janvier 2027**), musée d'histoire naturelle (rénovation). Écartés : Leo Burdock (note 4,1), Gallaghers Boxty
  House (doublon de genre avec The Winding Stair). Prix estimés : billets du Leinster, tarifs enfants du Livre de Kells, du Little
  Museum, de MoLI et de Glasnevin (non publiés).
- ✅ (25/10/2026) **Liste complète des vols directs** (`routes.json`, `scripts/fetch-routes.mjs`) : lue chaque matin sur
  Wikipédia (en anglais, page de l'aéroport, tableau des compagnies), codes IATA via Wikidata, gratuit. Les villes sans
  prix repéré (Koutaïssi, lignes d'été…) apparaissent quand même : dans « Une idée ? » et en bas de la liste (« N autres
  vols directs, prix pas encore repérés »), avec « Voir les prix » (recherche Aviasales aux dates choisies). 143 lignes
  connues le 25/10/2026, dont ~60 villes sans prix. Prochaine étape possible : prix complets avec Ignav (≈ 50 $/mois).
- ✅ (24/10/2026) **Page guide de Bruxelles** (`guides/BRU.json`), préparée en autonomie : 27 activités (tendance :
  Grand-Place, Atomium, fresques BD ; musées Old Masters, Magritte, Horta, BD, MIM, Sciences naturelles ; Cantillon,
  Belgian Beer World, Toone ; match d'Anderlecht ; excursions Bruges, Gand, Waterloo), 18 restaurants (note pondérée,
  C = 4,28, ~950 restaurants lus via 107 listes Wanderlog ; Michelin 2026 : Bozar 2 étoiles, Comme chez Soi, Villa in the
  Sky, Kamo, Humus x Hortense 1 étoile, Selecto, Osteria Bolognese, Nénu Bib Gourmand ; tendance : Fin de Siècle,
  Noordzee), 5 quartiers, 3 liens Tiqets (Atomium, Mini-Europe, Belgian Beer World, même prix qu'en officiel).
  **Réseaux sociaux (Apify) pas lancés** : crédit du mois épuisé (« Monthly usage hard limit exceeded » au lancement
  d'Oran) ; badges tendance décidés d'après les guides et la presse. Écartés : Maison Antoine et Maison Dandoy (note
  Google 4,1 et 3,8), Chez Léon et Aux Armes de Bruxelles (rue des Bouchers, 3,9 et 4,1), La Villa Lorraine (étoile
  perdue en 2026), Autoworld (prix incertain). À savoir : restaurant du MIM fermé (rénovation), Mini-Europe fermé en
  janvier-février, Osteria Bolognese fermée jusqu'au 2 novembre 2026. Prix des Beaux-Arts et de Magritte (13 €,
  combiné 20 €) lus via la presse (site du musée inaccessible d'ici).
- ⏳ **Tendances à faire plus tard** (au renouvellement du crédit Apify) : Bruxelles, Dublin, Vilnius, Bucarest, Munich, Tenerife (refusé le 06/11/2026 : plafond mensuel de 19 $ atteint, 0 $ dépensé), Cracovie (refusé le 07/11/2026, 0 $ dépensé), Düsseldorf (non lancé le 08/11/2026, crédit épuisé), Dubrovnik (non lancé le 08/11/2026, crédit épuisé), Charm el-Cheikh (non lancé le 09/11/2026, crédit épuisé), Hurghada (non lancé le 10/11/2026, crédit épuisé), Faro (non lancé le 10/11/2026, crédit épuisé), Malte (refusé le 13/11/2026 : jeton Apify invalide, à renouveler), Funchal (non lancé le 14/11/2026 : jeton toujours à renouveler), Marseille (refusé le 15/11/2026 : jeton invalide, 401, 0 $), Alicante (non lancé le 15/11/2026 : jeton toujours à renouveler), Oslo (non lancé le 16/11/2026 : jeton toujours à renouveler ; grosse destination), Antalya (non lancé le 15/11/2026 : jeton toujours à renouveler ; grosse destination), Strasbourg (non lancé le 16/11/2026 : jeton toujours à renouveler ; surtout utile pour le marché de Noël), Héraklion / Crète (non lancé le 16/11/2026 : jeton toujours à renouveler ; grosse destination), Las Palmas / Gran Canaria (non lancé le 17/11/2026 : jeton toujours à renouveler), Naples (refusé le 17/11/2026 : plafond mensuel de 19 $ atteint, 0 $ dépensé ; grosse destination, à lancer en priorité), Nice (non lancé le 17/11/2026 : plafond mensuel atteint ; grosse destination, à lancer en priorité), Fès (non lancé le 18/11/2026 : plafond mensuel atteint ; destination moyenne, facultatif), Dakar (non lancé le 18/11/2026 : plafond mensuel atteint ; destination moyenne, facultatif), Tel Aviv (non lancé le 04/12/2026 ; destination moyenne en ce moment, tourisme encore faible après la guerre), Toulouse (non lancé le 04/12/2026 ; destination moyenne, facultatif), Beyrouth (non lancé le 06/12/2026 ; destination moyenne en ce moment, pays déconseillé par France Diplomatie). Crédit renouvelé le 21/11 : Florence lancée le 04/12/2026, Palerme le 05/12/2026 (0,62 $), Catane le 08/12/2026 (0,48 $ ; reste ~10,5 $ ce mois-ci, à utiliser en priorité pour Naples et Nice).
- ✅ (24/10/2026) **Page guide d'Oran** (`guides/ORN.json`), préparée en autonomie : 18 activités (tendance d'après les réseaux
  sociaux, 2 sources au moins : Santa Cruz, front de mer, place d'Armes, Sidi El Houari, cathédrale-bibliothèque du Sacré-Cœur,
  mosquée Ben-Badis, musée Zabana, Médina Jdida, corniche d'Aïn El Turck, Andalouses, Madagh, bateau vers l'île Plane ; promenade
  de Létang, Kristel, théâtre Abdelkader-Alloula, visite guidée à pied, excursion à Tlemcen ; match du Mouloudia, club « MC Oran »),
  18 restaurants, 5 quartiers (centre, front de mer, Gambetta, Akid Lotfi, Canastel : tous à moins de 6 km), pas de lien Tiqets.
  Pas de champ `ville` (vols Transavia en ce moment) ; `prix_match` 4 €. **Wanderlog ne donne presque rien pour Oran** (page
  `placePageGeos` vide, 9 listes et ~90 lieux) : notes et positions relevées sur Google Maps (quadrillage, ~1 670 lieux), moyenne
  pondérée de la ville C = 4,03. Prix : 1 € ≈ 151 DA ; Santa Cruz 60 à 110 DA, musée Zabana 200 DA (gratuit moins de 16 ans),
  théâtre ≈ 300-500 DA ; prix des restaurants estimés (rarement publiés en Algérie : avis, vidéos, moyenne Numbeo d'un dîner
  ≈ 1 500 DA). Écartés : Les Jumelles (très partagé sur TikTok mais note 3,2), El Bey (l'adresse semble être devenue « Fish
  house »), MAMO (souvent fermé d'après les avis récents), îles Habibas (réserve, débarquement non autorisé), téléphérique de
  Santa Cruz (à l'arrêt). Mosquée du Pacha (fermée depuis 2004) et palais du Bey (restauration) : vus de l'extérieur dans
  Sidi El Houari. Le Mouloudia est revenu au stade Ahmed-Zabana en 2025 (certains matchs à Miloud-Hadefi).
- ✅ (24/10/2026) **Page guide d'Annaba** (`guides/AAE.json`), préparée en autonomie : 18 activités (tendance d'après les
  réseaux sociaux, 2 sources au moins : Hippone et son musée, basilique Saint-Augustin, Cours de la Révolution, corniche
  et plage Chapuis, plage d'Aïn Achir, Cap de Garde, téléphérique, Seraïdi ; vieille ville et mosquées, cascades de
  l'Edough, criques en kayak, parapente, théâtre Azzedine-Medjoubi ; match de l'USM Annaba, club « USM Annaba » ;
  excursions Chetaïbi, parc national d'El Kala, Guelma + cascade de Hammam Debagh), 18 restaurants, 5 quartiers,
  pas de lien Tiqets (rien en Algérie). Champ `"ville": "Annaba"` (pas de vol Lyon–Annaba en ce moment) et `prix_match` 4 €.
  **Wanderlog ne connaît que 2 lieux à Annaba** : les notes et les positions viennent d'un quadrillage de Google Maps
  (affichage limité, mais notes et nombre d'avis lisibles) — ~550 lieux relevés, moyenne pondérée de la ville C = 3,92
  (encore plus bas qu'Alger : garde-fou à 4,0). Prix : 1 € ≈ 151 DA ; billet du site + musée d'Hippone ≈ 200 DA
  (gratuit moins de 16 ans), téléphérique 50 DA le trajet (remis en service en juillet 2025), parapente à partir de
  6 000 DA, dîner de trois plats ≈ 2 150 DA en moyenne dans la ville. Écartés : El Hadja à Seraïdi (très connu mais
  note 3,7), Village de Neige (3,4) et Donatella (3,5) malgré leur succès sur TikTok, citadelle hafside (restauration
  relancée, fermée au public). Réseaux sociaux lancés une fois (Apify).
- ✅ (24/10/2026) **Page guide d'Alger** (`guides/ALG.json`), préparée en autonomie : 22 activités (tendance d'après les
  réseaux sociaux, 2 sources au moins : Casbah, Palais des Raïs, Notre-Dame d'Afrique, Maqam Echahid, Jardin d'Essai,
  Beaux-Arts, Bardo, Grande Mosquée, Tipaza ; Dar Mustapha Pacha, mosquées de la place des Martyrs, musée des Antiquités,
  MaMa, Grande Poste et boulevards, Sablettes, Théâtre national / Opéra, Sidi Fredj, Tamentfoust, visite guidée ; match du
  Mouloudia, club « MC Alger » ; excursions Tipaza + Tombeau de la Chrétienne, Cherchell, Chréa), 18 restaurants (note
  pondérée, C = 4,03, 662 fiches de lieux Wanderlog lues une par une ; pas de Michelin ni de 50 Best en Algérie ; Mim du
  chef Rabah Ourrad distingué par La Liste 2023 ; tendance : Le Roi de la Loubia, Le Fidélia, Sapori, La Presqu'île,
  Sfindja ; institutions : Roi de la Loubia, Milk Bar, El Djenina, Auberge du Moulin, El Daqdaq), 5 quartiers, pas de lien
  Tiqets (rien à Alger). Réseaux sociaux lancés une fois (Apify ; Reddit hors sujet). Prix : 1 € ≈ 151 DA au taux
  officiel ; musées nationaux ≈ 200 DA (gratuit moins de 16 ans), Palais des Raïs 200 DA (fermé le dimanche), Tipaza
  110 DA, téléphériques ≈ 30 DA. Les notes Google d'Alger sont basses (moyenne 4,03) : garde-fou ramené à ≈ 4,0.
  Les sites officiels algériens (.dz) ne répondent pas d'ici et les prix des restaurants sont rarement publiés :
  fourchettes tirées des avis récents et des vidéos (ex. Fidélia plats 1 000-2 500 DA). Montée au minaret de la Grande
  Mosquée : tarif introuvable, fiche « à demander à l'accueil ». Nouveau champ `prix_match` du guide (billet de foot
  moyen du pays, 4 € à Alger) : sans lui les matchs affichaient 25 €. Corrigé aussi : « Près d'Alger-Centre » et
  « Photo d'Alger » (élision). Écartés : Citadelle (encore en partie en travaux), café Malakoff (ouverture non confirmée),
  hammam (aucune adresse fiable pour un visiteur), Sidi Fredj comme quartier d'hôtels (trop loin : la recherche « dans
  toute la ville » est limitée à 6 km). À dire aux clients : visa obligatoire pour les Français.
- ✅ (23/10/2026) **Page guide de Tirana** (`guides/TIA.json`), préparée en autonomie : 24 activités (tendance d'après les
  réseaux sociaux : Pyramide, téléphérique du Dajti, mosquée Namazgah, soirée Albanian Night ; Bunk'Art 1 et 2, Maison des
  Feuilles, Blloku et Postbllok, Nouveau Bazar, château, Grand Parc, Mère Albanie ; match du KF Tirana, club « KF Tirana » ;
  excursions Bovilla, Krujë, Berat, Durrës, Pëllumbas, Shkodër ; visite à pied au pourboire), 18 restaurants (note pondérée,
  C = 4,56, ~900 lieux lus via 103 listes Wanderlog ; pas de Michelin en Albanie ; Mullixhiu sélection « 50 Best Discovery »,
  gardé malgré sa note 4,2 ; tendance : Salt, Mrizi i Zanave, Folium, Sky Club, In's ; institutions : Met Kodra, Oda, Era,
  Komiteti), 5 quartiers, pas de lien Tiqets (rien à Tirana). Réseaux sociaux lancés une fois (Apify). Prix (1 € ≈ 91 lek) :
  Bunk'Art 900 lek (espèces), Maison des Feuilles 700 lek (moins de 12 ans gratuit), Dajti 1 500 lek A/R (fermé le mardi),
  Albanian Night 3 800 lek (6 000 avec dîner), Onufri à Berat 400 lek (musées fermés le lundi de novembre à avril), KF Tirana
  300 à 1 000 lek. Écartés : musée national d'histoire (fermé jusqu'en 2028) et Galerie nationale (fermée pour travaux),
  château de Petrela et marché aux puces (infos invérifiables), OPA (chaîne). Bati, très bien noté, est en fait un milieu de
  gamme (carte relevée) : pas retenu, Kripë dhe Piper couvre le poisson.
- ✅ (23/10/2026) **Page guide de Lanzarote** (`guides/ACE.json`), préparée en autonomie : première **île** du site
  (`"ile": true` : hôtels cherchés autour du lieu choisi, « Autres lieux », « voiture de location » ; nom « Lanzarote »
  au lieu d'« Arrecife » dans `data.json` et `CITY_NAMES`). 27 activités (6 tendance d'après les réseaux sociaux :
  Timanfaya, El Golfo, Jameos del Agua, Papagayo, La Graciosa, LagOmar ; centres de César Manrique, Los Hervideros,
  Janubio, La Geria et El Grifo, Teguise et son marché du dimanche, surf à Famara, plongée au Museo Atlántico, catamaran,
  Caldera Blanca, excursion à Fuerteventura, Rancho Texas pour les enfants), 18 restaurants (note pondérée, C = 4,39,
  ~1 150 lieux lus via 93 listes Wanderlog ; Michelin : Kamezí 1 étoile, Lilium, Tacande, SeBE, Colacho et Palacio Ico
  sélectionnés ; Soleil Repsol : Lilium, Palacio Ico ; soletes Repsol pour les petits prix), 5 lieux pour dormir
  (Puerto del Carmen, Playa Blanca, Costa Teguise, Arrecife, Caleta de Famara). Pas de match : l'UD Lanzarote joue
  dans les divisions inférieures. Réseaux sociaux (Apify, un seul lancement) : signal net pour les sites, faible pour les restaurants
  (Casa Rafa et Kamezí seulement). Écartés pour note trop basse : El Diablo (4,1, cité dans la fiche Timanfaya),
  Bar Stop (4,1), El Risco (4,2), Bogavante (4,2).
  Prix officiels relevés : Timanfaya 30 € (billets en ligne seulement, créneau fixe), Jameos et Cueva de los Verdes 17 €,
  Mirador del Río et jardin de cactus 9 €, château de San José 5,40 € (enfants 7-12 ans à moitié prix, moins de 7 ans
  gratuit), fondation Manrique et maison de Haría 10 € (combiné 17 €), El Grifo 15 €, ferry de La Graciosa 29 € A/R,
  catamaran Catlanza 85 €, Museo Atlántico dès 115 €, Rancho Texas 45 €, LagOmar 10 €, Papagayo 3 € par voiture.
  `a_verifier` à false partout. Pas encore de liens Tiqets (`PARTNER_LINKS`).

- ✅ (23/10/2026) **Page guide d'Ajaccio** (`guides/AJA.json`), préparée en autonomie : 22 activités (tendance d'après les
  réseaux sociaux, 2 sources au moins : vieille ville et marché, pointe de la Parata, coucher de soleil en mer, A Cupulatta,
  Capo di Feno, rive sud Isolella / plage d'Argent ; excursions en bateau Sanguinaires, Scandola-Girolata-Piana et Bonifacio
  (Nave Va), train de Vizzavona, Piana et Tolla par la route ; concert de polyphonies à Saint-Érasme), 18 restaurants (note
  pondérée, C = 4,42, ~250 lieux lus via Wanderlog, 16 listes ; Michelin 2026 : Le Charlie à Porticcio 1 étoile, Terrasse du
  Fesch, A Nepita, L'Écrin, Le Petit Restaurant et Chez Séraphin sélectionnés ; tendance : Le 20123, Via Roma, La Mostra,
  L'Ardoise, Chez Séraphin ; institution : Le Bilboq, langouste aux spaghettis 79 €), 5 quartiers, pas de lien Tiqets (rien à
  Ajaccio). Réseaux sociaux lancés une fois (Apify). Prix relevés sur les sites officiels (musée Fesch 9 €, maison Bonaparte
  10 € via Affluences/RMN, A Cupulatta 15 €, Nave Va : Sanguinaires dès 36 €, Scandola dès 70 €, navette Porticcio 6/10 €,
  polyphonies 20 € sur la billetterie de l'office de tourisme). Pas de match : l'AC Ajaccio, exclu des compétitions nationales
  en 2025, joue en régional. Écartés : Milelli (ouverture non confirmée), NapoRama (pas de photo libre), U Papacionu (avis
  d'intoxication). À savoir : la Terrasse du Fesch ne sert le dîner que d'avril à octobre ; Chez Séraphin ne prend pas la carte
  bancaire ; A Cupulatta fermé du 12 novembre au 29 mars. Le guide porte le nom de la ville (`ville`) : sans vol Lyon–Ajaccio
  (ligne saisonnière), la page affichait « AJA » ; `ville.js` le prend en secours.
- ✅ (23/10/2026) **Page guide de Tunis** (`guides/TUN.json`), préparée en autonomie : 24 activités (tendance d'après les
  réseaux sociaux, 2 sources au moins : médina, Bardo, Carthage, Sidi Bou Saïd, avenue Bourguiba, plage de La Marsa, El Jem,
  Hammamet, Bizerte ; match de l'Espérance, club « Espérance Sportive De Tunis » ; Festival de Carthage en juillet-août ;
  excursions Dougga, Kairouan, El Jem, Cap Bon, Hammamet-Nabeul, Zaghouan, Bizerte), 18 restaurants (note pondérée, C = 4,07,
  ~370 lieux lus via Wanderlog ; pas de guide Michelin en Tunisie ; Le Golfe 46e du MENA's 50 Best 2026), 5 quartiers, pas de
  lien Tiqets (rien à Tunis). Réseaux sociaux lancés une fois (Apify). Prix : nouvelle grille des musées et sites du 1er avril
  2026 (Bardo 30 dinars, Carthage 20, billet combiné 45, Dougga/Thuburbo/Kerkouane 8, Zitouna et Tourbet el Bey 5 ; nouvelle
  hausse au 1er janvier 2027 : Bardo 45, Carthage 30, combiné 70 → à mettre à jour en janvier), horaires sur
  patrimoinedetunisie.com.tn, palais Ennejma Ezzahra 10 dinars (cmam.tn), 1 € ≈ 3,37 dinars. Écartés : musée Dar Ben Abdallah
  (fermé depuis des années), Acropolium (fermé pour travaux), sources chaudes de Korbous (route abîmée, éboulements
  sept. 2026), café des Délices (piège à touristes d'après Reddit : mention dans la fiche de Sidi Bou Saïd).
- ✅ (23/10/2026) **Page guide de Marrakech** (`guides/RAK.json`), reprise du brouillon de la branche
  `claude/project-thread-wgcv4a` : 25 activités (tendance : Majorelle, médersa Ben Youssef, Dar el Bacha, montgolfière,
  Agafay ; excursions Ourika, Ouzoud, Aït-Ben-Haddou, Essaouira, Imlil), 18 restaurants (MENA's 50 Best 2026 : La Grande
  Table Marocaine 19e, Le Petit Cornichon 21e, Sesamo 24e, +61 31e ; pas de guide Michelin restaurants au Maroc), 5 quartiers.
  Réseaux sociaux (Apify) lancés une seule fois, pendant le brouillon. Prix vérifiés : Majorelle 170 DH (combiné 330),
  musée YSL 140 DH (fermé le mercredi), Bahia 100 DH, Dar el Bacha 60 DH (fermé le lundi), Jardin Secret 100 DH (+40 la tour),
  Ben Youssef 50 DH, hammam en spa 150-450 DH, montgolfière ≈ 130-190 €, navette gratuite du jardin Anima depuis la Koutoubia.
  `a_verifier` à false partout. Photos : 43 sur 43, 16 restaurants en photo d'illustration (peu de photos libres des
  restaurants de Marrakech sur Commons). Pas encore de `matchs/RAK.json` : la tâche du lundi le créera s'il y a des matchs.
- ✅ (23/10/2026) **Page guide de Séville** (`guides/SVQ.json`), préparée en autonomie : 26 activités
  (4 tendance d'après les réseaux sociaux, 2 sources au moins : Plaza de España, Setas, Santa Cruz, Triana ; matchs du Séville FC,
  club « Sevilla », et du Betis, club « Real Betis » ; visite des toits de la cathédrale ; flamenco au musée du Baile Flamenco ;
  excursions Cordoue, Itálica, Cadix), 18 restaurants (note pondérée, C = 4,37, 614 restaurants lus via 90 listes Wanderlog ;
  Michelin 2026 : Abantal et Cañabota 1 étoile, Az-Zait et Lalola Bib Gourmand, Sobretablas et Basque sélectionnés ;
  tendance : El Comercio, Las Columnas, Fatouch, marché de Triana, Casa Ruperto, El Rinconcillo, Lama La Uva, Cañabota), 5 quartiers.
  Réseaux sociaux (Apify, un seul lancement). Écartés : Las Teresas (note 3,9), Confitería La Campana (4,0), Río Grande (ouvert en 2023,
  pas une institution), Hospital de la Caridad (église fermée pour travaux en 2026).
  Prix officiels relevés : Alcázar 15,50 €, cathédrale 13 € en ligne (14 € au guichet, toits 20 €), Setas 16 €, Dueñas 15 €,
  Pilatos 12 € (+6 € l'étage), Lebrija 15 €, Maestranza 12 €, musée du Flamenco 29 €, Aire 68 €, mosquée de Cordoue 15 €.
  `a_verifier` à false partout. Photos : 44 sur 44, 16 d'illustration (restaurants surtout, et les bains Aire).
  `matchs/SVQ.json` n'existe pas encore (Séville est une destination récente) : la tâche du lundi le créera.
  Pas encore de liens Tiqets (`PARTNER_LINKS`).
- ✅ (23/10/2026) **Page guide de Porto** (`guides/OPO.json`), préparée en autonomie : 28 activités
  (5 tendance d'après les réseaux sociaux, 2 sources au moins : Ribeira, pont Dom Luís I, jardin du Morro et Serra do Pilar,
  librairie Lello, gare de São Bento ; match du FC Porto, club « FC Porto », et visite du musée et du stade ; excursions
  vallée du Douro en train jusqu'à Pinhão, Guimarães, Braga et Bom Jesus, Aveiro et Costa Nova), 18 restaurants (note
  pondérée, C = 4,47, 905 restaurants lus via 140 listes Wanderlog ; Michelin 2026 : Antiqvvm, The Yeatman et Casa de Chá
  da Boa Nova 2 étoiles, Pedro Lemos et Euskalduna Studio 1 étoile, Cafeína sélectionné ; aucun Bib Gourmand à Porto ;
  tendance : Café Santiago, Casa Guedes, Gazela, Manteigaria, Bolhão, Taberna dos Mercadores, O Gaveto, Euskalduna), 5 quartiers.
  Réseaux sociaux (Apify, un seul lancement) ; Reddit insiste sur Matosinhos pour le poisson (Gaveto, grills de la rue Heróis
  de França). Écartés : Majestic Café (note 4,1, cité dans la fiche de la chapelle des Âmes), Cantinho do Avillez (4,3).
  Prix officiels relevés : Clérigos 10 €, Bourse 14 €, Serralves 24 €, Casa da Música 12 €, téléphérique 7 €, tram 6 €,
  Lello 10 € (déduit d'un livre), menus Antiqvvm 185-265 €, Yeatman 260-300 €, Boa Nova 205-295 €, Pedro Lemos 150-180 €,
  Euskalduna 160 €. `a_verifier` à false partout. Photos : 45 sur 46 (WOW sans photo libre), 14 d'illustration.
  Pas encore de liens Tiqets (`PARTNER_LINKS`).
- ✅ (22/10/2026) **Page guide de Paris** (`guides/PAR.json`), préparée en autonomie : 29 activités
  (5 tendance d'après les réseaux sociaux, 2 sources au moins : Montmartre et le Sacré-Cœur, croisière sur la Seine,
  coupole des Galeries Lafayette, jardin du Petit Palais, salle Ovale de la BnF ; match du PSG, club
  « Paris Saint-Germain » ; Versailles, Disneyland et Giverny en excursions), 18 restaurants (note pondérée,
  C = 4,43, 1 608 restaurants lus via ~220 listes Wanderlog ; Michelin 2026 : Arpège et Le Cinq 3 étoiles,
  Jules Verne 2 étoiles, Septime 1 étoile, Kodawari et Clamato Bib Gourmand ; Arpège et Septime aussi au
  World's 50 Best 2025), 5 quartiers. Écartés pour note trop basse : Chartier historique, Relais de l'Entrecôte,
  Paul Bert, Girafe. Lieux fermés écartés : tour Montparnasse (fermée depuis le 31/03/2026 pour des années),
  Centre Pompidou (fermé jusqu'en 2030) ; Fondation Louis Vuitton non retenue (pas de photo libre possible).
  Catacombes rouvertes au printemps 2026 ; salle de l'Opéra Garnier fermée de mi-2027 à mi-2029 (note dans la fiche) ;
  Giverny ouvert du 1er avril au 1er novembre. Prix officiels relevés (Tour Eiffel 36,70 € au sommet, Louvre 22 €
  pour l'Europe et 32 € hors Europe, Orsay 16 €, Versailles 32 €…) ; les autres sont `a_verifier` ; restaurants :
  prix et délais estimés. Photos : 45 sur 47 (Disneyland et Septime sans photo libre utilisable : Disneyland
  n'a presque pas de photos sur Commons, pas de liberté de panorama en France) ; 7 photos d'illustration (restaurants).
  Liens Tiqets : Orsay, Orangerie, Bourse de Commerce, Arc de Triomphe, croisière, Versailles.
- ✅ (22/10/2026) **Page guide d'Istanbul** (`guides/IST.json`), préparée en autonomie : 28 activités
  (5 tendance : citerne Basilique, Balat, Kadıköy et Moda, tour de Léandre, Ortaköy ; match de Galatasaray,
  club « Galatasaray », carte Passolig obligatoire), 18 restaurants (note pondérée, C = 4,345, 983 restaurants
  lus via Wanderlog ; Michelin 2026 : TURK Fatih Tutak 2 étoiles, Mikla, Nicole, Sankai 1 étoile, Pandeli,
  Ali Ocakbaşı et Karaköy Lokantası Bib Gourmand, Yeni Lokanta sélection ; tendance : Seven Hills), 5 quartiers
  (Sultanahmet, Sirkeci, Karaköy, Beyoğlu, Kadıköy). Réseaux sociaux (Apify, un seul lancement, ~0,75 $) : signal
  faible côté restaurants. Écartés pour note trop basse : Çiya, Hamdi, bateaux à balık ekmek d'Eminönü.
  Prix en livres turques convertis (1 € ≈ 55,5 TL, inflation forte : à revoir souvent). À vérifier (`a_verifier`) :
  18 activités sur 28 (Topkapı, citerne, Galata, Dolmabahçe, hammam, derviches, musées, îles, match…).
  Restaurants : prix et délais estimés ; 15 photos d'illustration (peu de photos libres des lieux) ; Mikla sans photo (Commons refusait le téléchargement, à ajouter : « The Marmara Pera Hotel Istanbul.jpg », domaine public).
  Pas encore de liens Tiqets (`PARTNER_LINKS`).
- ✅ (22/10/2026) **Page guide d'Amsterdam** (`guides/AMS.json`), préparée en autonomie : 26 activités
  (4 tendance : A'DAM Lookout et sa balançoire, NDSM et musée STRAAT, Moco, Jordaan ; match de l'Ajax), 18 restaurants
  (note pondérée, C = 4,42, ~1 150 restaurants lus via Wanderlog ; Michelin 2026 : Ciel Bleu et 212 2 étoiles, De Kas et
  RIJKS 1 étoile, Brasserie Marie Bib Gourmand ; Amsterdam n'a gagné aucune étoile cette année, Daalder a perdu la sienne),
  5 quartiers. 9 liens Tiqets au prix officiel (Van Gogh, Stedelijk, Moco, Rembrandt, église cachée, musée maritime, NEMO,
  Heineken, croisière) ; pas de lien pour le Rijksmuseum (Tiqets = visite guidée plus chère) ni le palais royal.
  Saisonnier : Keukenhof (mi-mars à mi-mai). Musée Van Gogh : travaux prévus seulement à l'automne 2028.
  Réseaux sociaux (Apify : Instagram, YouTube, Reddit, puis TikTok relancé le 22/10 : 120 vidéos) : tendance pour
  Fabel Friet, Van Dobben, De Kas, Moeders, A'DAM Lookout, Moco, Jordaan, NDSM. Écartés : CHUN (note 4,2), Sea Palace (4,2).
  Prix confirmés sur les sites officiels : Rijksmuseum (25 €), Anne Frank (16,50 €), Stedelijk (22,50 €), Rembrandt
  (23,50 €), église cachée (18 €), palais royal (13,50 €), musée maritime (20 €), NEMO (21,50 €), STRAAT (21,50 €),
  A'DAM Lookout (16,50 €), ARTIS (29,50 €), Hortus (14,75 €), Heineken (24,95 €), Keukenhof (21 €).
  À confirmer (`a_verifier`) : Van Gogh (27 € d'après Tiqets et un guide de sept. 2026), Moco, croisière, Ajax,
  tarifs enfants du musée maritime et de l'Hortus. Restaurants : prix et délais estimés, à vérifier.
- ✅ (22/10/2026) **Page guide de Berlin** (`guides/BER.json`), préparée en autonomie (en deux fois : la première
  conversation s'est arrêtée sur la limite d'usage, reprise ensuite) : 28 activités (5 tendance : tour de télévision,
  East Side Gallery, Sanssouci, Mauerpark le dimanche, Hackesche Höfe ; match de l'Union, club « 1. FC Union Berlin »),
  18 restaurants (note pondérée, C = 4,455, 1 403 restaurants lus via ~126 listes Wanderlog ; Michelin 2026 : Rutz
  3 étoiles, Tim Raue et CODA 2 étoiles, Cookies Cream 1 étoile, Barra et November Brasserie Bib Gourmand), 5 quartiers.
  Réseaux sociaux (Apify, un seul lancement, ~0,75 $) : tendance restos Mustafa, Annelies, Zeit für Brot, Henne,
  Clärchens Ballhaus, Barra, Café am Neuen See, Rutz, Tim Raue, Sphere. Reddit : file de Mustafa « entretenue »
  (venir entre 12 h et 17 h), Checkpoint Charlie et restos du Hackescher Markt jugés décevants (notes dans les fiches).
  Pergame fermé jusqu'au 4 juin 2027 ; coupole du Reichstag fermée du 19 au 30 octobre 2026 ; marché de Noël du
  Gendarmenmarkt du 23 novembre au 31 décembre 2026.
  Prix à confirmer (`a_verifier`) : Neues Museum, cathédrale, tour de télévision, Charlottenburg, Colonne de la Victoire,
  croisière, zoo (prix variables), Philharmonie, Berghain, Teufelsberg, Neue Nationalgalerie, Union, marché de Noël.
  Restaurants : prix et délais estimés ; 11 photos d'illustration. Pas encore de liens Tiqets (`PARTNER_LINKS`).
- ✅ (22/10/2026) **Page guide de Venise** (`guides/VCE.json`), préparée en autonomie : 28 activités
  (5 tendance d'après les réseaux sociaux, 2 sources au moins : pont du Rialto, gondole, Burano, librairie Acqua Alta,
  Scala Contarini del Bovolo ; match du Venezia FC, dernière saison au stade Penzo), 18 restaurants (note pondérée,
  C = 4,40, 392 restaurants lus via Wanderlog ; Michelin 2026 : Glam 2 étoiles, Local, Oro, Wistèria et Venissa
  1 étoile ; aucun Bib Gourmand à Venise), 6 quartiers dont Mestre (petit budget). Florian, Harry's Bar et Quadri
  écartés : note Google trop basse (3,6 à 3,8). Saisonniers : Biennale (jusqu'au 22/11/2026), carnaval (fin janv.
  au 9 févr. 2027), Lido (été), Venissa (avril à novembre). Prix confirmés : palais des Doges (30 € en ligne
  1 mois avant, 35 € sinon), basilique (6 € en ligne), campanile (12 €), Accademia (20 €), Guggenheim (17 €),
  Biennale (30 €), gondole (90 € la gondole de jour). Les autres sont marqués `a_verifier` ; restaurants : prix et
  délais estimés, à vérifier. Droit d'entrée des visiteurs à la journée : seulement certains jours d'avril à
  juillet, les clients d'un hôtel en sont exemptés.
- ✅ (22/10/2026) **Page guide de Prague** (`guides/PRG.json`), préparée en autonomie : 29 activités
  (6 tendance : Klementinum, mur Lennon et Kampa, Vyšehrad, Letná, Maison dansante, tête de Kafka ; match du
  Sparta ou du Slavia ; excursions à Kutná Hora, Český Krumlov, Karlštejn), 18 restaurants (note pondérée,
  C = 4,46, 1 730 lieux lus via Wanderlog ; Michelin 2026 : La Degustation, Field, Casa de Carli, Štangl
  1 étoile, Alma Bib Gourmand), 5 quartiers. Réseaux sociaux lancés (Apify, un passage) : tendance =
  au moins 2 sources (Kantýna, Lokál, Café Louvre, Kuchyň, Pasta Fresca). Prix officiels (prague.eu, oct. 2026) :
  château 450 Kč, horloge 350 Kč, Klementinum 380 Kč, Petřín 250 Kč, Strahov 220 Kč, Maison municipale 320 Kč,
  zoo 330 Kč (1 € ≈ 24,3 Kč). Saisonniers : jardins Wallenstein (avril-oct.), marché de Noël (28 nov. 2026 -
  6 janv. 2027, à confirmer). Château fermé le 28/10/2026 dès 15 h. Funiculaire de Petřín rouvert le 22/09/2026.
  À vérifier (`a_verifier`) : Josefov, Saint-Nicolas, croisière, Maison dansante, Mucha, concert, opéra, Žižkov,
  Musée national, musée du communisme, marché de Noël, match, excursions. Restaurants : prix et délais estimés.
- ✅ (22/10/2026) **Page guide de Madrid** (`guides/MAD.json`), préparée en autonomie : 28 activités
  (4 tendance : Temple de Debod, Retiro et Palais de cristal, terrasse du Círculo de Bellas Artes, rooftop du Riu ;
  visite du Bernabéu, matchs du Real et de l'Atlético ; excursions à Tolède, Ségovie, l'Escurial), 18 restaurants
  (note pondérée, C = 4,39, ~1 100 lieux lus via Wanderlog ; Michelin 2026 : DiverXO 3 étoiles, Coque et DSTAgE
  2 étoiles, Bacira Bib Gourmand ; tendance : San Ginés, Botín, marché de San Miguel, Bel Mondo), 5 quartiers.
  Réseaux sociaux lancés (Apify, un passage). Écartés car fermés : téléphérique (jusqu'en 2027), musée Sorolla
  (travaux). Photo du hammam : celui de Málaga, même enseigne (« Photo d'illustration »).
  Tout vérifié en autonomie (sources officielles quand elles existent : BOE 2025 pour les prix du Patrimonio
  Nacional, esmadrid.com, TheFork pour DSTAgE) : l'Escurial coûte 14 € (pas 18), le Villa Rosa s'appelle
  désormais Tablao Flamenco 1911, Takos al Pastor est calle de la Abada 13. Délais de réservation des
  restaurants : jugés d'après les avis et la notoriété.
- ✅ (22/10/2026) **Page guide de Copenhague** (`guides/CPH.json`), préparée en autonomie : 28 activités
  (4 tendance : Tivoli, Nyhavn, Tour Ronde, flèche de l'église du Sauveur ; Petite Sirène regroupée avec Kastellet,
  car la statue est encore protégée par le droit d'auteur et n'a pas de photo libre ; sauna CopenHot, bain du port,
  CopenHill, GoBoat ; match du FC Copenhague ; excursions au musée Louisiana et à Kronborg), 18 restaurants
  (note pondérée, C = 4,34, 1 400 lieux lus via Wanderlog, 116 listes ; Michelin 2026 : Geranium 3 étoiles,
  Alchemist et Kong Hans Kælder 2 étoiles, Marv & Ben Bib Gourmand ; tendance : Torvehallerne, Juno, Gasoline Grill,
  Kødbyens Fiskebar), 5 quartiers, 3 liens Tiqets (Tivoli, Musée national, zoo ; croisière Stromma et Carlsberg
  plus chers sur Tiqets, donc sans lien). Réseaux sociaux lancés (Apify, un passage).
  Prix relevés sur les sites officiels (1 € ≈ 7,46 DKK). Écartés : Noma (réouvert en août 2026 sans étoiles, saison
  courte, direction contestée), Reffen (doublon avec Torvehallerne). À savoir : Tivoli fermé du 2 au 12 nov. 2026 et
  du 4 janv. au 18 mars 2027 ; Palmehus du jardin botanique en travaux (parties fermées) ; zoo 260 DKK (230 de nov. à
  fév.). Délais de réservation des restaurants : jugés d'après les avis et la notoriété.
- ✅ (22/10/2026) **Fiches des 7 villes qui n'en avaient pas** : Caen, Dubrovnik, La Rochelle, Louxor,
  Montréal, Pau, Stockholm (photo libre Commons, texte vendeur, météo). 95 fiches en tout.

- ✅ (22/10/2026) **Nouvel accueil « agence de voyage »** (retour testeurs : on croyait à un comparateur,
  on ne voyait pas les résultats ni le « séjour complet ») : titre « Où partir depuis Lyon ? »,
  destinations affichées dès l'arrivée, filtres en pastilles, fiches « Séjour clé en main » pour
  toutes les villes, carte gardée. Le propriétaire ajustera au fur et à mesure.
- ✅ (21/10/2026) Formulaire, maquette A retenue : la destination passe en dernier, « Une idée de
  destination ? (facultatif) ». Accroche sous le titre : 3 propositions montrées, choix en attente.
- ✅ (21/10/2026) Liens Tiqets sur Varsovie (POLIN, Vodka), Lisbonne (Hiéronymites, Belém, Pena, croisière,
  fado in Chiado, arc de la rue Augusta) et Bordeaux (Cité du Vin, Bassins des Lumières, croisière, musée du Vin,
  Médoc, Saint-Émilion). Pas d'offre Tiqets au bon prix pour : château royal, Insurrection, Copernic, Wilanów
  (visite privée seulement), château Saint-Georges, Océanarium (combinés seulement). → à couvrir avec Viator.
- ✅ (21/10/2026) Londres : liens Tiqets sur 8 activités (Westminster, Tour de Londres, Tower Bridge,
  Saint-Paul, Kew, Harry Potter avec bus, Tamise, Windsor). Sans lien : London Eye et Churchill War Rooms
  (Tiqets = formules plus chères), Greenwich, Arsenal, comédie musicale ; musées et Sky Garden gratuits.
- ✅ (21/10/2026) Liens affiliés Tiqets en ligne sur 12 activités de Barcelone (bouton « Réserver »).
  Sans lien : Picasso (Tiqets = visite guidée plus chère), téléphérique de Montjuïc et Tibidabo (absents de Tiqets).
- ✅ (18/10/2026) Prix des vols **pour tout le groupe** (choix « Voyageurs ») : pastilles de la carte,
  légende, liste, barre des mois, panneau « Voir » et budget max ; « soit X € / pers. » en petit,
  et « / pers. » sur le prix de chaque vol. Les bébés (moins de 2 ans, sur les genoux) ne sont pas
  comptés dans le prix du vol. Changer les voyageurs relance la recherche. (Le propriétaire avait
  cru à 162 € pour 4 alors que c'était 162 € par personne.)

- ✅ (22/10/2026) **Page guide de Budapest** (`guides/BUD.json`), préparée en autonomie : 27 activités
  (5 tendance : bastion des Pêcheurs, citadelle rouverte au printemps 2026, croisière du soir, bains Széchenyi,
  bars en ruines ; nouveau type « Bains thermaux » dans `TYPES` de `ville.js` : Széchenyi et Rudas, 14 ans et plus ;
  Gellért fermé pour travaux jusqu'en 2028, pas mis ; match de Ferencváros ; excursions collines de Buda et coude
  du Danube ; marché de Noël de mi-novembre au 31 décembre), 18 restaurants (note pondérée, C = 4,50, 1 759 lieux
  lus via Wanderlog ; Michelin Hongrie 2025 : Stand 2 étoiles, Rumour, Babel, Borkonyha 1 étoile, N28 Bib Gourmand),
  5 quartiers. Réseaux sociaux (Apify, 1 passage) : tendance pour Retro Lángos, Bors, Gettó Gulyás. Prix en forints
  convertis (1 € ≈ 363 Ft), à vérifier ; 14 photos de restaurants sur 18 sont des illustrations.
- ✅ (22/10/2026) **Page guide d'Athènes** (`guides/ATH.json`), préparée en autonomie : 26 activités
  (5 tendance : Plaka et Anafiotika, mont Lycabette, lac de Vouliagmeni, Monastiraki, stade panathénaïque ;
  match de l'Olympiakos ; excursions Sounion, Égine, Delphes), 18 restaurants (note pondérée, C = 4,45, 704 restaurants
  lus via Wanderlog ; Michelin 2026 annoncé en oct. : Tudor Hall, Aleria (nouvelle), Soil, Spondi 1 étoile, Nolan
  Bib Gourmand ; Delta passe de 2 à 1 étoile), 5 quartiers. Réseaux sociaux (Apify, 1 passage) : tendance pour
  Kostas, Lukumades, Little Kook, Atlantikos, Avli, Klimataria (2 sources au moins). Saisonniers : Odéon d'Hérode
  Atticus (juin-sept.), cinéma Thission (mai-oct.), baignade et Égine (avril-oct.). Kerameikos fermé depuis mai 2025
  (pas mis). Prix confirmés : Acropole 30 € (gratuit moins de 18 ans et moins de 25 ans UE). Les autres sont
  `a_verifier` (Agora et temple de Zeus 20 € d'après un guide d'août 2026, musée national 20 € depuis janv. 2026).
  Restaurants : prix et délais estimés ; 17 photos sur 18 sont des illustrations (seul Little Kook est photographié).
- ✅ (22/10/2026) **Page guide de Rome** (`guides/ROM.json`), préparée en autonomie : 30 activités
  (5 tendance : fontaine de Trevi, Trastevere, Pincio, trou de serrure de l'Aventin, galerie Sciarra ; match de
  l'AS Roma ; excursions à Ostie et Tivoli), 18 restaurants (note pondérée, C = 4,41, ~990 restaurants lus via
  Wanderlog ; Michelin 2026 : La Pergola 3 étoiles, Acquolina 2 étoiles, Imàgo et Glass Hostaria 1 étoile ;
  tendance : Supplì Roma, Trapizzino, Giolitti, Roscioli, Da Enzo), 5 quartiers.
  **Nouveautés 2026 à connaître** : fontaine de Trevi payante (2 €, 9 h-22 h, depuis le 2 février) ; Panthéon
  passé à 7 € et château Saint-Ange à 18 € (juillet 2026). Bonci Pizzarium, Da Baffetto, Piperno et Nonna Betta
  écartés (note Google ≤ 4,2) ; Tonnarello écarté (avis en masse). **Réseaux sociaux** (Apify, 1 passage) :
  120 TikTok, 60 Instagram, 40 YouTube, 30 Reddit. Prix confirmés : Vatican (20 + 5 €), Panthéon, Trevi,
  Saint-Ange, Caracalla, Capitole (15 €, 16,50 € avec exposition). Les autres sont marqués `a_verifier`.
  Photos des restaurants : aucune photo libre des salles → photos de plats (`illustration`).
- ✅ (21/10/2026) **Page guide de Dubaï** (`guides/DXB.json`), préparée en autonomie : 30 activités
  (6 tendance : Sky Views, Al Fahidi, Dubai Frame, Kite Beach, Miracle Garden, Global Village ; excursions à Abou Dhabi,
  Hatta, safari ; courses de Meydan à la place d'un club de foot, peu suivi), 18 restaurants (note pondérée,
  C = 4,53, ~1 600 restaurants lus via Wanderlog ; Michelin 2026 : Orfali Bros 2 étoiles, Tasca et 11 Woodfire
  1 étoile ; 3Fils, Al Khayma, Shabestan, Bait Maryam, Kinoya, Hawkerboi Bib Gourmand), 5 quartiers.
  Prix convertis à 1 € ≈ 4,1 AED. **Contexte à connaître** : guerre États-Unis/Israël – Iran en 2026 (aéroport
  de Dubaï touché en mars) ; France Diplomatie : « vigilance renforcée » (10/09/2026), pas de déconseil.
  Beaucoup de lieux ont fermé ou réduit leur activité : **musée du Futur fermé jusqu'au 1er trimestre 2027**
  et Ain Dubai (ouverture incertaine) écartés ; restaurants fermés écartés (Ossiano, Al Muntaha, Hakkasan…).
  Saisonniers : Miracle Garden (8 oct.-31 mai), Global Village (14 oct.-mai), Meydan (6 nov.-27 mars).
  Ravi et Al Mallah (institutions) écartés : note Google 4,0 ; Bu Qtair (4,2) aussi.
  **Réseaux sociaux** (Apify, relancé après paiement, ~0,9 $) : 120 TikTok, 60 Instagram, 40 YouTube,
  30 Reddit. Badge « Tendance » si 2 sources : Sky Views (ajouté, toboggan de verre + Edge Walk ; pas de
  photo libre → illustration), Arabian Tea House et Tasca côté restos ; retiré à Aura Skypool et SALT
  (1 seule source). Signal restos faible (#dubaifood = comptes de reprise). Le plafond TikTok du script
  (0,45 $) était sous le minimum Apify (0,50 $) : corrigé, et choix `reseaux` pour relancer un seul réseau.
  Prix à confirmer (`a_verifier`) : Burj Khalifa, aquarium, Al Shindagha, Etihad, mosquée de Jumeirah,
  Dubai Frame, The View, Aura, Burj Al Arab, safari, mosquée Cheikh Zayed, Hatta, Miracle Garden, Ski Dubai,
  Aquaventure, Meydan. Restaurants : prix et délais estimés ; vérifier qu'Al Hadheerah et At.mosphere sont ouverts.
  Positions : Nominatim (OpenStreetMap) ; 3Fils, Kinoya, 11 Woodfire et Arabian Tea House placés à la main.
- ✅ (21/10/2026) **Page guide de Vienne** (`guides/VIE.json`), préparée en autonomie : 28 activités
  (6 tendance : KHM pour son café sous la coupole, salle d'apparat de la Bibliothèque nationale, maison
  Hundertwasser, Karlskirche, canal du Danube, Palmenhaus et maison des papillons ; match du Rapid), 18 restaurants
  (note pondérée, C = 4,39, 860 restaurants lus via Wanderlog ; Michelin 2026 : Steirereck et Amador 3 étoiles,
  Konstantin Filippou 2 étoiles, JOLA 1 étoile, Mochi et Chez Bernard Bib Gourmand), 5 quartiers. Saisonniers :
  marché de Noël (13 nov.-26 déc. 2026), Schweizerhaus (mi-mars à fin oct.), Wachau en bateau (avril-oct.),
  baignade (été). Musée Sissi fermé jusqu'au 18/11/2026 (noté dans la fiche).
  Réseaux sociaux (Apify, 21/10, après rechargement du compte) : Demel (3 sources, ~30 citations) remplace
  Ilona Stüberl (aucune), Chez Bernard (2 sources) remplace Tian Bistro (aucune), Palmenhaus et papillons
  (3 sources) remplace la Maison de la Musique (aucune). Tendance restaurants : Café Central, Demel, Figlmüller,
  Chez Bernard, Das LOFT. Écartés malgré le buzz : Café Sacher (note 3,9), Onyx (TikTok seulement).
  Pièges relevés : vendeurs de concerts déguisés en Mozart (déjà dans la fiche concert), file chez Demel.
  Prix confirmés : Schönbrunn (30 €, dépliant officiel 2026), Belvédère (23 €), Hofburg (20 €). Les autres sont
  marqués `a_verifier`. Restaurants : prix et délais estimés, à vérifier.
- ✅ (19/10/2026) **Page guide de Bordeaux** (`guides/BOD.json`), préparée en autonomie : 24 activités
  (3 tendance : miroir d'eau, Vieux Bordeaux et Grosse Cloche, Chartrons ; match de l'UBB, rugby), 18 restaurants
  (note pondérée, C = 4,39, 488 restaurants lus via Wanderlog ; Michelin 2026 : Pressoir d'Argent et Maison
  Nouvelle 2 étoiles, Gabriel, Cent 33 et Soléna 1 étoile, Mets Mots Bib Gourmand), 5 quartiers.
  Réseaux sociaux : TikTok n'a rien rendu cette fois, signal faible (Instagram, YouTube, Reddit) → peu de badges.
  Écartés : tour Pey-Berland (fermée jusqu'à nouvel ordre, foudre), musée des Beaux-Arts (travaux), Girondins
  (descendus en National 2). Flèche Saint-Michel rouverte en juin 2026 (avril à octobre).
  Prix à confirmer (`a_verifier`) : Cité du Vin, Bassins des Lumières, flèche Saint-Michel, Grand-Théâtre, musées
  (Aquitaine, CAPC, MADD, Muséum, Vin et Négoce), croisière, École du vin, UBB, Saint-Émilion, Pilat, Médoc.
  Photos des restaurants : surtout des photos d'illustration (seule La Tupina a une vraie photo libre).
- ✅ (19/10/2026) **Page guide de Londres** (`guides/LON.json`), préparée en autonomie : 28 activités
  (4 tendance : Horizon 22, Camden, Primrose Hill, St Dunstan in the East), 18 restaurants (note pondérée,
  C = 4,53, ~1 900 lieux lus via Wanderlog ; Michelin 2026 : The Ledbury et Sketch 3 étoiles, Brat et St. John
  1 étoile, Padella, BAO, Kiln et Berenjak Bib Gourmand), 5 quartiers. Prix convertis à 1 £ ≈ 1,15 €.
  Réseaux sociaux : TikTok n'a rien renvoyé ce jour-là (Instagram, YouTube et Reddit seulement).
  Prix à confirmer (`a_verifier`) : abbaye de Westminster, Tour de Londres, Tower Bridge, Saint-Paul,
  London Eye, Churchill War Rooms, Greenwich, Kew, studios Harry Potter, comédie musicale, bateau, Arsenal, Windsor.
  Fish and chips : The Golden Hind (institution, note 4,3 seulement ; Poppies écarté, 4,1-4,2).
- ✅ (19/10/2026) **Page guide de Lisbonne** (`guides/LIS.json`), préparée en autonomie : 27 activités
  (5 tendance : MAAT, LX Factory, belvédères de Senhora do Monte et Santa Luzia, Pilier 7), 18 restaurants
  (note pondérée, C = 4,42, 852 restaurants lus via Wanderlog ; Michelin 2026 : Belcanto et Fifty
  Seconds 2 étoiles, Encanto et Sála 1 étoile, Pigmeu et Canalha Bib Gourmand), 5 quartiers.
  Écartés car fermés : ascenseur de Santa Justa et funiculaires de la Glória, de Bica et du Lavra
  (arrêtés depuis l'accident de 2025), musée de l'Azulejo et musée d'Art ancien (travaux).
  Prix confirmés sur les sites officiels : château (17 €), Padrão (10 €), Cristo Rei (10 €), fado (23 €).
  Prix à confirmer (`a_verifier`) : Hiéronymites, tour de Belém, MAAT, Océanarium, Carmo, Gulbenkian,
  Pena, Cascais, croisière, Pilier 7, Benfica, téléphérique, surf, arc de la rue Augusta.
  Restaurants à surveiller : Casa do Alentejo et Taberna da Rua das Flores (très connus mais note 4,2).
- ✅ (18/10/2026) **Page guide de Varsovie** (`guides/WAW.json`), préparée en autonomie (le
  propriétaire ne connaît pas la ville) : 26 activités sans activité « manger » (3 tendance : Varso
  Tower, jardin de la BUW, musée du Néon), 18 restaurants (note pondérée, C = 4,51, notes Google
  lues via Wanderlog), 5 quartiers. Musée Chopin écarté (fermé toute l'année 2026).
  Recoupé ensuite avec TikTok, Instagram, YouTube et Reddit (Apify, ~2 $) : Bar Bambino et Lekko
  entrent, Prasowy et Vege Miasto sortent (le match du Legia, retiré par erreur, est remis : un match du club populaire dans chaque ville), badges « Tendance » limités aux lieux
  vus sur 2 sources. À revoir : Babka (cuisine polonaise, Koneser, très partagée mais pas de note
  fiable), Włoski Strajk (risque d'expulsion du local).
  Prix à confirmer sur place (`a_verifier`) : tour Sainte-Anne, terrasse du Palais de la Culture,
  musée d'art moderne, visite Nysa.

- ✅ (18/10/2026) « Rechercher » fait défiler jusqu'aux résultats (iPhone : la carte puis la liste ;
  PC : la liste), un testeur croyait que le bouton ne faisait rien.
- ✅ (17/10/2026) « Où ? » : on tape une ville ou un pays (sans se soucier des accents), liste de
  suggestions avec drapeaux (un pays montre aussi ses villes), croix pour revenir à « N'importe où ».
- ✅ (17/10/2026) Point 15, dates et durée : les dates passent avant la durée ; encadré « On cherche
  l'aller-retour le moins cher entre le 2 et le 7 nov., pour la durée que vous choisissez » tant
  que la durée n'est pas choisie, puis phrase récap au-dessus de « Rechercher » ; case « Partir et
  revenir à ces dates exactes » (aller-retour avec une période seulement) : aller le 1er jour,
  retour le dernier, durée cachée.
- ✅ (16-17/10/2026) Circuit « Mon voyage » de Barcelone en 5 étapes : Vol → Activités → Restos →
  Hôtel → Réserver ; flèche de retour ; 18 restaurants (3 gammes, badges, photos libres) ;
  Chök et Mirablau ajoutés aux activités ; carte avec seulement les lieux choisis ; hôtels dans
  toute la ville ; transports à pied dans la fiche hôtel ; noms des rues sur la carte.
- ✅ (17/10/2026) Accueil : formule « Vol + Activités + Restos + Hôtel = le prix total » à la place
  des 4 cases (qui ressemblaient à des boutons).
- ✅ (17/10/2026) Recherche : une ville n'apparaît que si un séjour a la durée choisie (avant,
  Koutaïssi sortait avec 4 nuits pour « une semaine »). Les suggestions « Moins cher : 4 nuits »
  restent sous le résultat principal.
- ✅ Site statique + carte + liste + filtres, mise à jour quotidienne (GitHub Actions)
- ✅ Carte en français, design refait (mobile d'abord)
- ✅ Prix « vu il y a X jours », préférence pour les prix récents
- ✅ Vérification du prix en direct au clic (Vercel + Ignav) et réservation sur Kiwi.com
- ✅ Barre de recherche (option A) : aller-retour / aller simple, où (facultatif), quand
  (facultatif, 12 mois), nuits ; suggestions d'autres durées moins chères ; vérification en
  direct des deux vols ; section « Les meilleures affaires » retirée
- ✅ Une seule recherche pilote toute la page : carte + liste suivent l'aller-retour / aller simple
  (prix total A/R sur la carte), durée choisie à l'arrivée (1 nuit / court séjour / semaine / plus,
  mémorisée), pays + tri au-dessus des résultats ; anciens filtres mois/budget retirés
- ✅ « Où ? » : pays (ordre alphabétique) puis ville facultative
- ✅ Fiches « donner envie » pour les 88 villes (photo, texte vendeur, météo du mois, durée de vol)
- ✅ Carte refaite avec MapLibre seul (points fixes au zoom, couleurs du site)
- ✅ Barre des mois au-dessus des destinations (quand « Quand ? » est vide) : meilleur prix de
  chaque mois, on touche un mois ou on glisse la liste pour changer de mois sans toucher aux
  réglages. Utilise seulement les prix déjà repérés (aucune recherche en direct en plus).
