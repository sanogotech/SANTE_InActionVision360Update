
# Portail Santé 360

Portail web en français sur la santé intégrative : plantes africaines et mondiales, alimentation, massage, sommeil, marche et spiritualité. Chaque fiche donne une quantité, une durée et des précautions.

> **Avertissement.** Ce portail informe. Il ne remplace ni un diagnostic, ni un traitement prescrit, ni une consultation. Faites relire le contenu par un médecin ou un pharmacien avant de le diffuser.

## Contenu

| Page | Ce qu'on y trouve |
| --- | --- |
| Accueil | Conseils pour 10 besoins courants, les 10 axes, les règles de base |
| Plantes et huiles | 157 fiches avec recherche et filtres |
| Recettes et dosages | 26 préparations étape par étape, portions réglables |
| Programme 28 jours | 4 étages, 24 étapes à cocher, journée type, plan de marche |
| Massage et acupression | 10 zones et 9 points sur un schéma du corps |
| Sommeil et stress | Guide de respiration de 5 minutes, routines |
| Alicaments et détox | Assiette 360, menus de la semaine, soutien des organes |
| Spiritualité et sagesse | Roqya, dhikr, invocations, proverbes |
| Sécurité | Urgences, interactions, produits à éviter, sources |
| Encyclopédie | Les 350 entrées des deux PDF d'origine |

## Utilisation

Ouvrez `portail-sante-360.html` dans un navigateur récent. Il n'y a rien à installer.

- **Hors connexion :** le portail fonctionne. Seules les polices Google sont remplacées par celles de l'appareil.
- **Coches du programme :** elles restent dans le navigateur de l'appareil. Rien n'est envoyé.
- **Mise en ligne :** déposez le fichier chez un hébergeur de pages statiques, en le renommant `index.html`.

## Fichiers

```
portail-sante-360/
├── README.md
├── portail-sante-360.html   le portail complet, en un seul fichier
└── source/
    ├── old.txt              49 fiches issues des PDF
    ├── new.txt              68 ajouts
    ├── maj40.txt            40 nouveautés
    ├── data.js              besoins, recettes, programme, massage, menus, sécurité, sources
    ├── enc.json             les 350 entrées de l'encyclopédie
    ├── tpl.html             mise en page, styles et fonctions
    └── build.py             assemble le tout
```

## Modifier le portail

1. Modifiez un fichier du dossier `source/`, jamais le HTML final : il est réécrit à chaque assemblage.
2. Lancez `python3 source/build.py` (Python 3, sans module à installer).
3. Ouvrez le HTML et vérifiez le résultat.

Le script peut afficher `DUP` devant un nom : il signale une ressemblance avec l'encyclopédie, ce n'est pas une erreur.

### Ajouter une fiche

Ajoutez une ligne à `maj40.txt`, avec 9 champs séparés par `|` :

```
Nom|Nom latin|catégorie|niveau|Usage|Quantité|Durée|Précautions|origine
```

- **Catégorie :** `huile`, `aliment`, `afrique`, `monde`
- **Niveau :** `A` aliment courant, `B` plante traditionnelle, `C` recherche, `D` prudence
- **Origine de la quantité :**
  - `ema` : Agence européenne des médicaments
  - `etude` : étude clinique
  - `ref` : repère de santé
  - `alim` : portion alimentaire
  - `trad` : usage traditionnel, dose non validée
  - `externe` : usage externe
  - `notice` : notice du produit
  - `avis` : avis médical

## Règles de contenu

- Une dose sans validation est signalée comme telle. On n'invente pas de chiffre.
- Chaque fiche a une durée et des précautions.
- Pas de purge, d'argile à avaler, ni de tisane d'artemisia contre le paludisme.
- Une plante non identifiée n'a pas de fiche. À confirmer par un botaniste : Ntongué, Niaman, Sidjan, Tabacoumba, Nonchikou, cocoman, Nep Nep et les racines de kobi.

## Sources

- Les deux documents du projet : *PanaceeMondeSante.pdf* et *SanteParLesPlantesRemèdesAfricainsMonde.pdf*.
- Agence européenne des médicaments, OMS, NHS, Anses, NCCIH, Mayo Clinic et études publiées. Les liens sont en bas de la page Sécurité.

Les doses marquées « Agence européenne » ont été vérifiées en ligne en décembre 2026, sauf celle du séné. Les autres quantités sont surtout des portions ou des usages courants, à faire relire.
