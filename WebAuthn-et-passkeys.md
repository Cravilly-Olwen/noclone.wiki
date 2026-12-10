# WebAuthn et passkeys

Ce qu'on a appris sur les passkeys, la technologie explorée par Noclone, et comment on les utilise dans le site (T04 et T06).

## C'est quoi ?

Une **passkey** remplace le mot de passe. L'appareil de l'utilisateur, qu'il s'agisse d'un téléphone, d'un ordinateur ou d'une clé de sécurité, crée deux clés pour un site précis.

- La **clé privée** ne quitte jamais l'appareil.
- La **clé publique** est gardée par le site.

La clé privée sert à prouver qui on est, en signant. La clé publique sert seulement à vérifier cette signature. Le site ne garde donc aucun secret, et même si sa base de données était volée, personne ne pourrait se connecter avec.

**WebAuthn** est le standard du W3C et de la FIDO Alliance qui permet aux sites d'utiliser les passkeys depuis le navigateur.

## Comment ça marche ?

**Créer une passkey, à l'inscription**
1. Le site envoie un **défi**, c'est-à-dire un nombre au hasard valable une seule fois.
2. L'appareil demande l'empreinte, le visage ou le NIP, puis crée les deux clés.
3. Le site vérifie la réponse et garde la clé publique.

**Utiliser une passkey, à la connexion**
1. Le site envoie un nouveau défi.
2. L'appareil demande l'empreinte, le visage ou le NIP, puis signe le défi avec la clé privée.
3. Le site vérifie la signature avec la clé publique. Si elle est bonne, on est connecté.

## Pourquoi c'est sûr ?

- Il n'y a **pas de mot de passe** à voler ni à recopier.
- La passkey **ne marche pas sur un faux site**, car elle est liée au domaine du vrai site. Le navigateur refuse de l'utiliser ailleurs, et le serveur vérifie aussi l'origine de chaque réponse.
- **Chaque défi ne sert qu'une fois**, donc une ancienne réponse volée ne sert à rien.
- **Il faut l'appareil et la personne**. L'appareil garde la passkey, et l'empreinte, le visage ou le NIP le déverrouille.

## Les mots à connaître

- Le **défi** (*challenge*) est le nombre au hasard que l'appareil doit signer. Il empêche de rejouer une ancienne réponse.
- L'**authentificateur** garde la clé privée et signe. C'est un téléphone, un ordinateur ou une clé de sécurité comme la Nitrokey.
- Le **domaine du site** (*RP ID*) est l'adresse à laquelle la passkey est liée, ici `noclone-fawn.vercel.app`. L'**origine** est le site exact qui fait la demande, avec son protocole et son port, et le serveur la vérifie à chaque réponse.
- La **vérification de l'utilisateur** confirme que c'est bien le propriétaire de l'appareil, avec l'empreinte, le visage ou le NIP, et pas seulement que quelqu'un a touché un bouton.
- Une **passkey découvrable** (*resident key*) garde aussi l'identifiant du compte dans l'appareil. On peut donc se connecter sans taper son courriel.
- L'**attestation** est une preuve facultative du modèle de l'appareil. Noclone ne la demande pas.
- Le **compteur de signatures** est un nombre que certaines clés augmentent à chaque signature. S'il recule, la passkey a peut-être été copiée.

## Les décisions prises

- **Côté navigateur**, `lib/webauthn.ts` utilise la bibliothèque SimpleWebAuthn (`@simplewebauthn/browser`). Elle appelle `navigator.credentials` et convertit les données binaires en base64url pour les envoyer en JSON.
- **Côté serveur**, la fonction Edge `passkeys` de Supabase vérifie tout avec `@simplewebauthn/server`. Le visiteur peut modifier le JavaScript de son navigateur, c'est pourquoi aucune vérification ne s'y fait.
- **Chaque défi** est gardé 180 secondes dans la table `defis`, puis supprimé dès qu'il est utilisé.
- **On exige la vérification de l'utilisateur**, à la création comme à chaque signature.
- **On exige une passkey découvrable.** À la connexion, le site n'envoie aucune liste de passkeys. Le navigateur propose celles qu'il connaît, personne ne tape de courriel, et on ne révèle pas qui possède un compte.
- **On ne demande pas d'attestation** (`attestationType` vaut `none`). On n'a pas besoin de connaître le modèle de l'appareil, et on évite de collecter cette information.
- **On vérifie le compteur de signatures** et on le met à jour à chaque signature. Beaucoup de passkeys synchronisées entre appareils renvoient toujours 0, et ce contrôle ne les concerne alors pas.
- **À l'inscription**, le compte n'est créé qu'une fois la passkey vérifiée.
- **Pour ouvrir la session**, il faut passer par Supabase Auth, qui ne connaît pas les passkeys. Après la vérification, la fonction lui demande un jeton de connexion à usage unique, celui d'un lien magique, sans envoyer de courriel. Le navigateur l'échange contre une session avec `verifyOtp()`.
- **Les opérations sensibles**, comme l'ajout d'une passkey ou une demande d'argent, sont aussi confirmées par passkey. Le défi contient alors 16 octets au hasard suivis de l'empreinte SHA-256 de l'opération et de ses détails. La signature couvre donc aussi le montant et le motif.

