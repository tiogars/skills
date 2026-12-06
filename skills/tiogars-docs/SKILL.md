---
name: tiogars-docs
description: Documentation for the Tiogars skill
---

# Tiogars Skill Documentation

Ce document permet de structurer de manière claire et organisée la documentation d'un projet au sein des dépôts du propriétaire tiogars.

## Structure de la documentation

Pour pouvoir être généré correctement, le projet doit suivre une structure de documentation spécifique, incluant des sections claires et des fichiers bien organisés. Cela permet de maintenir la cohérence et la lisibilité de la documentation à travers les différents dépôts.

Dans un dossier "src" ou "docs" d'un projet nommé de la forme "projet-docs", la racine doit détenir un fichier "index.md". Puis les sous-dossiers représentant les différentes sections de la documentation doivent contenir leurs propres fichiers "index.md" pour assurer une navigation cohérente et structurée.

## Sections

Voici l'ensemble des sections attendues le cas échéant pour décrire une application ou un composant :

- Introduction : Présente le projet, son objectif et son contexte.
- Installation : Fournit les instructions pour installer et configurer le projet.
- Utilisation : Explique comment utiliser le projet, avec des exemples concrets.
- API : Décrit les différentes interfaces et points d'accès du projet.
- Contribuer : Indique comment les développeurs peuvent contribuer au projet.
- FAQ : Répond aux questions fréquentes concernant le projet.
- Références : Liste des ressources et documents complémentaires.

## Publication

Proposer une publication grâce à Github actions en configurant un workflow qui automatise le processus de génération et de déploiement de la documentation. Cela permet de s'assurer que la documentation est toujours à jour et disponible pour les utilisateurs et contributeurs du projet.

Il est recommandé de définir des triggers appropriés pour le workflow, tels que les push sur la branche principale ou les pull requests, afin de garantir que toute modification de la documentation soit automatiquement prise en compte et publiée.

Utiliser Github pages pour publier la documentation générée. Cela permet de rendre la documentation accessible en ligne de manière simple et efficace, en s'appuyant sur l'infrastructure de Github pour l'hébergement et la mise à jour automatique des contenus.
