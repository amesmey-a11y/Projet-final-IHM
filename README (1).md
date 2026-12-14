# HESTIM Loan : prêt de matériel de l'école

Projet final · Interface Homme–Machine · Cycle ingénieur · Semestre S5 · HESTIM
Encadrante : Pr. Amina Aboulmira

**Équipe :** MESMEY Ange Aimé · NKOROUNA Tony · DIPANGA Edward

## Présentation

HESTIM Loan est un prototype d'interface permettant aux étudiants et aux enseignants de rechercher du matériel (caméras, kits Arduino, ordinateurs portables, vidéoprojecteurs, casques VR), de le réserver, de suivre et modifier leur réservation, et de résoudre un incident sans tout recommencer.

Il n'y a pas de vrai service : toutes les données sont fictives et simulées dans le prototype.

## Outils

| Usage | Outil |
|---|---|
| Wireframes et prototype interactif | Quant-UX |
| Logo et charte graphique | Inkscape |
| Rapport | Word |

## Ouvrir le prototype

1. **Lien en ligne (V3)** : (à ajouter)
2. **Secours local** : dossier `secours_local/`. Ouvrir le fichier `index.html` dans un navigateur, ou consulter les captures PNG des écrans dans `captures/`.

Si le lien ne fonctionne pas, utiliser le secours local.

## Tâches à tester

| Tâche | Consigne |
|---|---|
| **T1 : réserver** | « Vous devez filmer un court-métrage ce week-end. Réservez une caméra disponible du vendredi 18 au lundi 21 décembre. » |
| **T2 : gérer** | « Retrouvez votre réservation d'ordinateur portable, vérifiez son statut, repoussez le retour d'un jour, puis annulez votre réservation de kit Arduino. » |
| **T3 : incident** | T3a : réserver la Canon EOS 250D du 22 au 24 décembre (indisponible). T3b : saisir un email ou un N° étudiant invalide. T3c : réserver 10 jours (règle des 7 jours). |

Utilisateur de référence : Yassine Benali (étudiant, 3e année).

## Les écrans

| Écran | Rôle |
|---|---|
| Accueil | Choisir une catégorie et des dates |
| Résultats | Comparer, voir la disponibilité, ouvrir les détails |
| Formulaire | Saisir les informations |
| Récapitulatif | Vérifier et corriger |
| Confirmation | Numéro de réservation et statut |
| Mes réservations | Retrouver une réservation |
| Détail et modification | Consulter, modifier les dates ou annuler |
| Annulation | Confirmer l'annulation |

Variantes : résultats avec détails dépliés, indisponibilité (T3a), formulaire en erreur (T3b), règle des 7 jours (T3c), détail en modification, détail verrouillé (moins de 12 h).

## Règles métier

- R1 : 7 jours maximum par réservation.
- R2 : 2 équipements maximum en même temps par personne.
- R3 : réservation au moins 24 h avant le retrait.
- R4 : retrait et retour du lundi au vendredi, de 9h à 17h.
- R5 : modification ou annulation jusqu'à 12 h avant le retrait.
- R6 : un retour en retard bloque toute nouvelle réservation.
- R7 : Sony FX3 et casque VR réservés aux 4e et 5e années ; vidéoprojecteur réservé aux enseignants.

## Versions

| Version | Contenu |
|---|---|
| V0 | Wireframes sans charte |
| V1 | Charte appliquée, version du test initial |
| V2 | Corrections après le test initial |
| V3 | Version finale (après retest et adaptation à une autre largeur) |

## Résultats du test initial (V1)

Deux participants (P1, P2), durée d'environ 40 et 45 secondes, tous deux satisfaits. Trois problèmes relevés :

1. Les dates saisies ne correspondent pas aux dates de la réservation affichée.
2. Le bouton « Accueil » de la confirmation ne ramène pas à l'accueil.
3. Impossible de modifier les dates, l'équipement et les informations depuis le récapitulatif.

Les corrections prévues pour la V2 sont décrites dans le rapport (section 10.3).

## Contenu de l'archive

```
Gxx_PROJET_IHM.zip
├── README.md
├── Rapport_IHM_HESTIM_Loan.docx
├── 01_wireframes_et_prototype/   Export Quant-UX et références V0, V1, V2, V3
├── 02_charte/                    logo (SVG, PNG), planche des composants (SVG, PNG)
├── 03_tests/                     données brutes anonymisées, grilles de test
├── captures/                     captures originales des écrans et des tests
└── secours_local/                prototype hors ligne et notice d'ouverture
```

## Limites connues

- Effectif réduit (2 participants au test initial).
- Prototype sans base de données : la cohérence des dates entre les écrans est construite à la main.
- Les incidents T3 sont déclenchés depuis des écrans de départ dédiés.
- Adaptation à une grande largeur : à réaliser.
