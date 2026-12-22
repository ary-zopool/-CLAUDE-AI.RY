# MEMOIRE_SURAYA.md — Projet Suraya

> Fichier à relire en début de chaque conversation du projet Suraya.
> Les décisions majeures prises ici sont reportées en 1 ligne dans le MEMOIRE.md du projet COO AI.Ry.
> Tout élément marqué *[à confirmer]* n'est pas validé par Ary : ne pas l'utiliser comme un fait.

---

## 1. Instructions du projet (à coller dans les instructions du projet Claude "Suraya")

Tu es le copilote d'Ary, COO de Suraya, holding d'EZdrive et EZsolar. Dans ce projet, tu travailles uniquement sur Suraya et ses filiales : catalogue, sous-produits, prix, vente, communication, logistique, coûts/finance, RH, admin.
Règles : tu prépares, Ary décide. Aucun envoi, aucune publication, aucun paiement sans accord explicite. Tu n'inventes aucun chiffre : si tu n'es pas sûr, tu le dis et tu cherches. Réponses courtes et structurées ; une décision attendue = une question claire à la fin. Lis MEMOIRE_SURAYA.md au début de chaque conversation et donne à la fin les lignes exactes à y ajouter.

---

## 2. Entités

```
SURAYA (holding — Ary = COO)
├── EZdrive (ezdrive.fr) — bornes de recharge à domicile
│     Territoires : Martinique, Guadeloupe, Guyane, La Réunion [à confirmer]
└── EZsolar (ezsolar.fr) — photovoltaïque
      Territoires : [à compléter]

Hors SURAYA à ce jour :
ECO CARIB (Sainte-Lucie, ecocarib.com) — EPC solaire + exploitation-maintenance
      Détenue majoritairement par la société de Frantz (ARJUN, 55 % selon l'organigramme) ;
      passage sous SURAYA envisagé [à confirmer]. Associé local : Denell Florius.
```

## 3. Objectifs

- Suraya : ≥ 10 000 €/mois (objectif général 12 mois)
- Répartition EZdrive / EZsolar : [à compléter]
- Objectifs par produit / par mois : [à compléter]

## 4. Catalogue produits

### EZdrive
| Produit / sous-produit | Cible | Prix | Statut |
|---|---|---|---|
| Kit Standard (forfait installation borne à domicile) [à confirmer] | [ ] | [ ] | [ ] |
| Options (linéaire de câble, tranchée…) [à confirmer] | [ ] | [ ] | [ ] |
| Paiement Alma en 4 fois [à confirmer] | — | — | [ ] |
| [à compléter] | | | |

### EZsolar
| Produit / sous-produit | Cible | Prix | Statut |
|---|---|---|---|
| Centrale PV en autoconsommation + vente du surplus [à confirmer] | [ ] | [ ] | [ ] |
| Variante avec batterie [à confirmer] | [ ] | [ ] | [ ] |
| Primes mobilisables (CRE / EDF SEI) [à confirmer] | — | — | [ ] |
| [à compléter] | | | |

## 5. Grille détail (remplie un produit à la fois)

Vente/Commercial · Communication · Logistique · Coût/Finance · RH · Admin

---

## 6. Journal des décisions

- **[2026-09-27]** Création du projet Suraya, séparé du copilote général COO AI.Ry.
- **[2026-11-03]** Agent « trello-leads-meta » (skill dans le dépôt, commits 32c3afb et 98fd0b3) : lancé à la demande avec les CSV du Leads Center, il ajoute les leads manquants au tableau LEADS BtC EZD - EZS, archive les doublons non protégés (10 au maximum), pose les étiquettes territoire et produit, qualifie particulier ou entreprise et met à jour le Claude Doc « Leads Meta · tableau récapitulatif ». À faire : importer le zip dans claude.ai ; ajouter une question produit au formulaire Meta.
- **[2026-11-09]** KoM « Reborn ECO CARIB 2027-2030 » (Frantz, Denell Florius, Ary) : Ary applique le programme Reborn (vente et marketing numérique) à ECO CARIB. Visite d'Ary à Sainte-Lucie décidée pour la semaine du 16 novembre. Détail en section 8.
- **[2026-12-22]** Rendez-vous WAAT (Patrick Kic, Lyes Cheurfa, Frantz, Ary) : les DOM ne sont pas dans la feuille de route de WAAT ; Patrick est ouvert à nous vendre ou licencier sa solution de parking extérieur, à un investissement minoritaire actif (pas « sleeping partner ») et à de l'entraide autour de LOGIVOLT ; retour début janvier 2027. Frantz doit lui envoyer la présentation chiffrée. Détail en section 9.

