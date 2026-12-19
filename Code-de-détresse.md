# Code de détresse

Comment on protège un client forcé d'ouvrir son application, avec un second code qui ouvre un faux compte presque vide sur lequel aucune opération sensible n'aboutit (T17).

La tâche était au nom de Gabriel, mais rien n'était construit. On l'a reprise et terminée le 19 décembre 2026.

## L'arnaque visée

Quelqu'un force le client, sous la menace, à ouvrir l'application et à faire un virement. Refuser serait dangereux, et un geste suspect aussi. Chez Noclone, le client obéit mais tape un second code, réservé aux menaces. Un faux compte presque vide s'ouvre, et rien à l'écran ne trahit la différence. La page [Arnaques et parcours de protection](Arnaques-et-parcours-de-protection) montre comment cette parade s'ajoute aux autres.

## Le parcours

On active les codes sur la page Sécurité de l'espace client, dans la section Code de détresse. Le client choisit un code habituel et un code de détresse de 6 chiffres chacun, différents l'un de l'autre, dans deux champs masqués qui ouvrent le clavier numérique sur téléphone. Il confirme avec sa passkey par le bouton « Activer le code de détresse ». La confirmation `code-detresse` ne signe jamais les codes.

Une fois les codes activés, l'écran « Votre code Noclone » s'affiche à chaque ouverture de l'espace client, avant tout contenu, même si la session est déjà ouverte. Le client tape son code dans le champ « Code à 6 chiffres » puis appuie sur « Ouvrir ». La navigation à l'intérieur de l'espace client ne redemande pas le code.

Avec le code habituel, le client retrouve son vrai compte.

Avec le code de détresse, l'espace client s'ouvre sur un faux compte. On y voit un Compte chèques à 37,12 $ et un Compte épargne à 15,03 $, avec un mois d'opérations crédibles comme la paie, le loyer, l'épicerie ou l'essence, et une carte sur le compte chèques. Le faux compte est créé à l'activation des codes.

L'écran du code est le même pour les deux codes, et le serveur donne exactement la même réponse. Ce sont ensuite les pages habituelles qui se chargent, et c'est le serveur qui leur sert le vrai compte ou le faux.

On désactive le code de détresse sur la page Sécurité, avec la passkey. Les codes, le faux compte et les sessions sont retirés, mais l'historique des ouvertures en détresse reste.

## Ce que fait le serveur en détresse

Chaque session Supabase garde son mode, donné par le dernier code tapé dans cette session. La fonction `en_detresse()` dit si la session courante est en détresse.

Les règles de lecture de `comptes` montrent seulement les comptes factices à une session en détresse, et ne les montrent jamais à une autre session. Les opérations, les cartes, les virements et les retraits de coffre suivent, car leurs règles passent par les comptes. Les demandes d'argent, l'ange gardien, les codes et l'historique des ouvertures ne sont pas visibles en détresse.

`virements_entrants()` et `virements_a_approuver()` ne renvoient rien en détresse.

`utiliser_confirmation()` et `utiliser_confirmation_signee()` échouent en détresse avec « Service indisponible. Réessayez dans un instant. ». Toutes les opérations confirmées par passkey passent par elles. Un virement, le paiement d'une demande, un Check, une nouvelle carte ou un retrait de coffre échouent donc avec ce message banal, comme pendant une panne.

Des déclencheurs complètent ces règles avec le même message. Ils refusent un compte ou une carte créé en détresse, une carte qui y change de compte et tout virement depuis un compte factice. Un autre refuse toute nouvelle passkey pendant 24 heures après une ouverture en détresse, car l'ajout passe par la fonction Edge, qui ne connaît pas le mode de la session.

`transferer_entre_comptes()` refuse tout transfert entre un compte factice et un vrai compte, avec « Compte introuvable. ». Un transfert entre les deux faux comptes reste possible, pour que le faux compte se comporte comme un vrai.

## L'alerte et l'historique

Chaque ouverture en détresse est gardée avec sa date et l'appareil de la requête. De retour avec le code habituel, le client voit sur l'accueil une alerte « Ouverture avec le code de détresse » pendant 7 jours. Elle donne la date, l'heure et l'appareil, par exemple « Chrome sur Linux », avec un lien « Voir la page Sécurité ».

La page Sécurité montre l'historique complet dans « Ouvertures avec le code de détresse ». En détresse, l'alerte et l'historique ne sont jamais affichés, et la section dit seulement que le code n'est pas activé, comme pour un client qui ne l'a jamais activé.

## Les protections

Après 5 codes faux, l'ouverture est bloquée 15 minutes avec « Trop d'essais. Réessayez dans 15 minutes. », même pour le bon code. Un code faux répond « Code incorrect. ».

La base ne garde que les empreintes bcrypt des deux codes. Le site ne peut lire que la date d'activation, jamais les empreintes, même pour leur propriétaire. Un code de 6 chiffres se retrouverait vite à partir de son empreinte.

Les deux codes donnent la même réponse dans le même temps. Le serveur calcule toujours les deux empreintes, quel que soit le code tapé.

## Les fonctions SQL

Tout est dans la migration `20261219020000_code_detresse.sql`.

