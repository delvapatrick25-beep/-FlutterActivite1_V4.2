# Activité 4.2 - Magazine Infos (Version structurée)

Deuxième version de l'application **Magazine Infos** réalisée dans le cadre du cours **Développement Mobile** (niveau intermédiaire).

## Description

Application mobile présentant les informations d'un magazine numérique avec une interface d'accueil enrichie et modularisée en plusieurs widgets personnalisés.

## Fonctionnalités

- AppBar avec titre centré "Magazine Infos", icône menu et icône recherche
- Image principale du magazine
- PartieTitre : titre principal et sous-titre du magazine
- PartieTexte : paragraphe descriptif présentant le magazine
- PartieIcone : trois actions (TEL, MAIL, PARTAGE) avec icônes et libellés en rose
- PartieRubrique : deux images de rubriques côte à côte avec bords arrondis

## Architecture

- `MonAppli` (StatelessWidget) : configuration générale via MaterialApp
- `pageAccueil` (StatelessWidget) : écran principal composé de plusieurs widgets
- `PartieTitre` (StatelessWidget) : affiche le titre et le sous-titre
- `PartieTexte` (StatelessWidget) : affiche le paragraphe descriptif
- `PartieIcone` (StatelessWidget) : affiche les trois icônes d'action
- `PartieRubrique` (StatelessWidget) : affiche les deux images de rubriques

## Technologies

- Flutter SDK
- Dart
- Material Design
- Widgets personnalisés StatelessWidget

## Captures d'écran

*(À ajouter)*
