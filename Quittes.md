# Quittes

Comment deux amis checkés notent leurs dépenses, les valident avec leur passkey et ne règlent que la différence (T21).

La tâche était au nom de Gabriel, mais rien n'était construit. On l'a reprise et terminée le 20 décembre 2026, en version minimale.

## L'idée et l'arnaque visée

Entre amis, on avance une pizza ou un taxi, puis on oublie de se faire rembourser, ou on n'ose pas relancer. Un fraudeur profite de cette habitude. Il se fait passer pour un ami et réclame une dette qui n'a jamais existé, d'un montant assez petit pour qu'on paie sans vérifier.

Chez Noclone, une dépense ne compte que si la personne qui doit la valide avec sa passkey, et seulement entre amis checkés. Une dette inventée reste donc sans effet tant qu'on ne la reconnaît pas. La page [Arnaques et parcours de protection](Arnaques-et-parcours-de-protection) montre comment cette parade s'ajoute aux autres.

## Le parcours

On ouvre la page Quittes depuis la page Amis, ou par le raccourci « Partager une dépense » de l'accueil.

1. **Inscrire une dépense.** Le client choisit l'ami qui lui doit de l'argent, le montant et le motif, puis appuie sur « Envoyer pour validation ». La dépense est proposée et ne compte pas encore.
2. **Valider ou refuser.** L'ami la retrouve dans « À valider ». Il la valide avec sa passkey, qui signe la dépense et son montant, ou la refuse sans passkey, car refuser le protège.
3. **Suivre le solde.** La page additionne les dépenses validées dans les deux sens. Elle affiche pour chaque ami une phrase comme « Léa vous doit 12,50 $ », « Vous devez 8,00 $ à Léa » ou « Vous êtes quittes ».
4. **Payer maintenant.** Celui qui doit choisit son compte et règle seulement la différence, avec sa passkey. Les dépenses passent à « En cours de règlement », puis à « Réglée » quand le virement est parti.
5. **Changer d'avis.** Tant que le virement n'est pas parti, on l'annule sur la page Virements. Les dépenses redeviennent alors dues.

L'historique garde chaque dépense avec son état écrit en toutes lettres, Proposée, Validée, Refusée, En cours de règlement ou Réglée.

## Pourquoi un vrai virement

Le règlement passe par `creer_virement()`, la même fonction que la page Virements, avec le motif « Quittes » et un délai d'un jour, soit une minute en démonstration. Toutes les protections d'un virement s'appliquent donc sans rien réécrire.

- La passkey signe le compte, l'ami, le montant, le motif et le délai.
- Le virement part après son délai et s'annule en un clic d'ici là.
- Le solde doit suffire, et l'argent d'un coffre ne peut pas servir.
- Au-dessus du seuil choisi, l'ange gardien doit donner son accord. S'il refuse, les dépenses redeviennent dues.

## Ce que le serveur interdit

Ces règles sont dans les fonctions SQL et tiennent même si on contourne la page.

- Une dette envers un non-ami ou envers soi-même.
- Un montant de moins de 0,01 $ ou de plus de 1 000 $.
- Un motif hors de 1 à 100 caractères.
- Une validation par le créancier, ou sans passkey.
- Le règlement d'un autre montant que le montant dû.
- Toute action en détresse. Aucune dépense ne se lit, et chaque fonction répond « Service indisponible. Réessayez dans un instant. ».

Seuls le créancier et le débiteur lisent une dépense, et personne n'écrit directement dans la table.

## Les fonctions SQL

Tout est dans la migration `20261220000000_quittes.sql`, qui ajoute aussi la table `dettes`.

| Fonction | Rôle |
| --- | --- |
| `mes_dettes` | Liste les dépenses du client avec leur état |
| `inscrire_dette` | Propose une dépense à un ami checké |
| `valider_dette` | Valide une dépense avec la passkey du débiteur, opération `valider-dette` |
| `refuser_dette` | Refuse une dépense proposée, sans passkey |
| `regler_quittes` | Calcule la différence et la règle par un virement |

Le détail des tables, des règles d'accès et des plafonds se trouve dans [la doc de la base de données](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/supabase/base-de-donnees.md).

## Les décisions prises

`mes_dettes()` donne l'état sans montrer le virement. Le créancier ne peut pas lire le virement de son ami, car les règles d'accès le réservent à celui qui l'envoie. La fonction lui dit seulement si la dépense est en cours de règlement ou réglée.

Le bouton « Valider avec ma passkey » n'est jamais rouge. Le rouge attire vers l'action principale, et on ne veut pas pousser un client à accepter une dette qu'il ne reconnaît pas. Il va au premier « Payer maintenant », ou à « Envoyer pour validation » si on ne doit rien.

L'état est calculé à la lecture, à partir du virement relié à la dépense. On n'a donc pas eu à redéfinir `executer_virements_echus()`, qui exécute tous les virements du site, et une annulation rend les dépenses dues sans rien écrire de plus.

Un verrou protège contre deux règlements simultanés. `regler_quittes()` réserve les dépenses dues avant de créer le virement. Si on clique deux fois, le second appel attend le premier, puis répond « Vous ne devez rien à cet ami. ».

## Ce qui reste prévu

- La fréquence des règlements, choisie à deux au moment du Check.
- Le règlement automatique de la différence à chaque échéance.
- La contestation d'une dette pendant 24 heures.
- La limite des dettes, fixée au Check.
- La détection des amis proches par Bluetooth.

Une limite demeure aussi dans cette version. Si deux amis se doivent exactement la même somme, la page dit « Vous êtes quittes », mais les dépenses restent « Validée », car aucun virement ne les règle. Elles entrent dans le prochain règlement entre ces deux amis.

## La vérification

`tests/quittes.spec.ts` suit deux clients checkés, A et B. A inscrit 12,50 $ que B valide avec sa passkey, puis B inscrit 5,00 $ que A valide. B ne doit plus que 7,50 $ et paie. Le virement part après une minute, et les deux pages affichent « Vous êtes quittes » avec des dépenses réglées. Dans un second cas, B paie puis annule le virement, et la dépense redevient due.

Le test vérifie aussi chaque refus. Une validation sans passkey, pour un autre montant ou par le créancier échoue, tout comme une dépense envers un non-ami ou envers soi-même, de plus de 1 000 $ ou sans motif, et un règlement signé pour un autre montant. Un troisième client ne lit rien, et une session en détresse ne voit ni n'inscrit aucune dépense. Un dernier test affiche la page avec un solde dans WebKit avec l'émulation d'un iPhone.

Avant la mise en ligne, on a rejoué toutes les migrations sur une base jetable, où deux règlements lancés en même temps n'ont créé qu'un seul virement.

Le 20 décembre 2026, les 104 tests de la suite passent sur le site en ligne. Lighthouse donne 100 en accessibilité, en bonnes pratiques et en SEO sur `/quittes`, sur ordinateur comme sur mobile, et 99 puis 96 en performance.
