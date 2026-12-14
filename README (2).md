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
| **T1 : réserver** | « Vous préparez un projet de photographie. Réservez une caméra disponible pour la période de votre choix. » |
| **T2 : gérer** | « Retrouvez vos réservations et annulez celle de l'ordinateur portable. » |
| **T3 : incident** | Défini (indisponibilité, saisie invalide), écrans dédiés prévus en V2. |

Profil de l'application : Yassine El Amrani (étudiant, Génie Informatique, campus Casablanca – Technopark).

## Les écrans

| Écran | Rôle |
|---|---|
| Accueil | Choisir une période et une catégorie |
| Résultats | Parcourir le matériel et sa disponibilité |
| Détails du matériel | Caractéristiques et « Réserver maintenant » |
| Réservation | Saisir nom, email, téléphone et date de retrait |
| Récapitulatif | Vérifier avant de confirmer |
| Confirmation | Numéro de réservation |
| Mes réservations | Retrouver et sélectionner ses réservations |
| Réservation(s) annulée(s) | Confirmer l'annulation |
| Mon profil | Informations de l'étudiant, déconnexion |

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

Deux participants (P1, P2), durée d'environ 40 et 45 secondes, tous deux satisfaits (erreurs 3/5, aides 2, ressenti 3/5). Deux problèmes relevés :

1. La recherche de matériel (écran Résultats) ne fonctionne pas.
2. Les dates saisies ne coïncident pas avec les dates affichées ensuite.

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
- Prototype sans logique de données : dates fixes, recherche non fonctionnelle.
- Barre de navigation différente selon les écrans.
- Modification des dates et écrans d'incident T3 non intégrés.
- Adaptation à une grande largeur : à réaliser.
