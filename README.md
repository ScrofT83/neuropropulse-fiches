# Contenus NeuroPropulse Solutions

`fiches.json` est le flux lu chaque jour (vers 6 h) par le site https://www.neuropropulse-solutions.fr (NeuroPropulse › Fiches pratiques › Publication automatique). Les nouveaux contenus sont publiés sur le site, puis partagés sur la Page Facebook par Jetpack Social.

Format : `{"fiches": [ … ]}`, chaque élément :
- `id` (unique, jamais réutilisé), `type` : `fiche` (fiche pratique) ou `post` (article de la vie de l'association) ;
- `date` (AAAA-MM-JJ, facultatif) : publié à partir de ce jour-là ;
- `title`, `excerpt`, `content` (HTML de blocs WordPress) ;
- fiche : `public` (parents, education, sante, loisirs, tous) ; post : `rubrique` (dons, vie-asso, sensibilisation, benevolat) et `image` (nom d'une image de la banque du thème, ex. np-don-01) ;
- `message` (facultatif) : texte du message Facebook.

Au plus 3 nouveaux contenus par jour sont publiés. Les 30 plus récents sont gardés.
