# Contexte — Relecture d'un composant ou d'un module avant de le pousser

## Qui fait la tâche et dans quel projet
Je suis développeur full-stack et je maintiens **Scolaris**, une application web de gestion scolaire multi-établissement utilisée par des directeurs, des enseignants et des parents d'élèves. Avant chaque `git push` ou ouverture de pull request, je dois relire le composant frontend ou le module backend que je viens d'écrire ou de modifier. Cette relecture a lieu plusieurs fois par semaine et me prend en moyenne entre 15 et 25 minutes par changement significatif.

## Pile technique
- **Frontend** : React 19, TypeScript strict, Vite, Tailwind CSS, Recharts, tests unitaires et E2E.
- **Backend** : Laravel 11, PHP 8.3+, PostgreSQL, Laravel Sanctum, tests PHPUnit (`php artisan test`).
- **Hébergement** : Vercel (frontend SPA) et Render (backend Docker) avec base PostgreSQL managée.

## Conventions de l'équipe et du dépôt
- **Langue** : les interfaces, les libellés métier, les messages d'erreur utilisateur et les commentaires métier sont en français ; le code technique (types, noms de composants, routes internes) suit des conventions cohérentes.
- **Typage et robustesse** : aucun `any` implicite côté TypeScript ; tous les formulaires et appels API gèrent explicitement les états de chargement, d'erreur et de données vides.
- **Sécurité et isolation** : côté backend, toute requête sur des données scolaires est scopée à l'établissement (`AppartientAEtablissement`) et protégée par rôle (RBAC) ; côté frontend, les écrans sensibles sont protégés par `<RequireRole />`. Aucun secret ni jeton ne figure dans le code source.
- **Accessibilité et ergonomie** : balises HTML sémantiques, attributs ARIA sur les contrôles interactifs, contrastes suffisants et navigation au clavier fonctionnelle sur les tableaux et formulaires.
- **Tests** : toute logique métier critique ou correction de bug est accompagnée d'au moins un test automatisé vérifiant le cas nominal et un cas d'erreur.

## À quoi ressemble un bon résultat
Une bonne relecture avant push produit un rapport court, factuel et directement exploitable, classé par niveau de gravité (**Bloquant**, **Important**, **Mineur**). Chaque constat cite le fichier et la ligne concernés, explique concrètement le risque (sécurité, bug logique, régression de typage, accessibilité ou test manquant) et propose une piste de correction précise. Les remarques purement cosmétiques déjà gérées par les linters ou les formateurs n'encombrent pas le rapport. En fin de lecture, un verdict clair indique si le changement est prêt à être poussé tel quel ou s'il nécessite des corrections préalables.
