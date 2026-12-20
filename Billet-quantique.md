# Billet quantique

Comment fonctionne le démonstrateur de billet quantique, et comment on l'a construit (T18).

## L'idée

Le nom de Noclone vient du théorème de non-clonage. En physique quantique, on ne peut pas copier parfaitement un état qu'on ne connaît pas. Dans les années 1970, Stephen Wiesner en a tiré l'idée d'un billet impossible à contrefaire, publiée en 1983. Ce billet n'existe pas encore, faute de savoir garder des états quantiques intacts. La page [Billet quantique](https://noclone-fawn.vercel.app/billet-quantique) en fait une démonstration simulée.

## Comment marche la démonstration

- La banque émet un billet de seize photons. Chaque photon a un filtre, droit ou penché, et une valeur, 0 ou 1, que seule la banque connaît.
- Le visiteur joue le faussaire. Pour copier un photon, il doit deviner son filtre. S'il se trompe, il lit une valeur au hasard.
- La banque relit chaque photon de la copie avec le bon filtre. Quand le faussaire s'est trompé de filtre, elle lit à son tour une valeur au hasard, et le photon trahit la copie une fois sur deux.
- Chaque photon trahit donc le faux une fois sur quatre, et un faux passe avec une probabilité de (3/4)^16, soit environ 1 %.

## Le hasard

Le billet est tiré avec la route `/api/qrng` de la page [Hasard quantique](Hasard-quantique) (T05), en un seul appel de 22 octets. Pour chaque photon, un octet donne bit par bit le filtre, la valeur et les deux lectures au hasard, celle du faussaire et celle de la banque. Les six derniers octets forment le numéro du billet. Si l'ANU ne répond pas, le générateur de secours prend le relais, et un badge l'indique.

## Les décisions prises

- La logique tient dans `lib/billet.ts`, avec trois fonctions, `emettre`, `copier` et `verifier`. On l'a vérifiée sur 200 000 parties simulées. 1,00 % des faux sont passés, une copie avait en moyenne 4 photons sur 16 qui la trahissaient, et tous les vrais billets ont été acceptés.
- Les photons du billet émis restent cachés jusqu'au verdict, sinon le visiteur pourrait copier sans se tromper.
- Le style vient du modèle Crimson Reach de [Kedhareswer Naidu](https://kedhar.pages.dev), sous licence MIT, avec les images du héros et de la carte de fin. Les polices STIX Two Text et Geist sont sous licence SIL OFL. Les textes des licences sont dans le dossier `licences` du dépôt.
- La page a sa propre mise en page, le groupe de routes `(experience)`, sans l'en-tête du site, qui aurait recouvert les sections figées. Elle garde la mention « Noclone est une banque fictive. ».
- Les animations n'utilisent aucune bibliothèque, seulement une boucle `requestAnimationFrame` et des `ref`, avec des CSS Modules comme le reste du site.
- Les images et les polices sont hébergées dans le projet, et la page n'appelle aucun autre site.
- Avec le mouvement réduit, chaque section s'affiche directement dans son état final, et la démo se joue entièrement au clavier.
- La page est mise en avant sur l'accueil, par une section et une ligne dans la liste des protections, et dans le menu public.
- Depuis le style final du site du 18 décembre (T12), les boutons de la page reprennent le bouton commun rouge, avec un seul bouton plein à la fois. Dans la démonstration, les étapes de côté passent leurs boutons en contour. Ses rouges pleins passent par les variables du site, et seules quelques teintes transparentes du même rouge, dans le guillochage du billet et ses halos, sont encore écrites en valeur. Le halo des textes reste propre à cette page, alors qu'il a été retiré du reste du site.

## Les difficultés rencontrées

- **Les classes du modèle.** Son JavaScript retrouvait ses éléments par leurs noms de classes, que les CSS Modules transforment. On est passé par des `ref`.
- **Le tremblement sur iPhone.** Dans Safari, la barre d'adresse se replie pendant le défilement et change la hauteur de l'écran, si bien que les sections figées se recalculaient sans arrêt. On mesure maintenant la hauteur de l'écran une seule fois, puis seulement quand la largeur change.
- **Les cartes en miroir sur iPhone.** Safari ignore `backface-visibility` quand la face contient des effets qui ont leur propre calque. La boucle cache donc elle-même la face du billet dès qu'un morceau dépasse un quart de tour.

## Vérification

Le 9 décembre 2026, on a joué des parties complètes sur le site en ligne, sur ordinateur et sur iPhone, avec le hasard de l'ANU. On a aussi testé la page dans un navigateur sans interface, à 1 440 et à 390 pixels de large, en mouvement réduit au clavier, et dans WebKit avec l'émulation d'un iPhone.

Depuis, `tests/billet.spec.ts` joue une partie complète sur ordinateur et dans WebKit avec l'émulation d'un iPhone. On émet un billet et on vérifie que la source du hasard s'affiche, « Hasard quantique de l'ANU » ou « Générateur de secours ». On copie le billet, on le fait vérifier et on lit l'un des deux verdicts, « Faux démasqué. » ou « Le faux est passé. ». On rejoue ensuite, et la démonstration repart de la première étape. Aucune erreur n'apparaît dans la console pendant la partie. Sur ordinateur, le test vérifie aussi que `/api/qrng?nombre=16` renvoie 16 octets et une source `anu` ou `secours`, avec `Cache-Control` à `no-store` et sans jamais montrer la clé de l'ANU, et que `nombre=0`, `65` et `abc` sont refusés avec un statut 400.

Avec ce test, les 93 tests de la suite passent sur le site en ligne, où le hasard est venu de l'ANU. Lighthouse donne 100 en accessibilité et 100 en bonnes pratiques sur `/billet-quantique`, sur ordinateur comme sur mobile.
