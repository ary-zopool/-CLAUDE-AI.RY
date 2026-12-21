---
name: reporting-btoc-trello
description: Produit le rapport d'activité d'un commercial (Medy, Florence, Cyril, Bastien, Simon) ou de Nelliana (leads Meta Martinique) sur le tableau Trello « LEADS BtC EZD - EZS » : réactivité, avancement, stock non traité, comparatif équipe.
---

# Reporting BtC Trello

Rapport d'activité par commercial sur le tableau Trello « LEADS BtC EZD - EZS » (https://trello.com/b/zu4iUgeM/leads-btc-ezd-ezs). Livrable : un Claude Doc, un chapitre par personne, synthèse comparative en tête. Réponds en français, ton factuel, sans jugement de personne : on mesure l'usage du tableau, pas la performance commerciale.

## Avant de lancer : poser les questions (AskUserQuestion, max 4 par appel)

1. Personnes et territoires (par défaut : Nelliana, Medy et Florence = Martinique ; Cyril et Bastien = Guadeloupe + Guyane ; Simon = La Réunion). Règle propre à Florence : on ne calcule que ce qu'elle a fait sur le tableau (ses actions) et les cartes sur lesquelles elle est taguée comme membre, avec focus Martinique et sa colonne « Pour Florence » ; pas de stock du territoire. Règle propre à Nelliana (marketing et vente BtC Martinique, décision du 20/12/2026) : elle prend EN PREMIER les leads Meta de Martinique (colonne Meta, étiquette MARTINIQUE), puis les passe à Florence ou Medy ; le stock Meta Martinique non traité lui est imputé.
2. Colonnes. Défaut : les 6 communes = Formulaire devis (« A CONTACER (leads direct site internet) »), Meta (« A contacter (Leads ADS MÊTA) »), 1er contact, Documents envoyés, Documents reçus, Devis envoyé. Colonnes perso : « Pour Florence » (Florence), « Pour Cyril » (Cyril), « B2B Simon (1er contact) » (Simon).
3. Rattachement : par interactions de la personne (défaut), par territoire seul, ou par membre de carte.
4. Période (défaut : du 4 au 27 nov. 2026 pour comparer à périmètre égal) et format (1 doc, 1 chapitre par personne).

Si plusieurs personnes ont le même territoire (Nelliana, Medy et Florence ; Cyril et Bastien), faire un rapport par personne + un comparatif (recouvrement : cartes touchées par plusieurs, par aucun).

## Méthode de calcul

- Définition d'interaction : TOUTE action de la personne sur la carte (commentaire, déplacement, ajout/retrait de membre, échéance, checklist, pièce jointe). Ne jamais se limiter aux ajouts de membre (erreur déjà commise : 97 % de cartes non touchées au lieu de 80 %).
- Noms d'auteur dans l'activité du tableau : « Medy SAINTE-CROIX », « Florence LAMPLA », « Cyril LE CUNFF », « Bastien Perdreau », « Colles Simon », « TECHEL Nelliana ». Florence n'a que peu d'événements sur le tableau (17 entre le 3 et le 27/11, sur 10 cartes) : vérifier son activité réelle avant de conclure.
- Source des interactions : activité du tableau (trelloReadBoard `list_activity`, 100 événements par page, pagination par `cursor`). Si la pagination échoue (404 « Attachment not found » sur une pièce jointe supprimée), relancer avec un filtre `type` excluant ADD_ATTACHMENT et le signaler : les interactions limitées à une pièce jointe peuvent manquer.
- Date de création d'une carte = 8 premiers caractères hexadécimaux de son ObjectId (secondes Unix). Les événements createCard sont attribués au compte d'Ary (automatisations, imports) : ne pas les compter comme interactions.
- Nouvelle carte = créée depuis le début de période. Délai = première interaction de la personne − création.
- Territoire = étiquettes de carte MARTINIQUE, GUADELOUPE, GUYANE, REUNION. Cartes sans étiquette = non rattachées (les signaler).
- Stock sans interaction = cartes des colonnes Formulaire devis et Meta jamais touchées par la personne ; donner la part créée il y a plus de 7, 14 et 30 jours. Cartes sans activité depuis 7 jours ou plus dans Documents envoyés et Devis envoyé = relances possibles. Non calculé pour Florence. En Martinique, le stock de la colonne Meta est imputé à Nelliana ; celui de la colonne Formulaire devis à Medy et Florence.
- Indicateurs propres à Nelliana (cartes Meta étiquetées MARTINIQUE) : cartes entrées sur la période, part touchée par Nelliana, délai médian création → première action de Nelliana, part touchée en moins de 24 h, cartes sans aucune action depuis plus de 48 h, cartes passées ensuite à Florence ou Medy (déplacement vers « Pour Florence » ou ajout de Florence / Medy comme membre, ou première action de Florence / Medy après celle de Nelliana).
- Mouvements de colonne : compter les updateCard avec listBefore et listAfter (ne pas compter tous les updateCard comme des déplacements).
- Lecture à partir des cartes complètes (trelloReadCard `list_by_board`), sorties volumineuses à enregistrer dans des fichiers et à analyser avec `python3 -I`.

## Contenu du doc

1. Synthèse comparative : tableau Personne | Cartes suivies | Nouvelles | Touchées | Délai médian | Touchées en moins de 24 h | Stock sans interaction | dont plus de 7 jours, puis 3 constats.
2. Périmètre et méthode (tableau des choix + limites).
3. Un chapitre par personne : phrase de tête avec le chiffre clé, tableau par colonne (y compris sa colonne perso), mouvements de colonne, jours d'activité, stock. Pour Florence : uniquement ses actions sur le tableau (cartes touchées, mouvements, délai sur les nouvelles cartes qu'elle a touchées) et les cartes où elle est taguée comme membre ; pas de stock ; détailler sa colonne « Pour Florence » (cartes touchées, non touchées). Pour Nelliana : les indicateurs propres ci-dessus, centrés sur la colonne Meta Martinique, et le passage de relais vers Florence et Medy.
4. Points à clarifier (cases à cocher) et 3 indicateurs hebdomadaires : part des nouvelles cartes touchées en moins de 24 h ; cartes d'entrée sans interaction depuis plus de 7 jours ; cartes à relancer en Documents envoyés et Devis envoyé.

Créer le doc d'abord (titre, ligne de date, une section en attente par chapitre), l'ouvrir, puis remplir une section par appel.

## Pièges à signaler dans les limites

- Les cartes Meta sont souvent créées par lots d'import : la date de création est celle de l'import, pas du lead. Cela pèse directement sur le délai de Nelliana.
- Absence d'une personne sur une semaine (Medy : semaine du 23/11) : biaise les cartes créées alors.
- Calculer par territoire et non sur tout le tableau : le rapport Medy tous territoires donnait 14 %, contre 49 % sur la seule Martinique.
- Nelliana, Medy et Florence partagent la Martinique : ne pas additionner leurs stocks, qui portent sur les mêmes cartes.
- « Taguée » = membre de la carte. Les @mentions dans les commentaires ne sont pas lisibles dans l'export des cartes (commentaires vides) : à vérifier carte par carte si besoin, et à signaler comme limite.
- Les déplacements vers une colonne de tri (B2B Simon) gonflent le taux de cartes touchées : donner aussi le taux hors colonne perso.
- Un contact hors Trello (téléphone, WhatsApp, CRM) n'apparaît pas.
- Vérifier les totaux (somme des colonnes, somme des mouvements) avant d'écrire : deux chiffres ont déjà dû être corrigés.
