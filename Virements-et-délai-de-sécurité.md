# Virements et délai de sécurité

Comment on envoie de l'argent chez Noclone, avec un délai annulable, des demandes signées et une confirmation par passkey (T14).

Le premier travail est celui d'Adam, dans les PR #44 et #65. Il a construit les virements, les transferts, les demandes d'argent et le délai de sécurité. On a vérifié cette tâche le 19 décembre 2026 et on y a ajouté la confirmation par passkey.

## L'arnaque visée

Un faux conseiller appelle le client et le presse de virer son argent tout de suite, par exemple vers un compte « sécurisé ». Tout repose sur l'urgence, car la victime ne doit pas avoir le temps de raccrocher et de réfléchir. Chez Noclone, un virement ne part qu'après un délai, et on peut l'annuler pendant tout ce délai. Une fois l'appel terminé, le client voit le virement en attente et l'annule avant que l'argent parte. La page [Arnaques et parcours de protection](Arnaques-et-parcours-de-protection) montre comment cette parade s'ajoute aux autres.

## Le parcours d'un virement

Un virement ne part que vers un ami checké. Un fraudeur inconnu ne peut donc rien recevoir.

La page Virements propose un délai de 1, 3 ou 7 jours. La fonction SQL accepte de 1 à 30 jours et refuse tout le reste, même si on contourne la page. Personne ne peut descendre sous 1 jour. En démonstration, une minute vaut un jour, donc un virement envoyé dans 3 jours part 3 minutes plus tard.

Pendant le délai, la page montre le virement avec le badge En attente et un compte à rebours. Le bouton « Annuler le virement » l'arrête tant que le délai n'est pas écoulé. L'argent ne quitte le compte qu'à l'exécution, et il est seulement réservé en attendant. C'est pourquoi la page montre pour chaque compte un disponible, qui est le solde moins les virements encore en attente. Un nouveau virement doit tenir dans ce disponible.

Le bénéficiaire voit le virement dans « À recevoir », avec le temps qui reste avant son arrivée. À l'exécution, le virement devient deux opérations, une sortie chez l'auteur et une entrée sur le compte chèques du bénéficiaire.

Quand le client a choisi un ange gardien, tout virement d'un montant égal ou supérieur à son seuil attend aussi l'accord de cet ange gardien. Le virement part seulement s'il est approuvé et que son délai est écoulé. Sans réponse après 7 jours, soit 7 minutes en démonstration, il est annulé.

## Les transferts entre ses propres comptes

Un transfert du compte chèques vers l'épargne, ou dans l'autre sens, est immédiat et ne demande pas de passkey. L'argent reste chez le client, aucun fraudeur ne peut donc le recevoir. Le transfert doit quand même tenir dans le disponible du compte source.

## Les demandes d'argent

Un client peut demander de l'argent à un ami checké, de 0,01 $ à 1 000 $ avec un motif. Il signe la demande avec sa passkey et envoie le lien à son ami, par exemple sur Instagram ou Snapchat. Un compte piraté ne peut pas fabriquer de demande sans cette passkey.

Le destinataire ouvre le lien et voit si la demande vient vraiment de son ami. Il peut la payer depuis l'un de ses comptes ou la refuser. Un paiement devient un virement avec un délai de 6 heures, soit 15 secondes en démonstration. Ce délai est plus court, car la demande est déjà signée par un ami checké, mais il laisse le temps d'annuler une erreur. Annuler ce virement remet la demande en attente.

## La confirmation par passkey

Une session volée ne doit pas suffire pour une opération sensible. Pourtant, jusqu'au 19 décembre 2026, envoyer un virement et payer une demande ne demandaient aucune passkey, alors que choisir un ange gardien, approuver un virement ou signer une demande en demandaient une.

Depuis la migration `20261219000000_confirmation_virements.sql`, ces deux opérations demandent une confirmation signée. Pour un virement, l'opération `envoyer-virement` signe le compte, le bénéficiaire, le montant, le motif et le délai. Pour le paiement d'une demande, l'opération `payer-demande` signe la demande et le compte qui paie. Une confirmation vaut 2 minutes et ne sert qu'une fois.