## Les difficultés rencontrées

- **Une clé de sécurité sans NIP est refusée.** Comme on exige la vérification de l'utilisateur, une Nitrokey sans NIP ne peut pas créer de passkey, et le site affiche « Passkey refusée ». Il a suffi de lui définir un NIP dans les réglages de Chrome.
- **Une passkey est liée à son domaine.** Celle créée sur `localhost` ne marche pas sur `noclone-fawn.vercel.app`. La page [Mise en ligne](Mise-en-ligne) l'explique.
- **Les données de WebAuthn sont binaires.** Sans SimpleWebAuthn, il aurait fallu convertir chaque champ entre ArrayBuffer et base64url.
- **Les passkeys proposées par Supabase** cachent la cérémonie WebAuthn et sont encore expérimentales. On a donc écrit la fonction Edge `passkeys` de A à Z, pour comprendre et pouvoir expliquer chaque étape.

## La preuve de concept (T06)

L'inscription et la connexion par passkey sont la première fonctionnalité de bout en bout du site ([T06](https://github.com/Cravilly-Olwen/noclone/issues/6), [PR #32](https://github.com/Cravilly-Olwen/noclone/pull/32)). Un premier prototype en HTML et JavaScript reste dans le dossier `archive` du dépôt.

- La page `app/(auth)/inscription/page.tsx` demande le prénom, le nom et le courriel, puis fait créer la passkey par l'appareil. Une fois la passkey vérifiée, la fonction Edge crée le compte, la fiche client et les comptes de démonstration, et le client arrive directement dans son espace.
- Un courriel déjà utilisé est refusé avant que l'appareil s'ouvre, grâce à la fonction SQL `courriel_existe`, que seule la fonction Edge peut appeler.
- La page `app/(auth)/connexion/page.tsx` fait signer un défi sans demander de courriel. Elle ramène ensuite à la page demandée avant la connexion, sinon à l'accueil de l'espace client.
- `lib/webauthn.ts` regroupe les appels à SimpleWebAuthn et à la fonction Edge `passkeys`, et les pages n'ont jamais à manipuler WebAuthn elles-mêmes.
- Le plan présentait la vérification côté serveur comme une évolution. La preuve de concept la fait déjà, dans la fonction Edge `passkeys`.
- Pendant la vérification, on a supprimé un détour. Après l'inscription, le client passait d'abord par la page de connexion, qui le renvoyait aussitôt vers son espace. Il y arrive maintenant directement ([PR #74](https://github.com/Cravilly-Olwen/noclone/pull/74)).

## Vérification

Le plan demandait de tester les passkeys dans Chrome, Firefox et Safari dès la preuve de concept. Le 9 décembre 2026, sur le site en ligne, on a donc ouvert un compte, on s'est déconnecté, puis on s'est reconnecté sans saisir de courriel.

- Dans Chrome sous Ubuntu, avec une Nitrokey protégée par un NIP.
- Dans Firefox sous Ubuntu, avec la même Nitrokey. La passkey créée dans Chrome y fonctionne aussi, car elle est liée au site et non au navigateur.
- Dans Safari sur iPhone, avec Face ID.

On a aussi vérifié trois cas d'erreur. Une fenêtre de passkey annulée affiche « Opération annulée. Réessayez. », un courriel déjà utilisé est refusé avant que l'appareil s'ouvre, et une page de l'espace client ouverte sans session renvoie vers la connexion, qui y ramène ensuite. Un test automatique a refait ces parcours sur le site en ligne, avec l'authentificateur virtuel de Chromium.

## Pour essayer

Le site [webauthn.io](https://webauthn.io) permet de créer une passkey puis de se connecter avec, sans rien installer.

## Pages liées

- [Passkeys, SMS et TOTP](Passkeys,-SMS-et-TOTP), pourquoi les passkeys plutôt qu'un code (T07)
- [Mise en ligne](Mise-en-ligne), sites autorisés et passkeys liées au domaine (T25)

## Sources

- [Web Authentication (W3C)](https://www.w3.org/TR/webauthn/)
- [webauthn.guide](https://webauthn.guide)
- [passkeys.dev](https://passkeys.dev)
- [API Web Authentication (MDN)](https://developer.mozilla.org/fr/docs/Web/API/Web_Authentication_API)
- [Documentation de SimpleWebAuthn](https://simplewebauthn.dev/docs/packages/server)
- [webauthn.io](https://webauthn.io)
