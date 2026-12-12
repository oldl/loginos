---
title: "Passkeys : un audit de 103 sites trouve des failles critiques dans 18
  implémentations"
date: 2026-12-12
summary: Distinguée à USENIX Security 2026, une étude allemande montre qu'aucun
  des 103 sites testés ne respecte toutes les exigences de sécurité de WebAuthn,
  et que plus de la moitié présentent une vulnérabilité élevée ou critique.
---
Des chercheurs de l'Université de la Ruhr à Bochum, de la Haute école de Heilbronn et de l'Université de Wuppertal ont présenté au 35e USENIX Security Symposium (Baltimore, 12-14 août 2026) une étude sur l'adoption et la sécurité des passkeys sur le Web. Elle a reçu un Distinguished Paper Award.

## Méthode

Leur outil PASSKEYS-RADAR a recensé 872 sites compatibles passkeys ; les chercheurs ont pu enregistrer une passkey sur 208 d'entre eux. Un second outil, PASSKEYS-ATTACKER, teste 15 types d'attaques dérivés des exigences de la spécification WebAuthn, dont 10 non couverts par des travaux antérieurs. 103 sites ont été analysés de façon semi-automatique, uniquement avec des comptes de test.

## Résultats

- Aucun des 103 sites ne passe l'ensemble des contrôles de sécurité requis par le standard.
- 18 présentent au moins une vulnérabilité de gravité critique, 53 au moins une vulnérabilité de gravité élevée.
- Ces failles permettent notamment de prendre le contrôle de comptes, de supprimer les passkeys d'autres utilisateurs ou de les empêcher d'accéder à leur compte, ainsi que des menaces comme le phishing et la fixation de session.
- Certains sites demandent encore des algorithmes cryptographiques obsolètes, et les règles d'ajout et de suppression de passkeys varient fortement d'un site à l'autre.

## Divulgation

Les failles critiques et élevées ont été signalées à 61 sites. En décembre 2025, 12 les avaient corrigées, dont 6 avec une prime de bug bounty ; pour les autres, la correction n'avait pas pu être confirmée.

## À retenir pour les équipes produit

Utiliser WebAuthn ne suffit pas : ce sont les implémentations côté service qui échouent à appliquer les exigences du standard. Les parcours d'enregistrement, d'ajout et de suppression de passkeys méritent des tests de sécurité dédiés, au même titre que la connexion.

<https://www.usenix.org/conference/usenixsecurity26/presentation/jannett>
