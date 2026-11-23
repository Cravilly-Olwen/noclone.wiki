# WebAuthn et passkeys

Ce que nous avons appris sur les passkeys, la technologie utilisée par Noclone (T04).

## C'est quoi ?

Une **passkey** remplace le mot de passe. Le téléphone ou l'ordinateur de l'utilisateur crée deux clés :

- une **clé privée**, qui ne quitte jamais l'appareil ;
- une **clé publique**, que le site garde.

La clé privée sert à prouver qui on est. La clé publique sert seulement à vérifier cette preuve. Le site ne garde donc aucun secret : même si sa base de données était volée, personne ne pourrait se connecter.

**WebAuthn** est le nom de la technologie du web qui permet d'utiliser les passkeys.

## Comment ça marche ?

**Créer un compte**
1. Le site envoie un code au hasard, valable une seule fois.
2. L'appareil demande l'empreinte, le visage ou le code du téléphone, puis crée les deux clés.
3. Le site garde la clé publique.

**Se connecter**
1. Le site envoie un nouveau code au hasard.
2. L'appareil demande l'empreinte, puis répond au code avec la clé privée.
3. Le site vérifie la réponse avec la clé publique. Si elle est bonne, on est connecté.

## Pourquoi c'est sûr ?

- **Pas de mot de passe** à voler.
- **Ne marche pas sur un faux site** : la passkey ne fonctionne que sur le vrai site.
- **Chaque code ne sert qu'une fois** : une ancienne réponse volée ne sert à rien.
- **Il faut le téléphone et l'empreinte** pour se connecter.

## Pour essayer

Le site [webauthn.io](https://webauthn.io) permet de créer une passkey puis de se connecter avec, sans rien installer.

## Pour Noclone

- La vérification se fait sur le serveur de Supabase, pas dans le navigateur, pour que personne ne puisse la tricher.
- Nous utilisons la bibliothèque SimpleWebAuthn, qui fait les calculs de vérification.

## Sources

- [webauthn.guide](https://webauthn.guide)
- [passkeys.dev](https://passkeys.dev)
- [API Web Authentication (MDN)](https://developer.mozilla.org/fr/docs/Web/API/Web_Authentication_API)
- [webauthn.io](https://webauthn.io)