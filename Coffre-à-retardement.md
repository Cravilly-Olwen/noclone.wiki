# Coffre à retardement

Comment on protège l'épargne chez Noclone, avec des coffres dont l'argent ne sort qu'après un retrait confirmé par passkey et un délai annulable (T16).

La tâche était au nom de Gabriel, mais rien n'était construit. On l'a reprise et terminée le 19 décembre 2026.

## L'arnaque visée

Un pirate prend le contrôle du compte d'un client et veut le vider avant que celui-ci ne remarque quoi que ce soit, par exemple en pleine nuit. L'argent mis de côté, comme celui des impôts, serait le premier visé. Chez Noclone, l'argent rangé dans un coffre est séparé du compte courant et n'en sort qu'après un délai. Le client est prévenu dès la demande et a le temps de l'annuler. La page [Arnaques et parcours de protection](Arnaques-et-parcours-de-protection) montre comment cette parade s'ajoute aux autres.

## Le parcours

On ouvre la page Coffres depuis le raccourci « Ranger de l'argent dans un coffre » de l'accueil. Le client y crée un coffre en lui donnant un nom, par exemple « Impôts » ou « Voyage au Japon ». Il peut en avoir 5 au plus.

Il range ensuite de l'argent dans un coffre depuis son compte chèques ou son compte épargne. Ce transfert est immédiat et ne demande pas de passkey, car l'argent reste chez lui. Sur l'accueil et sur la page Coffres, chaque coffre porte le badge Verrouillé.

Pour reprendre de l'argent, le client demande un retrait. Il choisit le coffre et le montant, puis confirme avec sa passkey. L'opération `ouvrir-coffre` signe le coffre et le montant, et la confirmation vaut 2 minutes et ne sert qu'une fois.

Le retrait s'ouvre 3 jours après la demande. En démonstration, une minute vaut un jour, donc il s'ouvre 3 minutes plus tard. Pendant ce délai, le coffre porte le badge Retrait demandé et la page Coffres montre le montant, un compte à rebours, l'heure de la demande et l'appareil, par exemple « Chrome sur Linux ».

Dès la demande, l'accueil affiche une alerte « Retrait de coffre demandé » avec le montant, le coffre, l'heure et l'appareil. Elle dit « Si ce n'est pas vous, annulez-le » et mène à la page Coffres.

Le bouton « Annuler la demande » arrête le retrait sans passkey, tant que le délai n'est pas écoulé. Rien ne bouge alors dans le coffre.

À la fin du délai, l'argent passe du coffre au compte chèques. Le retrait devient deux opérations de catégorie Coffre, une sortie du coffre et une entrée sur le compte chèques.

## Pourquoi la passkey et le délai ensemble

La passkey arrête un pirate qui a seulement volé une session, par exemple un témoin de connexion. Sans l'appareil du client et son déverrouillage, il ne peut pas demander de retrait.

Le délai protège encore quand la passkey ne suffit plus, si le téléphone est volé déverrouillé ou contrôlé à distance. Le pirate peut alors demander un retrait, mais l'argent ne sort pas avant 3 jours. Le client voit l'alerte en ouvrant l'application ailleurs et annule la demande.

Annuler reste sans passkey. Ce geste protège le client, et il doit pouvoir le faire vite, même si son appareil ne répond pas.

## Ce que le serveur interdit

Toutes ces règles sont dans la base. Contourner la page ne permet donc pas de les franchir.

- Aucune sortie d'un coffre par un transfert, un virement ou le paiement d'une demande. Le serveur lève « L'argent d'un coffre sort seulement par une demande de retrait. ».
- Aucune carte sur un coffre, ni à l'ajout ni en changeant le compte débité. Le serveur lève « Un coffre ne porte pas de carte. ».
- Pas plus de 5 coffres par client, et un nom de 1 à 30 caractères.
- Un retrait d'au moins 0,01 $ et pas plus grand que le solde du coffre moins ses retraits déjà en attente.
- Un retrait sans confirmation, ou signé pour un autre montant, lève « Signature par passkey requise. ».
- Un client ne lit que les retraits de ses propres coffres et n'annule que les siens.
- Un client ne crée jamais de compte directement. Un coffre se crée seulement par la fonction `creer_coffre`.

