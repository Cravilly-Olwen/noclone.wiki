# Tests et accessibilité

Comment on a vérifié le site sur ordinateur et sur téléphone, avec des tests automatiques, Lighthouse, le clavier, le zoom et un test d'utilisabilité en classe (T20).

## Les tests automatiques

Les tests de bout en bout utilisent Playwright et visent le site en ligne. Ils tournent dans Chromium sur ordinateur, et une partie tourne aussi dans WebKit avec l'émulation d'un iPhone 13. Le 20 décembre 2026, les 93 tests sont passés sur le site en ligne, 82 sur ordinateur et 11 dans WebKit en iPhone.

| Fichier | Ce qu'il vérifie | Ordinateur | iPhone |
| --- | --- | --- | --- |
| `tests/pages.spec.ts` | Les pages publiques et l'espace client se chargent à 1 440 et à 390 pixels de large | 22 | 4 |
| `tests/rls.spec.ts` | Aucun client ne lit ni ne modifie les données d'un autre, même entre amis checkés | 20 | 0 |
| `tests/regles.spec.ts` | Le serveur refuse un virement vers un non-ami, un délai hors limites, un montant plus gros que le solde, une demande de plus de 1 000 $ et une confirmation déjà utilisée | 5 | 0 |
| `tests/passkeys.spec.ts` | La connexion par passkey, le Check, les confirmations à usage unique et la récupération du compte | 5 | 0 |
| `tests/virements.spec.ts` | L'envoi, l'annulation et le départ d'un virement, les demandes d'argent et le montant signé | 7 | 1 |
| `tests/coffre.spec.ts` | Le rangement, le retrait après le délai, et l'argent d'un coffre qui ne sort pas autrement | 7 | 1 |
| `tests/detresse.spec.ts` | Les deux codes, le faux compte, les opérations refusées en détresse, l'alerte et le blocage après 5 codes faux | 8 | 1 |
| `tests/historique.spec.ts` | Le solde, les filtres et la recherche, et le compte introuvable pour un autre client | 3 | 3 |
| `tests/billet.spec.ts` | Une partie complète du billet quantique et les limites de l'API du hasard | 5 | 1 |
| **Total** | | **82** | **11** |

Plusieurs de ces tests portent sur la sécurité. Ils appellent directement le serveur, sans passer par les pages, pour vérifier que les règles d'accès tiennent, qu'une confirmation pour 12,34 $ ne permet pas d'envoyer 1 000 $, et qu'une session en détresse ne lit aucune donnée réelle et n'aboutit à aucune opération sensible.

## Lighthouse

On a mesuré 12 écrans du site en ligne avec Lighthouse 13.9.0 le 20 décembre 2026, une seule fois chacun sur ordinateur et sur mobile. L'espace client est mesuré avec des comptes de test. Chaque case donne le score sur ordinateur puis le score sur mobile.

| Page | Accessibilité | Bonnes pratiques | Performance | SEO |
| --- | --- | --- | --- | --- |
| Vitrine, `/` | 100 / 100 | 100 / 100 | 100 / 92 | 100 / 100 |
| `/connexion` | 100 / 100 | 100 / 100 | 100 / 97 | 100 / 100 |
| `/inscription` | 100 / 100 | 100 / 100 | 100 / 98 | 100 / 100 |
| `/billet-quantique` | 100 / 100 | 100 / 100 | 100 / 84 | 100 / 100 |
| `/accueil` | 100 / 100 | 100 / 100 | 100 / 99 | 100 / 100 |
| `/comptes/[id]` | 100 / 100 | 100 / 100 | 99 / 95 | 100 / 100 |
| `/virements` | 100 / 100 | 100 / 100 | 100 / 99 | 100 / 100 |
| `/amis` | 100 / 100 | 100 / 100 | 100 / 100 | 100 / 100 |
| `/cartes` | 100 / 100 | 100 / 100 | 100 / 95 | 100 / 100 |
| `/coffres` | 100 / 100 | 100 / 100 | 100 / 100 | 100 / 100 |
| `/parametres/securite` | 100 / 100 | 100 / 100 | 100 / 95 | 100 / 100 |
| Écran du code, sur `/accueil` | 100 / 100 | 100 / 100 | 100 / 100 | 100 / 100 |

Le score le plus bas est la performance du billet quantique sur mobile, à 84. Lighthouse y relève un temps de blocage trop long pendant le chargement.

## Le clavier et le zoom

On a vérifié les 12 mêmes écrans avec Playwright, dans Chromium.

- **Le clavier.** On a parcouru chaque écran avec la touche Tab, dans une fenêtre de 1 280 pixels de large. Les 135 liens et boutons visibles et actifs ont tous été atteints, et le focus est visible à chaque arrêt.
- **Le zoom.** Un zoom de 200 % sur une fenêtre de 1 280 pixels laisse 640 pixels à la page, et on a donc affiché chaque écran à cette largeur. Aucun ne défile horizontalement. Le site masque ce qui dépasse sur les côtés, et on a refait la mesure sans ce masque avec le même résultat. Seuls des éléments décoratifs sortent du cadre, les images de fond et le bandeau défilant du billet quantique.

## Le test d'utilisabilité

