---
name: tiogars-seo
description: SEO and machine-readable discovery files for public web projects.
---

# Référencement des projets web publics

Lors de la réalisation ou de l'évolution d'un projet web contenant des pages publiques, préparer les fichiers de référencement et de découverte à la racine du site déployé. Adapter leur contenu au projet réel et les maintenir à jour avec les pages publiées.

## Fichiers à fournir

- `llms.txt` : présenter brièvement le site aux agents, en Markdown. Indiquer le nom du site, son objectif et les ressources publiques les plus utiles, avec des liens absolus et explicites. Suivre la proposition décrite sur [llmstxt.org](https://llmstxt.org/).
- `llms-full.txt` : fournir en un seul document une version substantielle du contenu public utile du site, avec des titres et une structure lisibles. Reprendre les informations depuis les pages faisant autorité et les actualiser avec elles ; ne pas remplacer ce fichier par une simple liste de liens.
- `robots.txt` : indiquer les règles d'exploration voulues pour les robots et ajouter l'URL absolue du sitemap avec une directive `Sitemap`. Ne pas s'en servir comme mécanisme de confidentialité ou de contrôle d'accès : les règles ne protègent pas les ressources.
- `sitemap.xml` : énumérer les URL canoniques absolues des pages publiques qui doivent être découvertes. Utiliser le format XML Sitemap, un domaine cohérent et, si `lastmod` est renseigné, une date de dernière modification réelle.

Ne pas inclure de pages privées, de données personnelles, de contenu non publié, de routes internes ni d'URL de test. N'inventer ni règles d'exploration ni dates de modification. Si le projet n'a pas de contenu public, ne pas générer de fichiers trompeurs.

## Intégration et vérification

1. Identifier le répertoire statique ou l'étape de génération utilisée par le framework pour publier les fichiers à la racine du site ; les ajouter aux sources ou les produire pendant le build selon les conventions du projet.
2. Vérifier que les fichiers générés décrivent les pages réellement publiées, avec les mêmes URL canoniques et le bon domaine.
3. Vérifier le résultat de production : demander les quatre chemins à la racine du domaine, confirmer qu'ils sont accessibles et que `sitemap.xml` est un XML valide.
4. Mettre à jour `llms.txt`, `llms-full.txt` et `sitemap.xml` lorsqu'une page publique est ajoutée, modifiée ou retirée ; vérifier aussi que `robots.txt` continue de permettre l'exploration souhaitée.
