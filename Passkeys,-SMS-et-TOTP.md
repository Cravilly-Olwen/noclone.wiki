<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Passkeys, codes SMS et TOTP</h1>
<p>Comparaison des trois façons de prouver qui on est, et pourquoi Noclone a choisi les passkeys (T07). Base de la vidéo (T23).</p>
<h2>Les trois méthodes</h2>
<ul>
<li><strong>Code par SMS</strong> : le site envoie un code par message texte, on le recopie.</li>
<li><strong>TOTP</strong> : une application (Google Authenticator) calcule un code qui change toutes les 30 secondes, à partir d'un secret partagé avec le site (RFC 6238). On le recopie.</li>
<li><strong>Passkey</strong> : l'appareil garde une clé privée liée au site. On se connecte avec l'empreinte, le visage ou le NIP, sans rien recopier. Voir <a href="https://claude.ai/chat/WebAuthn-et-passkeys">WebAuthn et passkeys</a>.</li>
</ul>
<h2>Comparaison</h2>

  | SMS | TOTP | Passkey
-- | -- | -- | --
Faux site | Contourné | Contourné | Résiste
Faux conseiller qui demande le code | Contourné | Contourné | Rien à dicter
Usurpation de carte SIM | Contourné | Pas concerné | Pas concerné
Vol de la base du site | Pas concerné | Secrets volés | Clés publiques inutiles
Avis du NIST (2025) | « Restreint » | Pas résistant à l'hameçonnage | Résistant à l'hameçonnage


<h2>Pourquoi un code se fait voler</h2>
<p>Un code est fait pour être recopié, donc on peut le donner à la mauvaise personne : sur un faux site qui le relaie aussitôt au vrai, ou à un faux conseiller au téléphone. Avec l'usurpation de carte SIM, le fraudeur reçoit même les textos de la victime. Une passkey, elle, ne fonctionne que sur le vrai site et ne se dicte pas.</p>
<h2>Limites des passkeys</h2>
<ul>
<li>Si on perd tous ses appareils, il faut un autre moyen de récupérer son compte.</li>
<li>Une passkey créée sur <code>localhost</code> ne marche pas sur le site en ligne.</li>
<li>Elles ne protègent pas d'une personne forcée ou manipulée.</li>
</ul>
<h2>Ce qu'on a décidé pour Noclone</h2>
<p>Passkeys seulement, sans mot de passe, SMS ni TOTP. Les opérations sensibles sont confirmées par passkey, et un code de récupération remplace le lien par courriel (T15). Le délai de sécurité et le code de détresse couvrent ce qu'une passkey ne couvre pas.</p>
<h2>Pour la vidéo</h2>
<p>« Un code se recopie, donc il se vole. Une passkey ne se recopie pas. »</p>
<h2>Sources</h2>
<ul>
<li><a href="https://pages.nist.gov/800-63-4/sp800-63b/authenticators">NIST SP 800-63B-4</a> (2025)</li>
<li><a href="https://datatracker.ietf.org/doc/html/rfc6238/">RFC 6238 : TOTP</a> (IETF, 2011)</li>
<li><a href="https://www.cyber.gc.ca/fr/orientation/facteurs-relatifs-securite-considerer-cartes-sim">Cartes SIM (ITSAP.10.021)</a> et <a href="https://www.cyber.gc.ca/fr/orientation/hameconnage-message-texte-se-proteger-contre-attaques-message-texte-itsap00103">hameçonnage par message texte (ITSAP.00.103)</a>, Centre canadien pour la cybersécurité</li>
<li><a href="https://www.cisa.gov/MFA">Multifactor Authentication</a> (CISA)</li>
<li><a href="https://www.passkeycentral.org/introduction-to-passkeys/how-passkeys-work">How passkeys work</a> (FIDO Alliance)</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Passkeys, codes SMS et TOTP

Comparaison des trois façons de prouver qui on est, et pourquoi Noclone a choisi les passkeys (T07). Base de la vidéo (T23).

## Les trois méthodes

- **Code par SMS** : le site envoie un code par message texte, on le recopie.
- **TOTP** : une application (Google Authenticator) calcule un code qui change toutes les 30 secondes, à partir d'un secret partagé avec le site (RFC 6238). On le recopie.
- **Passkey** : l'appareil garde une clé privée liée au site. On se connecte avec l'empreinte, le visage ou le NIP, sans rien recopier. Voir [[WebAuthn et passkeys](https://claude.ai/chat/WebAuthn-et-passkeys)](WebAuthn-et-passkeys).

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

- [[NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b/authenticators)](https://pages.nist.gov/800-63-4/sp800-63b/authenticators) (2025)
- [[RFC 6238 : TOTP](https://datatracker.ietf.org/doc/html/rfc6238/)](https://datatracker.ietf.org/doc/html/rfc6238/) (IETF, 2011)
- [[Cartes SIM (ITSAP.10.021)](https://www.cyber.gc.ca/fr/orientation/facteurs-relatifs-securite-considerer-cartes-sim)](https://www.cyber.gc.ca/fr/orientation/facteurs-relatifs-securite-considerer-cartes-sim) et [[hameçonnage par message texte (ITSAP.00.103)](https://www.cyber.gc.ca/fr/orientation/hameconnage-message-texte-se-proteger-contre-attaques-message-texte-itsap00103)](https://www.cyber.gc.ca/fr/orientation/hameconnage-message-texte-se-proteger-contre-attaques-message-texte-itsap00103), Centre canadien pour la cybersécurité
- [[Multifactor Authentication](https://www.cisa.gov/MFA)](https://www.cisa.gov/MFA) (CISA)
- [[How passkeys work](https://www.passkeycentral.org/introduction-to-passkeys/how-passkeys-work)](https://www.passkeycentral.org/introduction-to-passkeys/how-passkeys-work) (FIDO Alliance)