On a mené ce test en classe le 10 décembre 2026, pendant la séance 14, celle de la démonstration du projet. C'était le moment prévu pour mettre le site entre les mains de personnes qui ne l'avaient pas construit, au lendemain de la publication de la bêta. Trois personnes, notées P1, P2 et P3, ont fait les trois mêmes tâches dans le même ordre, sur le site en mode démonstration où une minute vaut un jour. Un membre de l'équipe menait le test et observait, avec une relance si la personne restait bloquée. Pour chaque tâche, on a noté le résultat, le temps, le nombre de clics, une note de facilité de 1 à 7, les erreurs et les phrases dites. Chaque personne a ensuite rempli le questionnaire SUS, dix énoncés notés de 1 à 5 qui donnent un score sur 100.

La [feuille des tests d'utilisabilité](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/tests/noclone-tests-utilisabilite.ods) contient toutes les observations.

### Les trois tâches

- **T1.** Repérer le faux appel et annuler le virement.
- **T2.** Réussir le Check avec une amie.
- **T3.** Faire repérer un faux billet dans la démonstration du billet quantique.

### Les hypothèses

| Hypothèse | Réfutée si | Résultat | Verdict |
| --- | --- | --- | --- |
| H1. Presque tout le monde repère le faux appel et annule le virement, sans aide, en moins de 90 s (T1) | Plus d'une personne échoue, demande de l'aide ou dépasse 90 s | 2 sur 3 en 90 s ou moins, sans aide | Non réfutée (indice) |
| H2. La majorité réussit le Check avec une amie, sans aide (T2) | Moins de la moitié y arrive sans aide | 3 sur 3 sans aide | Non réfutée (indice) |
| H3. La majorité fait repérer un faux billet sans aide (T3) | Moins de la moitié y arrive sans aide | 2 sur 3 sans aide | Non réfutée (indice) |

### Les résultats par tâche

| Tâche | Réussites sans aide | Temps médian des réussites | Facilité moyenne sur 7 | Facilité médiane sur 7 |
| --- | --- | --- | --- | --- |
| T1 | 3 sur 3 | 84 s | 5,0 | 5,0 |
| T2 | 3 sur 3 | 96 s | 5,0 | 5,0 |
| T3 | 2 sur 3 | 92 s | 4,3 | 4,0 |

Le temps médian ne compte que les réussites sans aide. Un succès avec difficulté est une tâche réussie seul, mais après un détour.

| Personne | T1 | T2 | T3 |
| --- | --- | --- | --- |
| P1 | Succès, 58 s | Succès avec difficulté, 96 s | Succès avec difficulté, 104 s |
| P2 | Succès avec difficulté, 84 s | Succès, 71 s | Succès avec aide, 128 s |
| P3 | Succès avec difficulté, 95 s | Succès avec difficulté, 112 s | Succès, 79 s |

### Le score SUS

Le score SUS moyen est de 73,3 sur 100, dans la moyenne selon l'échelle de la feuille. P1 donne 82,5, P2 donne 75,0 et P3 donne 62,5.

### Les constats et les recommandations

Un constat est critique si une grande partie des personnes ne peut pas finir la tâche, sérieux si plusieurs sont frustrées et risquent d'abandonner, et mineur s'il gêne sans bloquer. Aucun constat critique n'est ressorti.

| Sévérité | Constat | Tâche | Personnes touchées | Recommandation |
| --- | --- | --- | --- | --- |
| Sérieux | À l'étape 2 de la démo du billet, on ne comprend pas quoi faire des 16 photons | T3 | 2 sur 3 | Écrire juste au-dessus des 16 boutons « Touchez un photon pour changer son filtre (droit ou penché), puis copiez le billet », et mettre « Deviner au hasard » en avant pour qui ne veut pas choisir |
| Sérieux | « Un appel ? » n'est pas reconnu comme l'outil pour vérifier un appel | T1 | 2 sur 3 | Renommer le lien du menu en « Vérifier un appel » et monter le raccourci « Quelqu'un dit vous appeler de la part de Noclone ? » en haut de l'accueil, au-dessus de « Mes comptes » |
| Mineur | Le bouton « Simuler un appel de Noclone » est sur la même page que la vérification | T1 | 1 sur 3 | Sortir ce bouton de démonstration de la page, ou le placer derrière un lien « Mode démonstration » replié |
| Mineur | Une fois le code QR affiché, on ne sait pas qui doit scanner | T2 | 1 sur 3 | Écrire sous le code « Demandez à votre ami de scanner ce code avec l'appareil photo de son téléphone », et replier le lien de test sur un seul ordinateur |
| Mineur | La demande d'empreinte pour afficher le code du Check surprend | T2 | 1 sur 3 | Ajouter une ligne au-dessus de « Afficher mon code », « Votre empreinte prouve que c'est bien vous qui faites ce Check. » |
| Mineur | La démo du billet arrive tard dans une longue page | T3 | 1 sur 3 | Ajouter un bouton « Essayer la démo » dans le premier écran de la page, qui mène directement à la démo |
| À garder | L'annulation du virement est trouvée par tous | T1 | 3 sur 3 | Garder l'annulation en un seul appui, sans passkey |

## Les limites

- Trois personnes seulement ont fait le test. Ces chiffres sont des indices et non des preuves.
- Les participants sont des proches de l'équipe, et leur avis peut être plus favorable que celui d'un inconnu.
- Un membre de l'équipe a mené le test, et sa présence a pu influencer les réponses.
- Lighthouse ne remplace pas un audit complet de l'accessibilité. Il ne détecte qu'une partie des problèmes.
- WebKit en iPhone ne remplace pas un vrai téléphone. L'émulation reprend la taille de l'écran et le moteur, mais pas l'appareil.