Le serveur compare les détails signés à ceux de l'opération réalisée. Si quelqu'un change le montant entre la signature et l'envoi, par exemple pour passer de 12,34 $ à 1 000 $, les détails ne correspondent plus et la fonction lève « Signature par passkey requise. ».

Annuler un virement et refuser une demande restent sans passkey. Ces gestes protègent le client, et il doit pouvoir les faire vite, même s'il est pressé ou si son appareil ne répond pas.

## Les fonctions SQL

| Fonction | Rôle | Migrations |
| --- | --- | --- |
| `creer_virement` | Crée un virement confirmé par passkey | `20261206000000_virements.sql`, puis `20261219000000_confirmation_virements.sql` |
| `annuler_virement` | Annule un virement pendant son délai | `20261206000000_virements.sql`, puis `20261209000000_paiement_demandes.sql` et `20261211000000_ange_gardien.sql` |
| `executer_virements_echus` | Exécute les virements dont le délai est écoulé | `20261206000000_virements.sql`, puis `20261209010000_compte_demande.sql` et `20261211000000_ange_gardien.sql` |
| `transferer_entre_comptes` | Transfère de l'argent entre deux comptes du client | `20261207000000_transferts.sql` |
| `payer_demande` | Paie une demande par un virement confirmé par passkey | `20261209000000_paiement_demandes.sql`, puis `20261219000000_confirmation_virements.sql` |
| `refuser_demande` | Refuse une demande | `20261209000000_paiement_demandes.sql` |

Il n'y a pas de tâche planifiée. Les pages appellent `executer_virements_echus` à chaque ouverture, et la fonction exécute les virements échus de tous les clients. Le détail des tables, des règles d'accès et des délais se trouve dans [la doc de la base de données](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/supabase/base-de-donnees.md).

## Les décisions prises

Quand l'horloge de l'appareil avance, le compte à rebours finit avant que la base considère le virement échu. Le rechargement arrive alors trop tôt et le virement resterait affiché en attente. Tant qu'un virement affiché a dépassé son heure sans être parti, la page Virements recharge donc ses données toutes les cinq secondes. L'historique d'un compte fait de même.

L'historique de la page Virements montre la date et le compte de chaque ligne, avec un lien vers l'historique de chaque compte.

Pour la mise en ligne, l'ancienne page ne pouvait pas appeler la nouvelle fonction, et la nouvelle page ne pouvait pas appeler l'ancienne. On a donc tout préparé avant, avec la PR vers `main` prête et un serveur local à jour. On a appliqué la migration sur la base, lancé les tests sur ce serveur, puis fusionné tout de suite. L'envoi de virements n'a été coupé que le temps des tests et du déploiement.

## La vérification

`tests/virements.spec.ts` suit deux clients checkés. A envoie 12,34 $ avec sa passkey, voit le virement en attente avec son compte à rebours, B le voit dans « À recevoir », puis A l'annule et retrouve son disponible. A envoie ensuite 5,00 $, et après le délai son solde baisse d'autant tandis que celui de B monte. B demande 3,00 $, A paie avec sa passkey et B est crédité, puis A refuse une autre demande sans que l'argent bouge. Le test vérifie aussi qu'un appel direct sans confirmation est refusé, qu'une confirmation pour 12,34 $ ne permet pas d'envoyer 1 000 $, que B ne peut pas annuler un virement de A et qu'un virement déjà parti ne s'annule plus. Un dernier test affiche la page Virements dans WebKit avec l'émulation d'un iPhone.

`tests/regles.spec.ts` vérifie qu'un virement vers un non-ami, un délai de 0 ou de 31 jours et un montant plus gros que le disponible sont refusés. Il vérifie aussi qu'une demande de plus de 1 000 $ est refusée et qu'une confirmation ne sert qu'une fois.

Le 19 décembre 2026, les 62 tests de la suite passent sur le site en ligne. Lighthouse donne 100 en accessibilité et 100 en bonnes pratiques sur `/virements` et `/amis`, sur ordinateur comme sur mobile.
