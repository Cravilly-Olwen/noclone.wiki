# Hasard quantique

Comment le site obtient des nombres vraiment aléatoires auprès de l'API QRNG de l'ANU (T05).

## Pourquoi l'ANU ?

Le démonstrateur de billet quantique (T18) a besoin de vrai hasard. Un générateur classique calcule ses nombres avec un algorithme. L'Australian National University mesure, elle, les fluctuations quantiques du vide avec un laser : ses nombres sont imprévisibles par nature. Elle les met à disposition par une API.

## Ce qu'on a appris sur l'API

L'ancien service, gratuit et sans clé (qrng.anu.edu.au), a été remplacé par ANU Quantum Numbers. Il faut maintenant créer un compte sur quantumnumbers.anu.edu.au pour obtenir une clé personnelle.

- Adresse : `https://api.quantumnumbers.anu.edu.au`, avec la clé dans l'en-tête `x-api-key`.
- Paramètres : `length`, de 1 à 1024 valeurs, et `type`, par exemple `uint8` pour des entiers de 0 à 255.
- Réponse : un objet JSON avec `success`, `type`, `length` et `data`, le tableau des valeurs.
- Sans clé valide, l'API répond 403. Au-delà du quota, elle répond 429.
- L'offre gratuite donne droit à 100 requêtes par mois. C'est le nombre de requêtes qui compte, pas le nombre de valeurs : demander 1024 nombres coûte autant qu'en demander un seul.

## Comment on l'utilise dans Noclone

Le site interroge l'ANU depuis le serveur, par la route `GET /api/qrng?nombre=16`. Le code se trouve dans `lib/qrng.ts` et `app/api/qrng/route.ts`. Voici une réponse obtenue sur le site en ligne le 9 décembre 2026 :

```json
{"octets":[91,134,222,38,73,126,154,63],"source":"anu"}
```

- La clé reste côté serveur, dans la variable `ANU_QRNG_API_KEY`. Elle n'apparaît ni dans le dépôt, ni dans le navigateur. La page [Mise en ligne](Mise-en-ligne) explique où elle est rangée.
- Pour ménager le quota, le serveur demande 1024 octets d'un coup, les garde en réserve et les distribue au fur et à mesure. Avec des demandes de 16 octets, une requête à l'ANU sert 64 appels, et chaque octet ne sert qu'une fois.
- Une demande est limitée à 64 octets, pour qu'un visiteur ne puisse pas vider la réserve en quelques appels.
- Si la clé manque, si l'ANU ne répond pas en 5 secondes ou si elle refuse la requête, le serveur passe à `crypto.getRandomValues`, comme prévu dans le tableau des risques. Le champ `source` vaut alors `"secours"` au lieu de `"anu"`, et le billet quantique pourra l'afficher.
- La réponse n'est jamais mise en cache (`Cache-Control: no-store`), pour que chaque appel reçoive de nouveaux nombres.

## Les difficultés

- La documentation de l'ANU ne s'affiche qu'avec JavaScript, et beaucoup d'exemples en ligne utilisent encore l'ancien service sans clé.
- Avec 100 requêtes par mois, chaque essai compte. C'est ce qui nous a fait choisir la réserve de 1024 octets.

## Tests réalisés

- En local avec la clé : `source` vaut `"anu"`, et les octets changent à chaque appel.
- En local avec une clé invalide : l'ANU répond 403, `source` vaut `"secours"` et un avertissement s'affiche dans le terminal.
- `nombre=0`, `nombre=65` ou `nombre=abc` : erreur 400.
- En ligne, sur ordinateur et sur téléphone : `source` vaut `"anu"`.

## Limites connues

- La réserve est gardée en mémoire : elle disparaît quand le serveur redémarre, et sur Vercel chaque instance a la sienne. Au pire, cela coûte quelques requêtes de plus.
- Rien n'empêche quelqu'un d'appeler la route en boucle pour épuiser le quota. Le site continuerait quand même de fonctionner grâce au générateur de secours.
