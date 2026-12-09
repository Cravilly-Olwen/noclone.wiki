# Passkeys, codes SMS et TOTP

Comparaison des trois façons de prouver qui on est, et pourquoi Noclone a choisi les passkeys (T07). Base de la vidéo (T23).

## Les trois méthodes

- **Code par SMS** : le site envoie un code par message texte, on le recopie.
- **TOTP** : une application (Google Authenticator) calcule un code qui change toutes les 30 secondes, à partir d'un secret partagé avec le site (RFC 6238). On le recopie.
- **Passkey** : l'appareil garde une clé privée liée au site. On se connecte avec l'empreinte, le visage ou le NIP, sans rien recopier. Voir [WebAuthn et passkeys](WebAuthn-et-passkeys).

## Comparaison

| | SMS | TOTP | Passkey |
|---|---|---|---|
| Faux site | Contourné | Contourné | Résiste |
| Faux conseiller qui demande le code | Contourné | Contourné | Rien à dicter |
| Usurpation de carte SIM | Contourné | Pas concerné | Pas concerné |
| Vol de la base du site | Pas concerné | Secrets volés | Clés publiques inutiles |
| Avis du NIST (2025) | « Restreint » | Pas résistant à l'hameçonnage | Résistant à l'hameçonnage |

## Pourquoi un code se fait voler

Un code est fait pour être recopié, donc on peut le donner à la mauvaise personne : sur un faux site qui le relaie aussitôt au vrai, ou à un faux conseiller au téléphone. Avec l'usurpation de carte SIM, le fraudeur reçoit même les textos de la victime. Une passkey, elle, ne fonctionne que sur le vrai site et ne se dicte pas.

## Limites des passkeys

- Si on perd tous ses appareils, il faut un autre moyen de récupérer son compte.
- Une passkey créée sur `localhost` ne marche pas sur le site en ligne.
- Elles ne protègent pas d'une personne forcée ou manipulée.

## Ce qu'on a décidé pour Noclone

Passkeys seulement, sans mot de passe, SMS ni TOTP. Les opérations sensibles sont confirmées par passkey, et un code de récupération remplace le lien par courriel (T15). Le délai de sécurité et le code de détresse couvrent ce qu'une passkey ne couvre pas.

## Pour la vidéo

« Un code se recopie, donc il se vole. Une passkey ne se recopie pas. »

## Sources

- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b/authenticators) (2025)
- [RFC 6238 : TOTP](https://datatracker.ietf.org/doc/html/rfc6238/) (IETF, 2011)
- [Cartes SIM (ITSAP.10.021)](https://www.cyber.gc.ca/fr/orientation/facteurs-relatifs-securite-considerer-cartes-sim) et [hameçonnage par message texte (ITSAP.00.103)](https://www.cyber.gc.ca/fr/orientation/hameconnage-message-texte-se-proteger-contre-attaques-message-texte-itsap00103), Centre canadien pour la cybersécurité
- [Multifactor Authentication](https://www.cisa.gov/MFA) (CISA)
- [How passkeys work](https://www.passkeycentral.org/introduction-to-passkeys/how-passkeys-work) (FIDO Alliance)