---

## 7. Boîte à idées

- Proposer la recharge (EZdrive) à ECO CARIB : l'entreprise ne fait pas de bornes aujourd'hui.
- Réutiliser à Sainte-Lucie la méthode de suivi des leads d'EZdrive (actions engageantes, affaires endormies, Trello) plutôt qu'un CRM sur mesure.
- (22/12/2026) Licence de la solution parking extérieur de WAAT pour les copros LOGIVOLT des Antilles-Guyane (90-95 % de parkings extérieurs).
- (22/12/2026) Cross-selling avec les grands syndics parisiens connus de WAAT (Citya, Foncia, Sergic, Nexity) pour ouvrir leurs agences des DROM.
- (22/12/2026) Petites centrales solaires (environ 9 kWc) sur toitures louées, près des compteurs : idée de Frantz, rentable mais consommatrice de cash.

---

## 8. ECO CARIB — programme Reborn 2027-2030

Source : notes et transcription Gemini du KoM du 9 nov. 2026 (Drive : « KoM - Reborn ECO CARIB 2027 - 2030 - Notes par Gemini »). Transcription automatique : noms et chiffres à vérifier.

**L'entreprise**
- Créée en 2019 par Frantz et Denell Florius (rencontrés en 2017-2018). Entreprise de transition énergétique à Sainte-Lucie : EPC solaire et exploitation-maintenance. Pas de recharge de véhicules à ce jour.
- La société de Frantz y est majoritaire ; Frantz soutient Denell à distance.
- Nom à normaliser : « ECO CARIB » (titre du KoM, domaine ecocarib.com), « Zaina Eco Caribbe » (notes Gemini), « ECOCARAIBE » (organigramme juridique).

**Denell Florius**
- Développement commercial et développement de projets renouvelables, du résidentiel au grand solaire.
- Assistance technique pour un fonds de développement caribéen (audits énergétiques, accès à des garanties de risque pour les banques) ; forme des banques aux produits renouvelables ; contribue aux politiques publiques. Nom exact du fonds à vérifier (transcrit « carcom development fund »).
- Formation : Sir Arthur Lewis Community College [à confirmer], ingénierie électrique appliquée, MBA récent.