## Les fonctions SQL

Tout est dans la migration `20261219010000_coffre.sql`.

| Fonction | Rôle |
| --- | --- |
| `creer_coffre` | Crée un coffre, avec un nom de 1 à 30 caractères et 5 coffres au plus |
| `demander_retrait_coffre` | Demande un retrait confirmé par passkey, qui s'ouvre après 3 jours |
| `annuler_retrait_coffre` | Annule un retrait pendant son délai, sans passkey |
| `transferer_entre_comptes` | Accepte un coffre comme destination mais le refuse comme source |
| `executer_virements_echus` | Exécute aussi les retraits échus vers le compte chèques |
| `refuser_sortie_coffre` | Déclencheur `sortie_coffre` qui refuse un virement depuis un coffre |
| `refuser_carte_coffre` | Déclencheur `carte_coffre` qui refuse une carte sur un coffre |

La migration ajoute aussi le type de compte `coffre` et la table `retraits_coffre`. Le détail des tables, des règles d'accès et des délais se trouve dans [la doc de la base de données](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/supabase/base-de-donnees.md).

## Les décisions prises

On a choisi des coffres nommés plutôt qu'un compte épargne verrouillé, pour suivre la vitrine, qui montre un coffre « Voyage au Japon ». Un client peut ainsi séparer ses projets.

La page Coffres n'a pas de lien dans l'en-tête. On l'ouvre depuis l'accueil, par le raccourci ou par l'alerte, et depuis l'historique d'un coffre avec le lien « Gérer ce coffre ».

Pour interdire les sorties, on a ajouté des déclencheurs sur les virements et sur les cartes plutôt que de réécrire `creer_virement`, `payer_demande` et `ajouter_carte`. Ces fonctions restent celles de leurs auteurs, et une future version reste protégée. Seule `transferer_entre_comptes` a été modifiée, car elle n'écrit pas dans la table des virements.

`executer_virements_echus` a été recopiée à l'identique depuis `20261211000000_ange_gardien.sql`, avec les retraits de coffre ajoutés à la fin. Les virements gardent ainsi le même comportement.

En comparant la base en ligne au dépôt, on a trouvé une règle d'insertion sur `comptes` ajoutée à la main et absente de toutes les migrations. Elle laissait un client créer des comptes directement, donc des coffres sans limite. La migration la retire, avec une autre règle semblable venue d'une branche jamais fusionnée.

## Les limites

Le client est prévenu seulement dans l'application, sur l'accueil et sur la page Coffres. Il ne reçoit ni courriel ni notification, donc il doit ouvrir l'application pour voir l'alerte.

L'appareil affiché est celui que le navigateur déclare dans son en-tête. Un pirate peut le falsifier, et l'information sert seulement d'indice.

## La vérification

`tests/coffre.spec.ts` suit le parcours complet. A crée le coffre « Impôts » et y range 100,00 $ depuis son compte chèques. A demande un retrait de 40,00 $ avec sa passkey, voit l'alerte sur l'accueil et le compte à rebours, puis l'annule sans que rien ne bouge. A redemande 40,00 $, et après le délai le coffre a 60,00 $ et le compte chèques 40,00 $ de plus.

Le même fichier vérifie qu'un transfert, un virement ou le paiement d'une demande depuis un coffre sont refusés, et qu'une carte sur un coffre est refusée avec une vraie confirmation. Il vérifie aussi qu'un retrait sans passkey, un retrait signé pour 10,00 $ envoyé pour 1 000,00 $ et un retrait plus grand que le solde sont refusés. B ne lit ni n'annule les retraits de A, un 6e coffre et un nom vide sont refusés, et un dernier test affiche la page Coffres dans WebKit avec l'émulation d'un iPhone.

`tests/rls.spec.ts` vérifie qu'un client ne peut insérer directement aucun compte, ni chèques, ni épargne, ni coffre.

Le 19 décembre 2026, les 78 tests de la suite passent sur le site en ligne. Lighthouse donne 100 en accessibilité et 100 en bonnes pratiques sur `/coffres` et `/accueil`, sur ordinateur comme sur mobile.
