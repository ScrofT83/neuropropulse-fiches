# Fiches pratiques NeuroPropulse Solutions

Ce dépôt contient `fiches.json`, le flux des fiches pratiques rédigées chaque matin à partir des sources officielles.
Le site https://www.neuropropulse-solutions.fr le lit chaque jour (NeuroPropulse › Fiches pratiques › Publication automatique) et publie les nouvelles fiches.

Format : `{"fiches": [{"id": "AAAA-MM-JJ-slug", "title": "…", "public": "parents|education|sante|loisirs|tous", "excerpt": "…", "content": "<!-- wp:paragraph -->…"}]}`.
Les 30 fiches les plus récentes sont gardées ; une fiche déjà importée n'est jamais réimportée par le site.
