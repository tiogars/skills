---
name: tiogars-ux
description: UX design skills and knowledge for Tiogars's projects.
---

# Tiogars UX Skills

L'objectif est de regroupé l'ensemble des compétences et connaissances en design UX pour les projets de Tiogars.

## Organisation

Les composants UX doivent être organisés de manière cohérente pour faciliter la navigation et l'expérience utilisateur. Cela inclut la structuration des pages, la hiérarchisation des informations et l'utilisation de modèles réutilisables.

Au premier niveau de rangement, on doit retrouver les domaines de données métiers. Puis les sous-dossiers permettant d'organiser par type de composant UX comme décrit ci-dessous.

Les sous-dossiers suivants permettent d'identifier facilement les différents types de composants UX et de structurer le projet de manière cohérente :

- components
  - buttons
  - cards
  - fields
  - lists
  - logos
- contexts
- forms
- hooks
- pages
- prints
- routes
- themes

## Thèmes ou charte graphique

Faire en sorte que les thèmes et la charte graphique soient appliqués de manière cohérente à l'ensemble des composants et pages du projet. Cela inclut la définition des couleurs, typographies, espacements et autres éléments visuels réutilisables.

L'objectif est que l'ensemble des composants et pages du projet respecte une identité visuelle cohérente et harmonieuse, facilitant ainsi l'expérience utilisateur et la reconnaissance de la marque.

Il faut également faciliter la déclinaison des thèmes en isolant les variables et styles réutilisables, afin de pouvoir adapter facilement l'apparence du projet selon les besoins.

## Logo des applications web

Lors de la réalisation d'une application web, proposer un logo cohérent avec son identité visuelle et lisible même en petite taille.

Décliner et intégrer ce logo comme icône de l'application : fournir un favicon adapté aux navigateurs, notamment un fichier ICO contenant des tailles 16 × 16 et 32 × 32, et le référencer dans le HTML. Si l'application est installable, déclarer également dans son manifeste des icônes PNG adaptées, notamment en 192 × 192 et 512 × 512, et référencer ce manifeste dans le HTML.

Vérifier l'affichage du logo dans un onglet de navigateur et dans la barre des tâches Windows, notamment lorsque le site ou l'application installée y est épinglé.

## Affichage de la stack technique

Lorsque l'application est une application web affichable en mode desktop, le bas de page doit afficher la stack technique utilisée pour le projet, afin de fournir une vue d'ensemble des technologies et bibliothèques intégrées.

## Références au dépôt GitHub

Lors de la conception d'une application web, intégrer dans son interface deux liens clairement identifiés et accessibles, par exemple dans le pied de page ou le menu d'aide :

- « Dépôt GitHub » vers le dépôt associé à l'application : `https://github.com/<propriétaire>/<dépôt>`.
- « Signaler un problème ou proposer une amélioration » vers les issues de ce même dépôt : `https://github.com/<propriétaire>/<dépôt>/issues`, afin de recueillir les retours des utilisateurs, les bugs et les demandes de fonctionnalités.

Utiliser l'URL réelle du dépôt du projet, sans conserver les valeurs d'exemple. Si elle n'est pas connue, la demander avant d'intégrer les liens. Vérifier que les deux liens sont accessibles au clavier, fonctionnent sur mobile comme sur desktop et pointent vers le bon dépôt et ses issues.

Référencer également le dépôt et ses issues dans la documentation du projet ; ces liens ne remplacent pas ceux de l'interface. Pour un dépôt privé, vérifier que les utilisateurs visés disposent des droits d'accès nécessaires.

## React

En React, il faut maintenir ces principes :

- Utiliser des composants fonctionnels et des hooks pour gérer l'état et les effets secondaires.
- Utiliser les arrow functions pour définir les composants fonctionnels.
- Définir des props claires et typées pour chaque composant afin de garantir la réutilisabilité et la maintenabilité.

### Dépendances

Voici les dépendances préférées si besoin d'implémenter des fonctionnalités React :

- @emotion/react
- @emotion/styled
- @mui/icons-material
- @mui/material
- @mui/x-charts
- @mui/x-date-pickers
- @mui/x-data-grid
- @mui/x-scheduler
- @mui/x-tree-view
- @reduxjs/toolkit
- react
- react-dom
- react-router-dom
- prop-types
- axios
- styled-components
- react-hook-form
- luxon