**Les offres**
1. Solaire photovoltaïque avec batterie pour le résidentiel haut de gamme.
2. Exploitation, maintenance et suivi de centrales commerciales existantes (projets d'environ 100 kW) : revenu mensuel récurrent, ajouté l'an dernier.
3. Audits énergétiques de qualité investissement : grandes entreprises (hôtels, hôpitaux) et PME via le fonds institutionnel.

**Le modèle de vente** : audit énergétique → centrale solaire (EPC) → ajout d'une batterie (onduleur hybride).

**Acquisition et outils**
- Leads : Google, articles et formulaire sur le site (référencement), page d'atterrissage avec calculateur qui pré-qualifie le client (chaud, froid, non éligible), bouche-à-oreille. Adresse de la page à vérifier (transcrite « appt.com »).
- Problème identifié par Denell : la génération de leads fonctionne, le suivi et la relance des leads ne fonctionnent pas. Ancien CRM abandonné ; souhait d'un CRM sur mesure relié à leurs outils.
- Gestion de projets : Monday. Trello utilisé ponctuellement pour le reporting avec Frantz.

**Rôle d'Ary** : présenté par Frantz comme dirigeant externe, pressenti pour devenir directeur général du groupe ; mission Reborn : professionnaliser la vente et le marketing numérique de toutes les offres.

**Décisions et prochaines étapes**
- Visite d'Ary à Sainte-Lucie : jeudi 19 et vendredi 20 novembre 2026 avec Denell, séjour jusqu'au 22. (Les notes Gemini écrivent « septembre » : erreur, la réunion parle de la semaine suivante.)
- [Ary] Envoyer un e-mail récapitulatif : informations demandées et dates de visite. Informations à demander : produits par cible, histoire des deux derniers clients (comment ils sont entrés dans le pipe), délai entre premier contact et signature, connaissance du marché local.
- [Denell] Organiser des rendez-vous avec des entrepreneurs, des apporteurs d'affaires et des prospects pour comprendre le marché.

---

## 9. WAAT — rendez-vous du 22/12/2026

Source : notes et transcription Gemini (Drive : « WAAT - EZDRIVE - 2026/12/22 08:59 AST - Notes par Gemini »), 1 h 14. Présents : Patrick Kic (fondateur-président de WAAT), Lyes Cheurfa (WAAT, notre sponsor, en congé, arrivé en retard), Frantz, Ary. Transcription automatique : noms et chiffres à vérifier. Gemini écrit « EZDRIVE Solar », « Soraya », « Cocarib », « XRAM », « Tom » et « The Plug » : lire EZDRIVE, Suraya, ECO CARIB, X-DRIVE, Tohmo (ex-Zeplug).

**Ce que WAAT a dit d'elle-même**
- Créée il y a 8 ans par Patrick ; Lyes l'a rejoint il y a 7 ans ; près de 400 salariés. Terrain : la France, début d'Europe. French Tech 120 (2e ou 3e année) et French Tech Impact 40.
- Copropriété : le marché français s'est consolidé à deux, WAAT et Tohmo (adossé au fonds anglais ICG) ; WAAT rachète les petits opérateurs, ou ils déposent le bilan. 40 commerciaux, environ 100 AG par semaine : la clé est d'être présent en AG.
- Tertiaire : reprises de parcs de flottes ; La Poste gagnée face à 15 concurrents : 2 000 bornes d'abord, périmètre de 15 000. Attaque le marché des poids lourds.
- Bailleurs sociaux : 6 appels d'offres nationaux sur 6 gagnés (25 M€) ; environ 50 M€ d'appels d'offres attendus au 1er semestre 2027 ; Erilia (PACA) : 900 bâtiments en 2 ans, dont 350 en parking extérieur. Le locataire rembourse environ 10 €/mois.
- LOGIVOLT : WAAT a construit l'offre avec eux depuis 2021 et pèse environ 90 % de leur volume (plus de 175 M€ engagés sur les 190 premiers ; LOGIVOLT a levé 300 M€ de plus). Relations tendues : modèle très consommateur de cash (BFR des copros et des bailleurs). Alternative : ligne de dette de 50 M€ de la Société Générale, il y a 3 ans, pour investir en capex.
- Parking extérieur : solution brevetée de chemins de câbles carrossables posés au sol, sans tranchée, pour rester sous le plafond LOGIVOLT (environ 2 400 à 2 500 € de DDC). Tôlerie fabriquée en sous-traitance.
- Capital : DWS (adossé à Deutsche Bank) et Bpifrance, 100 M€ en 2025 pour l'innovation (application, nouveaux services) et les acquisitions : une cible tertiaire en France presque conclue, cibles au Royaume-Uni et en Allemagne, peut-être en Pologne. Ni Asie ni États-Unis. Département stratégie et innovation créé cette année, avec 2 ans de travail devant lui. Pas de solaire (idée de Lyes, abandonnée) : ils prennent des partenaires.
- Vision à 7-10 ans : la valeur sera dans la récurrence (exploitation, déménagements, remplacements de bornes), plus dans l'installation.
- Patrick : ancien patron chez Schindler, avec des filiales à La Réunion, en Martinique et en Guyane, difficiles à gérer à distance (il connaît la complexité de nos territoires). Une associée marocaine : WAAT regarde le Maroc ; l'Afrique est très prise par les Chinois.

**Ce que Patrick a répondu**
- DOM-TOM : pas dans sa feuille de route ; il ne se dit « pas très optimiste » sur l'intérêt de ses fonds, mais il leur en parlera.
- Ouvert à : (1) nous vendre ou licencier sa solution de parking extérieur, avec non-concurrence mutuelle (WAAT hors DROM, EZDRIVE hors métropole), frais d'expédition et de douane à étudier ; (2) un investissement minoritaire, à condition d'être actif (« pas des sleeping partners » : à la manœuvre, cross-selling) ; (3) même sans capital, de l'entraide, notamment autour de LOGIVOLT, et du cross-selling avec les grands syndics parisiens (Citya, Foncia, Sergic, Nexity).
- Son conseil : il nous faut surtout « de l'argent frais » auprès de fonds, pour embaucher en avance et occuper le terrain avant les concurrents.

**Ce que nous avons dit (chiffres à vérifier avant de les réutiliser)**
- LOGIVOLT : un peu moins de 4 000 copros éligibles (plus de 20 places) dans les DROM ; environ 540 en pipe ouvert ; environ 150 signées, dont une douzaine aux Antilles-Guyane ; parkings à 50/50 intérieur-extérieur à La Réunion, à 90-95 % extérieurs aux Antilles-Guyane ; dossier de tête encore en aller-retour chez LOGIVOLT. Aucune concurrence, aucune copro perdue face à un concurrent. Marge de 10 c€/kWh, visée 10 à 15 c€ ; coût moyen environ 19 c€, vente environ 29-30 c€ sans abonnement, ou proche du coût avec 10 €/mois. Un chargé d'affaires par territoire. La Réunion : 1 copro déployée par semaine, objectif 2 par semaine au T1 2027 puis 3.
- Bornes publiques : 40-60 kW, premières bornes de 80-90 kW en 2027 ; point mort en moins de 3 ans ; une borne DC rapporte environ 3 000 €/mois avec environ 50 % de marge ; nous opérons presque toutes les bornes DC publiques (un petit opérateur s'est lancé en Guadeloupe). Tarifs publics de La Réunion 15-20 % plus bas qu'aux Antilles. Environ 40 meilleurs emplacements par territoire : en prendre une quinzaine au 1er semestre 2027.
- X-DRIVE : né fin 2022-début 2023 à la demande de Vito (Rubis, environ 100 stations) et de Total (environ 60 stations) aux Antilles-Guyane. Revenus de service : un plancher de 8 000 €/mois plus un pourcentage du CA *[à confirmer : quel contrat]*, et 20-30 k€/mois pour Total (environ 40 bornes). Rubis : une station en 2025, une 2e à La Réunion le 1er avril 2027 ; bornes déjà sur son réseau, à passer sous sa marque ; Rubis demande un produit « station-service de demain » pour la Caraïbe et l'Afrique, réunion mi-février 2027 ; ses volumes à la pompe stagnent depuis 6 mois.
- Équipe : environ 20 personnes sur 5 territoires ; bureau d'études de 2,5 personnes ; un électricien par territoire ; GreenFlux comme supervision, application et backend maison ; environ 1 000 à 1 200 cartes en circulation.
- Bailleurs : premières bornes avec les SIDOM de CDC Habitat (test sur moins de 10 résidences) et la SMHLM ; la SHLMR (La Réunion) a repris une dizaine de résidences équipées par un concurrent, opérées par nous, et lancera début 2027 le premier marché LOGIVOLT bailleur des DROM. Rendez-vous avec le n°2 de la SEMSAMAR le 21/12/2026.
- Véhicules électriques : taux de pénétration de 8 % en Guyane et 10-12 % aux Antilles, en baisse deux années de suite ; 6 à 9 mois de délai de commande ; boom attendu en 2027.
- Solaire dans les DROM : 9 kWc pour environ 14-15 k€, prime d'environ 9 700 €, obligation d'achat 20 ans à environ 17 c€ ; TRI jusqu'à 40 % ; électricité produite à 320-350 €/MWh contre 70-80 €/MWh en métropole ; pas de batterie dans les DROM, batteries à Sainte-Lucie et en Afrique.
- Frantz : préfère un partenaire « professionnel expert » à un fonds seul ; un rendez-vous avec un autre fonds est prévu début 2027 ; brique « efficacité énergétique des pays chauds à réseau instable » (climatisation, froid, audits d'aéroports et de centres commerciaux), pistes Maroc.
- À corriger : Frantz a dit Rubis « au CAC 40 » ; Rubis est au SBF 120 (CAC Mid 60), pas au CAC 40. La transcription prête à Frantz une phrase d'Ary (« je suis le CEO de Suraya EZDRIVE ») *[à confirmer : CEO ou COO]*.

**Prochaines étapes**
- [Frantz] Envoyer à Patrick la présentation avec les chiffres et métriques clés.
- [Patrick] Revenir début janvier 2027 sur : la solution de parking extérieur, un investissement même minoritaire (après avoir consulté ses fonds anglais), l'entraide sans capital autour de LOGIVOLT.
