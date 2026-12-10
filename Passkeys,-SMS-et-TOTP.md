# Passkeys, codes SMS et TOTP

Comparaison des trois façons de prouver qui on est, et pourquoi Noclone a choisi les passkeys (T07). Cette page sert de base à la vidéo (T23).

## Les trois méthodes

- **Le code par SMS.** Le site envoie un code par message texte, et on le recopie.
- **Le TOTP.** Une application comme Google Authenticator calcule un code qui change toutes les 30 secondes, à partir d'un secret partagé avec le site (RFC 6238). On le recopie aussi.
- **La passkey.** L'appareil garde une clé privée liée au site. On se connecte avec l'empreinte, le visage ou le NIP, sans rien recopier. La page [WebAuthn et passkeys](WebAuthn-et-passkeys) explique son fonctionnement.

## Comparaison

| | SMS | TOTP | Passkey |
|---|---|---|---|
| Faux site | Contourné | Contourné | Résiste |
| Faux conseiller qui demande le code | Contourné | Contourné | Rien à dicter |
| Usurpation de carte SIM | Contourné | Pas concerné | Pas concerné |
| Vol de la base du site | Pas concerné | Secrets volés | Clés publiques inutiles |
| Avis du NIST (2025) | « Restreint » | Pas résistant à l'hameçonnage | Résistant à l'hameçonnage |

## Pourquoi un code se fait voler

Un code est fait pour être recopié, et on peut donc le donner à la mauvaise personne, sur un faux site qui le relaie aussitôt au vrai, ou à un faux conseiller au téléphone. Avec l'usurpation de carte SIM, le fraudeur reçoit même les textos de la victime. Pour le NIST, un code tapé à la main ne peut pas résister à l'hameçonnage, car rien ne le lie à la session en cours. Une passkey, elle, ne fonctionne que sur le vrai site et ne se dicte pas.

## Limites des passkeys

- Si on perd tous ses appareils, il faut un autre moyen de récupérer son compte. Chez Noclone, c'est le code de récupération (T15), un secret à garder soi-même, qui ne sert qu'une fois.
- Une passkey est liée à un seul domaine. C'est ce qui la protège des faux sites, mais celle créée sur `localhost` ne marche donc pas sur le site en ligne.
- Elle ne protège pas d'une personne forcée ou manipulée, qui se connecte elle-même et fait ce qu'on lui dit.

## Ce qu'on a décidé pour Noclone

Noclone utilise seulement des passkeys, sans mot de passe, SMS ni TOTP. Les opérations sensibles sont confirmées par passkey, et un code de récupération remplace le lien par courriel (T15). Pour ce qu'une passkey ne couvre pas, le délai de sécurité laisse le temps d'annuler un virement fait sous la pression (T14). Le code de détresse doit répondre à la contrainte, mais il n'est pas encore construit (T17).

## Pour la vidéo

Le message tient en une phrase. « Un code se recopie, donc il se vole. Une passkey ne se recopie pas. »

1. **Un code se vole.** Un faux site reçoit le code tapé par la victime et le rejoue aussitôt sur le vrai. Avec l'usurpation de carte SIM, le fraudeur reçoit même les textos.
2. **Une passkey ne se donne pas.** Elle est liée au vrai domaine, l'appareil ne la propose pas sur un faux site, et il n'y a rien à dicter au téléphone.
3. **Noclone en tire les conséquences.** La connexion se fait seulement par passkey, et chaque opération sensible est confirmée par passkey. Le code de récupération ne sert qu'en dernier recours, pour remplacer des passkeys perdues.

À l'écran, on peut montrer la connexion à Noclone avec Face ID, sans rien recopier, puis le tableau de comparaison de cette page.

## Vérification

Le 9 décembre 2026, on a relu chaque ligne du tableau avec les sources. L'avis du NIST vient de la version finale de la SP 800-63B-4, publiée en juillet 2025. Elle classe le SMS parmi les authentificateurs restreints, et elle exclut tout code tapé à la main des méthodes résistantes à l'hameçonnage. La connexion par passkey sans rien recopier a été vérifiée en ligne avec T06. Les liens des sources fonctionnent.

## Sources

- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b/authenticators), version finale de juillet 2025
- [RFC 6238, TOTP](https://datatracker.ietf.org/doc/html/rfc6238/) (IETF, 2011)
- [Cartes SIM (ITSAP.10.021)](https://www.cyber.gc.ca/fr/orientation/facteurs-relatifs-securite-considerer-cartes-sim) et [hameçonnage par message texte (ITSAP.00.103)](https://www.cyber.gc.ca/fr/orientation/hameconnage-message-texte-se-proteger-contre-attaques-message-texte-itsap00103), Centre canadien pour la cybersécurité
- [Multifactor Authentication](https://www.cisa.gov/MFA) (CISA)
- [How passkeys work](https://www.passkeycentral.org/introduction-to-passkeys/how-passkeys-work) (FIDO Alliance)
