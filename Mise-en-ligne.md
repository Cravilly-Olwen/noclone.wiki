# Mise en ligne

Comment le site de Noclone est publié, et ce qu'il faut savoir avant d'y toucher (T25).

## Où est le site ?

Le site est en ligne sur [noclone-fawn.vercel.app](https://noclone-fawn.vercel.app). Le projet Vercel est sur le compte de Jeremy, qui l'a repris d'Olwen le 9 décembre 2026, et il est relié au dépôt GitHub : à chaque fusion dans `main`, il reconstruit le site et met la production à jour tout seul, sans aucune commande à lancer. Pour chaque pull request, il crée aussi une prévisualisation, avec sa propre adresse, qu'on retrouve dans les vérifications de la PR. Ces prévisualisations peuvent demander de se connecter à Vercel avant de s'afficher.

## Les variables de Supabase

Le site a besoin de deux valeurs publiques pour parler à Supabase : l'adresse du projet (`NEXT_PUBLIC_SUPABASE_URL`) et la clé publishable (`NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY`). Next.js les écrit dans le code au moment du build. Elles sont dans deux fichiers à la racine du dépôt : `.env`, utilisé partout, et `.env.production`, lu au build sur Vercel. Ces fichiers ne contiennent que des valeurs publiques, jamais de clé secrète. Si on change un jour de projet Supabase, il faut donc modifier les deux.

## Les sites autorisés

La fonction Edge `passkeys` refuse les requêtes qui viennent d'un site qu'elle ne connaît pas. Elle n'accepte que les adresses listées dans son secret `SITES_AUTORISES`, séparées par des virgules. Pour tester sur une autre adresse, par exemple une prévisualisation Vercel, il faut d'abord l'ajouter à ce secret. Seul le propriétaire du projet Supabase peut le modifier.

## Pourquoi une passkey est refusée

Une passkey est liée au domaine du site où elle a été créée. Une passkey créée sur `localhost` ne marche donc pas sur `noclone-fawn.vercel.app`, et c'est justement ce qui la protège contre les faux sites.

Noclone exige aussi que l'appareil vérifie la personne, avec un PIN, l'empreinte ou le visage. Une clé de sécurité sans PIN ne peut pas faire cette vérification, et elle est donc refusée. Il suffit de lui définir un PIN pour qu'elle soit acceptée.

## La clé de l'API de l'ANU

Le billet quantique utilise une clé secrète, `ANU_QRNG_API_KEY`, qui n'est jamais dans le dépôt. En local, elle va dans `.env.local`. En ligne, elle est dans les variables d'environnement du projet Vercel, avec le type Secret : sa valeur ne peut plus être relue après l'enregistrement. Seul Jeremy, propriétaire du projet Vercel, peut l'ajouter ou la changer. Une variable ajoutée ou modifiée ne s'applique qu'aux nouveaux déploiements : il faut donc redéployer le site après l'avoir changée. Sans cette clé, le site fonctionne quand même, avec le générateur de secours.
