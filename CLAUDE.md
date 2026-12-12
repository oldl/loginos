# 404Club · 404club.blog

404Club est un guide éditorial sur l’authentification moderne pour les équipes produit, UX, sécurité et architecture. Il couvre les parcours de connexion, la création et la récupération de compte, les passkeys, CSAM et itsme, et l’identité numérique.

Le domaine de production indiqué dans le projet est 404club.blog. Le dépôt est https://github.com/oldl/404club (anciennement oldl/loginos).

## Démarrage

Utiliser Node.js 20 (version configurée dans Netlify), puis lancer `npm ci`, `npm run dev` et `npm run build` avant livraison.

## Où intervenir

- `src/pages/` définit les routes, dont la rubrique News.
- `src/content/` contient les articles, fondamentaux, patterns, benchmarks, études de cas, décisions et la roadmap. Respecter les schémas de `src/content/config.ts`.
- `src/components/`, `src/layouts/` et `src/styles/global.css` portent l’interface Astro et Tailwind.
- `public/admin/` contient l’interface Decap CMS et sa configuration. Le README décrit Netlify Identity et Git Gateway.
- `netlify.toml` exécute `npm run build` et publie `dist/`.

## Façon de travailler

Répondre en français, directement. Préserver la langue et le ton des contenus existants. Pour les articles de veille, dater et sourcer les affirmations importantes. Vérifier les informations incertaines avant publication. Garder la direction éditoriale décrite dans le README. Examiner les fichiers concernés avant de proposer un changement et vérifier le build par la suite.
