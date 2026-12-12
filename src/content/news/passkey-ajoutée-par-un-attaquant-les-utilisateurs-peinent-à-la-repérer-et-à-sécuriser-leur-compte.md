---
title: "Passkey ajoutée par un attaquant : les utilisateurs peinent à la repérer
  et à sécuriser leur compte"
date: 2026-12-12
summary: Une étude qualitative présentée à USENIX Security 2026 montre qu'aucun
  des 31 participants n'a réussi seul à sécuriser complètement un compte
  compromis par une passkey frauduleuse sur Google, PayPal ou LinkedIn.
---
Des chercheurs de Cornell, Cornell Tech, de l'Université de New York et de l'Université de Toronto ont présenté au 35e USENIX Security Symposium (Baltimore, 12-14 août 2026) une étude sur la manière dont les utilisateurs enquêtent sur une compromission impliquant une passkey ajoutée par un attaquant, puis sécurisent leur compte.

## Méthode

31 participants aux profils techniques variés ont été reçus en séances individuelles de 60 minutes, en laboratoire. Ils devaient examiner une compromission simulée sur Google, PayPal et LinkedIn, à partir de comptes de recherche dédiés, puis sécuriser le compte.

## Résultats

- Beaucoup de participants n'ont pas trouvé la passkey de l'attaquant sans aide, notamment parce qu'ils confondent passkey et biométrie, et parce que les notifications et les pages de sécurité sont difficiles à interpréter.
- LinkedIn n'envoie pas d'alerte par e-mail lors de l'ajout d'une passkey, seulement un code de vérification pour la créer. Sur Google, des passkeys stockées chez le même fournisseur portent des libellés presque identiques.
- Aucun participant n'a réussi seul à sécuriser entièrement le compte : supprimer la passkey, changer le mot de passe, fermer les sessions de l'attaquant et, chez Google, retirer l'adresse de récupération. Chaque participant a reçu en moyenne deux aides pendant la séance.
- L'assistant Security Checkup de Google ne traite pas les passkeys, ce qui a conduit plusieurs participants à croire, à tort, que le compte était sécurisé. Certains pensaient qu'un changement de mot de passe suffisait à supprimer les passkeys ; d'autres ont tout supprimé, sessions et passkeys légitimes comprises.
- Chez PayPal et LinkedIn, le message de suppression invite à effacer aussi la passkey de l'appareil qui la stocke, une action impossible quand cet appareil appartient à l'attaquant.

## Limites

L'échantillon est réduit et le scénario simulé. L'étude décrit des difficultés de compréhension, sans mesurer leur fréquence dans la population.

## À retenir pour les équipes produit

Notifier chaque ajout de passkey, donner des libellés distincts (appareil, date de création, dernière utilisation) et intégrer passkeys et sessions aux assistants de sécurisation. Le message de suppression doit tenir compte du cas où la passkey a été ajoutée par un tiers.

<https://www.usenix.org/conference/usenixsecurity26/presentation/daffalla>
