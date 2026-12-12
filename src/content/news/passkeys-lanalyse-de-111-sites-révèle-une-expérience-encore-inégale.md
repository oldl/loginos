---
title: "Passkeys : l'analyse de 111 sites révèle une expérience encore inégale"
date: 2026-12-12
summary: "Présentée à SOUPS 2026, une étude compare 111 sites sur 28 facteurs
  d'expérience utilisateur : les bases convergent, mais la récupération, la
  suppression et la réauthentification restent rarement traitées."
---
Des chercheurs de l'Université Brigham Young (Bernhardt Ramat, Dave Kartchner, Michael Clark et Kent Seamons) ont présenté au Symposium on Usable Privacy and Security (SOUPS, Hanovre, 24-26 août 2026) une comparaison systématique de l'expérience passkey sur 111 sites.

## Méthode

Les chercheurs ont défini 28 facteurs couvrant la découverte, la création, l'usage et la suppression des passkeys. Deux chercheurs ont évalué et codé chaque site de manière indépendante, entre février 2025 et février 2026, sur Windows 11 avec Chrome, et sur Android 13 pour les scénarios entre appareils.

## Ce qui est acquis

- 98 % des sites proposent encore une autre méthode de connexion (mot de passe, connexion sociale).
- 97 % permettent de créer une passkey depuis les paramètres, et 97 % de la supprimer.
- 96 % acceptent une passkey présente sur un autre appareil (téléphone, tablette).
- 95 % permettent d'enregistrer plusieurs passkeys.

## Ce qui reste rare

- 3 % proposent de créer une passkey pendant la récupération d'un compte après un mot de passe oublié.
- 23 % recommandent, après suppression, d'effacer aussi la passkey du gestionnaire ou de l'appareil qui la stocke.
- 30 % demandent de vérifier son identité avant d'ajouter une passkey, et 30 % avant d'en supprimer une.

## Limites

L'étude ne couvre ni les applications mobiles natives, ni les scénarios d'accessibilité. L'échantillon surreprésente probablement les grands services anglophones, et les résultats décrivent un état à un moment donné.

## À retenir pour les équipes produit

La passkey ne se limite pas à un bouton de connexion : la gestion, la suppression, la réauthentification et la récupération font partie de l'expérience. La récupération de compte est un moment peu exploité alors que d'autres travaux de 2026 la désignent comme propice à l'adoption.

<https://www.usenix.org/conference/soups2026/presentation/ramat>
