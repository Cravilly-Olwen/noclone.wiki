# Journal des commits clés

Vingt moments du projet, du premier README aux derniers ajouts, choisis parmi les commits de `main` (T22).

Les étapes suivent l'ordre du projet, mais certaines se chevauchent. La fiche d'analyse, par exemple, a été ajoutée au dépôt en décembre. La date et l'auteur sont ceux que donne `git log`, et chaque hash mène au commit sur GitHub.

## La conception

On décide quoi construire, et pour qui.

| Date | Auteur | Commit | Tâche | Ce qu'il change |
| --- | --- | --- | --- | --- |
| 5 octobre 2026 | Jérémy Girard | [`2a0c2ff`](https://github.com/Cravilly-Olwen/noclone/commit/2a0c2ff9be6592625c0a55af3fcaf1c812793575) | [T01](https://github.com/Cravilly-Olwen/noclone/issues/1) | Le README présente Noclone, une banque fictive contre la fraude, et nomme déjà le délai annulable, le coffre, le code de détresse, les passkeys et le billet quantique. Le site livré suit encore cette liste. |
| 9 décembre 2026 | olwen cravilly | [`622a04d`](https://github.com/Cravilly-Olwen/noclone/commit/622a04d63e350047346267281d98dfe169511b6c) | [T08](https://github.com/Cravilly-Olwen/noclone/issues/8) | La fiche d'analyse décrit Marc, entrepreneur à Chicoutimi, ses besoins et ses limites. C'est avec lui qu'on raconte ensuite chaque arnaque visée. |

## Les fondations

On pose le projet, les données et les premiers composants.

| Date | Auteur | Commit | Tâche | Ce qu'il change |
| --- | --- | --- | --- | --- |
| 19 novembre 2026 | olwen cravilly | [`2e37191`](https://github.com/Cravilly-Olwen/noclone/commit/2e37191be6e0cebf23acbdd881d0aae5b1f75669) | [T03](https://github.com/Cravilly-Olwen/noclone/issues/3) | Les tables des comptes et des opérations arrivent, avec un mois de données fictives pour chaque nouveau client. Le solde est la somme des opérations, une règle que tout le site utilise encore. |
| 23 novembre 2026 | Adam Benahmed | [`ea21d87`](https://github.com/Cravilly-Olwen/noclone/commit/ea21d8712547faa04edd3e628a57b855f6d3d50a) | [T25](https://github.com/Cravilly-Olwen/noclone/issues/45) | Le projet Next.js avec TypeScript et ESLint prend sa place à la racine du dépôt. Toutes les pages du site partent de cette base. |
| 23 novembre 2026 | Adam Benahmed | [`07920d4`](https://github.com/Cravilly-Olwen/noclone/commit/07920d4c32ef6efba2bdb1f36957c001e57b2807) | [T27](https://github.com/Cravilly-Olwen/noclone/issues/52) | Le composant du compte à rebours est créé. Renommé Timer depuis, il montre le temps restant d'un virement, d'un retrait de coffre et d'un code Check. |

## Les passkeys et le Check

On remplace le mot de passe, puis on vérifie ses amis et sa banque.

| Date | Auteur | Commit | Tâche | Ce qu'il change |
| --- | --- | --- | --- | --- |
| 4 décembre 2026 | olwen cravilly | [`e26fa8d`](https://github.com/Cravilly-Olwen/noclone/commit/e26fa8d3599078ba1d9d55d63e4048534bdf9c5c) | [T06](https://github.com/Cravilly-Olwen/noclone/issues/6) | La fonction Edge vérifie l'inscription et la connexion par passkey côté serveur. Noclone devient un site sans aucun mot de passe. |
| 5 décembre 2026 | olwen cravilly | [`4ae4cb1`](https://github.com/Cravilly-Olwen/noclone/commit/4ae4cb1fe0a0612e8e9a9b545f211183111ce2d9) | [T15](https://github.com/Cravilly-Olwen/noclone/issues/13) | Les pages du Check et des amis permettent à deux clients de se vérifier en personne avec un code QR. Les virements, les demandes et Quittes reposent sur ce lien. |
| 5 décembre 2026 | olwen cravilly | [`8ce0ef8`](https://github.com/Cravilly-Olwen/noclone/commit/8ce0ef837bedd9cb77274f6d4642b9d11d4d55b7) | [T15](https://github.com/Cravilly-Olwen/noclone/issues/13) | Les demandes d'argent sont signées par la passkey de leur auteur, et un lien inventé ou modifié affiche un avertissement. C'est la parade au compte piraté d'un ami. |
| 5 décembre 2026 | olwen cravilly | [`1e4952d`](https://github.com/Cravilly-Olwen/noclone/commit/1e4952dde36072ef2593623d5acb6349b92a9ecb) | [T34](https://github.com/Cravilly-Olwen/noclone/issues/36) | La page « Est-ce vraiment nous ? » dit si un conseiller de Noclone appelle vraiment. C'est la parade au faux conseiller. |

## Les virements et les protections

On laisse au client le temps de changer d'avis.

| Date | Auteur | Commit | Tâche | Ce qu'il change |
| --- | --- | --- | --- | --- |
| 6 décembre 2026 | Adam Benahmed | [`dd310f2`](https://github.com/Cravilly-Olwen/noclone/commit/dd310f27273ebbd2c39e8dbc98b755630335ac7f) | [T14](https://github.com/Cravilly-Olwen/noclone/issues/12) | La table des virements et ses fonctions créent le délai de sécurité annulable, avec une minute pour un jour. Aucun virement vers quelqu'un d'autre ne part tout de suite. |
| 9 décembre 2026 | Adam Benahmed | [`2d3c11a`](https://github.com/Cravilly-Olwen/noclone/commit/2d3c11ae82815cb224f4daf33512969f86d35460) | [T32](https://github.com/Cravilly-Olwen/noclone/issues/56) | L'ange gardien, un ami checké, doit approuver les virements au-dessus d'un seuil. Le fraudeur doit alors convaincre deux personnes. |

## La bêta

On montre le site au public et on commence à le tester.

| Date | Auteur | Commit | Tâche | Ce qu'il change |
| --- | --- | --- | --- | --- |
| 4 décembre 2026 | Adam Benahmed | [`ca8e723`](https://github.com/Cravilly-Olwen/noclone/commit/ca8e723dca8982f045da62e965ee5173b5c3ef27) | [T28](https://github.com/Cravilly-Olwen/noclone/issues/53) | La page d'accueil publique présente chaque protection face à son arnaque. C'est la première chose qu'un visiteur comprend de Noclone. |
| 9 décembre 2026 | Jérémy Girard | [`9c75e89`](https://github.com/Cravilly-Olwen/noclone/commit/9c75e89d584d1dd244ac2d06e384dcdb110963b3) | [T19](https://github.com/Cravilly-Olwen/noclone/issues/17) | Le bandeau de l'espace client annonce la bêta et la règle d'une minute pour un jour. On peut ainsi montrer en quelques minutes des délais de plusieurs jours. |
| 9 décembre 2026 | Jérémy Girard | [`6e6d50b`](https://github.com/Cravilly-Olwen/noclone/commit/6e6d50bd66efe4c2f094b16276180941bc3bed87) | [T18](https://github.com/Cravilly-Olwen/noclone/issues/16) | La démonstration du billet quantique se joue en trois étapes, émettre, copier et vérifier. Le visiteur essaie lui-même de faire un faux et voit pourquoi il échoue. |
| 9 décembre 2026 | Jérémy Girard | [`d004f7d`](https://github.com/Cravilly-Olwen/noclone/commit/d004f7db0eab546a189ae75a45c0f935f0e8d9ff) | [T20](https://github.com/Cravilly-Olwen/noclone/issues/18) | Les premiers tests entre deux comptes vérifient qu'un client ne lit ni ne modifie les données d'un autre. La suite de tests actuelle est partie de là. |

## Le style final

On donne au site une seule identité.

| Date | Auteur | Commit | Tâche | Ce qu'il change |
| --- | --- | --- | --- | --- |
| 10 décembre 2026 | olwen cravilly | [`0ece879`](https://github.com/Cravilly-Olwen/noclone/commit/0ece879c37a7e41d2f343ab6792586e105ce8e7f) | [T12](https://github.com/Cravilly-Olwen/noclone/issues/10) | Les polices et les couleurs du billet quantique passent à tout le site. La vitrine, l'espace client et le billet ont enfin le même style. |
| 18 décembre 2026 | Jérémy Girard | [`7a448fe`](https://github.com/Cravilly-Olwen/noclone/commit/7a448fe504dc56f12a6a32cb12f6f1cd09f376b0) | [T12](https://github.com/Cravilly-Olwen/noclone/issues/10) | Le bouton principal devient rouge, avec un seul par écran, et les autres gardent un contour. L'action à faire se repère tout de suite. |

## Les derniers ajouts

On termine les protections promises au départ.

| Date | Auteur | Commit | Tâche | Ce qu'il change |
| --- | --- | --- | --- | --- |
| 19 décembre 2026 | Jérémy Girard | [`a56806a`](https://github.com/Cravilly-Olwen/noclone/commit/a56806ac04660f6ee12cc3355ebb74a0c87b1a5c) | [T16](https://github.com/Cravilly-Olwen/noclone/issues/14) | Les coffres à retardement arrivent dans la base, avec un retrait confirmé par passkey qui s'ouvre après 3 jours. L'épargne ne peut plus être vidée d'un coup. |
| 19 décembre 2026 | Jérémy Girard | [`4bf861a`](https://github.com/Cravilly-Olwen/noclone/commit/4bf861a1036c0bf337d0798a76485528c9f9acf9) | [T17](https://github.com/Cravilly-Olwen/noclone/issues/15) | Le code de détresse ouvre un faux compte, et c'est le serveur qui cache le vrai. La protection tient donc même si on contourne les pages. |
| 20 décembre 2026 | Jérémy Girard | [`a81fffe`](https://github.com/Cravilly-Olwen/noclone/commit/a81fffeab25f01d457a3bde95e1a4dd9ec116dcd) | [T21](https://github.com/Cravilly-Olwen/noclone/issues/19) | Les dettes entre amis et le règlement de la différence forment la base de Quittes. Le règlement reprend le virement existant avec toutes ses protections. |

## Comment lire la suite

La liste complète se trouve dans [l'historique de `main`](https://github.com/Cravilly-Olwen/noclone/commits/main), et chaque page du [Wiki](Home) raconte sa tâche en détail. Le [scénario de démonstration](Scénario-de-démonstration) montre le résultat sur le site.
