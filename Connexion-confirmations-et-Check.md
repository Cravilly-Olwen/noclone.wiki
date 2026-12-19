# Connexion, confirmations et Check

Comment on se connecte sans mot de passe, comment on confirme une opération sensible avec sa passkey, comment deux amis se vérifient en personne et comment on récupère un compte (T15).

## La connexion par passkey

Le client se connecte avec son empreinte, son visage ou son NIP, sans mot de passe et sans courriel. La page [WebAuthn et passkeys](WebAuthn-et-passkeys) explique le protocole, et cette section résume ce que vérifie la fonction Edge `passkeys`.

La fonction Edge crée d'abord un défi aléatoire. Il est gardé dans la table `defis` pendant 180 secondes, et il est supprimé dans la même requête qui le lit, donc il ne sert qu'une fois. Seuls les sites listés dans le secret `SITES_AUTORISES` sont acceptés. La signature doit venir de ce site et viser son domaine, sinon elle est refusée.

La vérification de l'utilisateur est exigée. Une passkey ne suffit donc pas, il faut aussi l'empreinte, le visage ou le NIP sur l'appareil. À chaque signature, la fonction Edge met à jour le compteur de signatures de la passkey, ce qui aide à repérer une passkey clonée.

Une fois la signature vérifiée, la fonction Edge crée un jeton de connexion à usage unique. Le navigateur l'échange contre une session Supabase, et le client arrive sur l'accueil ou sur la page qu'il voulait ouvrir.

## Les confirmations

Une session volée ne doit pas suffire pour une opération sensible. Même si quelqu'un prend la session d'un client, il lui faut encore la passkey et le geste du client sur son appareil.

Pour confirmer une opération, la fonction Edge crée un défi qui contient 16 octets aléatoires suivis de l'empreinte SHA-256 de l'opération et de ses détails, comme le montant ou le bénéficiaire. La signature couvre donc aussi le contenu. La fonction Edge enregistre ensuite une confirmation valable 2 minutes, pour cette opération seulement. La fonction SQL de l'opération la supprime en la lisant, elle ne sert donc qu'une fois. Quand des détails sont signés, la fonction SQL vérifie qu'ils sont exactement ceux de l'opération réalisée.

Dans le code de main, ces opérations demandent une confirmation.

- `check` pour afficher son code Check et pour valider celui d'un ami
- `demande-argent` pour signer une demande d'argent
- `envoyer-virement` pour envoyer un virement
- `payer-demande` pour payer une demande d'argent
- `approuver-virement` pour approuver le virement d'un proche en tant qu'ange gardien
- `choisir-ange-gardien` pour choisir son ange gardien ou baisser son seuil
- `ajouter-passkey` pour ajouter une passkey sur un autre appareil
- `supprimer-passkey` pour supprimer une passkey
- `code-recuperation` pour créer un code de récupération
- `ajouter-carte` pour ajouter une carte
- `debloquer-carte` pour débloquer une carte

Les gestes qui protègent le client restent sans passkey, comme annuler un virement, refuser une demande, refuser un virement en tant qu'ange gardien ou bloquer une carte.

## Le Check

Deux amis se vérifient une fois en personne. Le premier affiche son code Check en QR, et le second le scanne, ce qui ouvre la page du Check avec le code dans l'adresse. Les deux confirment avec leur passkey. Le code vaut 2 minutes et il est supprimé dès qu'il sert, il ne sert donc qu'une fois. Un client ne peut pas valider son propre code.

Une fois le Check fait, les deux clients deviennent amis checkés. Chacun peut lire le prénom et le nom de l'autre, lui envoyer un virement, lui demander de l'argent ou le choisir comme ange gardien. Un inconnu ne peut rien recevoir ni rien demander. Les demandes d'argent signées sont expliquées dans la page [Virements et délai de sécurité](Virements-et-délai-de-sécurité).

## La récupération du compte

Un client qui a perdu toutes ses passkeys récupère son compte avec son courriel et un code de récupération noté sur papier. Il crée ce code depuis la page Sécurité, après une confirmation par passkey. Le code compte 24 caractères, affichés en six groupes de quatre. Il n'est affiché qu'une fois, et la base ne garde que son empreinte SHA-256. Un nouveau code remplace l'ancien.

Sur un nouvel appareil, le client donne son courriel et son code, puis crée une nouvelle passkey. Le code n'est utilisé qu'une fois la nouvelle passkey vérifiée, pour qu'une opération annulée ne le fasse pas perdre. Il est alors supprimé et ne sert plus. Le message d'erreur est le même pour un courriel inconnu et pour un code faux, pour ne pas révéler qui a un compte. Le client arrive ensuite sur la page Sécurité, où il peut créer un nouveau code.

On garde une limite connue. Après une récupération, les anciennes passkeys restent enregistrées. Dans le test, le compte a 2 passkeys après la récupération, celle de l'appareil perdu et la nouvelle. Le client retire l'ancienne depuis la page Sécurité.

## Qui a fait quoi

Olwen a construit la connexion par passkey, les confirmations, le Check, les demandes d'argent signées et la récupération du compte dans les PR #32, #34, #38, #40 et #42. On a vérifié l'inscription et la connexion dans les PR #74 et #75. On a relu la fonction Edge et le SQL de T15 le 19 décembre 2026, puis ajouté les tests de la connexion, du Check et de la récupération dans la PR #103.

## La vérification

`tests/passkeys.spec.ts` vérifie qu'un client déconnecté se reconnecte avec sa passkey et arrive sur l'accueil, et qu'un appareil sans passkey ne se connecte pas. Il vérifie qu'une confirmation obtenue pour le Check ne permet pas d'envoyer un virement. Il vérifie aussi que le Check refuse un code sans confirmation, le code du client lui-même et un code déjà utilisé, avec le message exact de chaque refus. Enfin, il récupère un compte sur un appareil neuf avec son code, puis vérifie que le même code et un code faux sont refusés.

`tests/regles.spec.ts` vérifie qu'une confirmation ne sert qu'une fois et qu'une demande de plus de 1 000 $ est refusée, même avec une confirmation signée. `tests/virements.spec.ts` vérifie qu'envoyer un virement ou payer une demande sans confirmation est refusé, et qu'une confirmation pour 12,34 $ ne permet pas d'envoyer 1 000 $.

Le 19 décembre 2026, les 67 tests de la suite passent sur le site en ligne.