| Fonction | Rôle |
| --- | --- |
| `en_detresse` | Dit si la session courante est en détresse, pour les règles de lecture |
| `activer_code_detresse` | Enregistre les deux codes avec la passkey et crée le faux compte |
| `desactiver_code_detresse` | Retire les codes, le faux compte et les sessions avec la passkey |
| `code_demande` | Dit si le site doit afficher l'écran du code |
| `ouvrir_avec_code` | Met la session en mode normal ou en détresse |
| `utiliser_confirmation` et `utiliser_confirmation_signee` | Échouent en détresse |
| `virements_entrants` et `virements_a_approuver` | Ne renvoient rien en détresse |
| `transferer_entre_comptes` | Refuse un transfert entre un compte factice et un vrai compte |
| `refuser_creation_detresse` | Déclencheurs `compte_detresse` et `carte_detresse` |
| `refuser_virement_factice` | Déclencheur `virement_factice` |
| `refuser_passkey_apres_detresse` | Déclencheur `passkey_apres_detresse` |

La migration ajoute aussi les tables `codes_ouverture`, `sessions_code` et `ouvertures_detresse`, et le type de compte `factice`. Le détail des tables, des règles d'accès et des plafonds se trouve dans [la doc de la base de données](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/supabase/base-de-donnees.md).

## Les décisions prises

On demande le code à chaque ouverture de l'espace client, même si la session est déjà ouverte. Sous la menace, le client n'a souvent pas à se reconnecter, car son téléphone garde la session. Il doit pourtant pouvoir taper son code de détresse à ce moment-là, sans geste inhabituel.

Le faux compte est servi par le serveur plutôt que par les pages. Les pages lisent leurs données comme d'habitude, et aucune ne sait qu'elle affiche un faux compte. Une page oubliée ou une lecture directe ne peut donc pas montrer le vrai compte.

Les amis et les passkeys restent visibles en détresse. Une liste d'amis vide ou une page Sécurité sans passkey trahirait tout de suite le faux compte.

`ouvrir_avec_code` renvoie son message au lieu de lever une erreur. Une erreur annulerait toute la transaction, donc aussi le compteur des codes faux, et le blocage après 5 essais ne fonctionnerait jamais.

## Les limites

Le code n'est pas un second facteur côté serveur. Une session où aucun code n'a été tapé est en mode normal, et l'écran du code se contourne avec les outils de développement du navigateur. Il protège le client qui obéit sous la menace, pas contre un pirate qui a volé sa session.

Le type `factice` apparaît dans une lecture directe des comptes, même si rien à l'écran ne le montre.

Les 24 heures sans nouvelle passkey touchent aussi le vrai client, revenu avec son code habituel. Elles bloquent aussi la récupération du compte, qui crée une passkey.

Une passkey refusée par le serveur peut rester sur l'appareil, qui l'a déjà créée. Elle y reste inutilisable, et le client doit la retirer lui-même des réglages de l'appareil.

Quelques gestes sans passkey restent possibles en détresse sur un objet réel dont on connaît l'identifiant, comme annuler un virement, bloquer ou supprimer une carte.

Il n'y a pas de parcours pour un code oublié. L'écran du code est demandé avant la page Sécurité, où on désactive les codes.

Les opérations du faux compte datent de l'activation des codes. Avec le temps, sa dernière opération vieillit, alors qu'un vrai compte bouge chaque semaine.

## La vérification

`tests/detresse.spec.ts` suit deux clients checkés. A a de vraies données, un coffre, un virement en attente et une demande d'argent. A active ses codes avec la passkey, et le test vérifie que des codes invalides ou identiques et une activation sans passkey sont refusés.

Le test vérifie ensuite que l'écran du code s'affiche après un rechargement. Le code habituel montre le vrai compte. Le code de détresse ne montre que Compte chèques à 37,12 $ et Compte épargne, sans aucun virement, demande ni coffre réels, et la page Sécurité dit que le code n'est pas activé. La navigation interne ne redemande pas le code. Une lecture directe des comptes, des opérations, des virements, des demandes, des retraits, de l'ange gardien, des codes et de l'historique ne renvoie aucune donnée réelle.

En détresse, un Check et un virement confirmés par une vraie passkey et la création d'un coffre échouent avec « Service indisponible. Réessayez dans un instant. », et un transfert vers un vrai compte est refusé. De retour avec le code habituel, l'accueil montre l'alerte avec la date et l'appareil, la page Sécurité montre une ligne par ouverture en détresse, et aucun argent réel n'a bougé.

Le test vérifie aussi qu'une nouvelle passkey est refusée après une ouverture en détresse. Cinq codes faux bloquent l'ouverture, même pour le bon code, alors que B n'est pas touché, ne voit jamais l'écran du code et ne lit ni les codes ni l'historique de A. Personne ne lit les empreintes. Un dernier test affiche l'écran du code puis le faux accueil dans WebKit avec l'émulation d'un iPhone.

Le 19 décembre 2026, les 87 tests de la suite passent sur le site en ligne. Lighthouse donne 100 en accessibilité et 100 en bonnes pratiques sur `/accueil`, sur `/parametres/securite` et sur l'écran du code, sur ordinateur comme sur mobile.
