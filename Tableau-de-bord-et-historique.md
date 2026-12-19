# Tableau de bord et historique

Comment on présente l'accueil de l'espace client et l'historique de chaque compte (T13).

## L'accueil

La page `/accueil` montre les soldes de chaque compte, les cinq dernières opérations tous comptes confondus avec le nom du compte, et les virements en cours. Elle affiche une alerte quand un proche attend votre accord d'ange gardien. Elle se termine par des raccourcis vers les virements, les cartes, le Check, « Un appel ? », les passkeys et l'ange gardien.

Adam en a construit la première version. Chaque compte de « Mes comptes » mène maintenant à son historique, et tout le bloc du compte est cliquable. Sous les dernières opérations, un lien « Voir l'historique » mène à chaque compte. Dans le menu, Accueil reste la page courante sur l'historique d'un compte.

## L'historique d'un compte

La page `/comptes/[id]` montre en haut le nom du compte et son solde, dans le style des montants de la charte, puis un lien de retour à l'accueil.

Quand des virements envoyés depuis ce compte sont en attente, la section « À venir » les montre comme la page Virements. On y retrouve le bénéficiaire, le montant, les badges « En attente », « Attend votre ange gardien » ou « Approuvé par votre ange gardien », et le compte à rebours avant le départ. À la fin du compte à rebours, la page recharge ses données et le virement passe dans l'historique. Un lien mène à la page Virements pour l'annuler.

La section « Historique » regroupe les opérations par jour, de la plus récente à la plus ancienne. Chaque ligne montre le libellé, la catégorie, le montant signé et le solde après l'opération. Trois filtres agissent tout de suite, sans bouton. Ils portent sur la période (30 derniers jours, 90 derniers jours ou tout), sur le sens (tout, entrées ou sorties) et sur une recherche dans le libellé. Un texte annonce aux lecteurs d'écran le nombre d'opérations affichées. La liste montre 50 opérations, puis un bouton « Afficher plus » en ajoute 50 autres.

Le sens d'une opération ne dépend jamais de la couleur seule. Une entrée est en émeraude avec un signe plus, une sortie est en crème avec un vrai signe moins, et un texte réservé aux lecteurs d'écran dit Entrée ou Sortie. Les chiffres gardent la même largeur pour que les montants s'alignent.

## D'où viennent les chiffres

Le solde d'un compte est la somme de ses opérations dans la table `operations`. Avant de lire quoi que ce soit, la page appelle `executer_virements_echus`, comme l'accueil, pour que les virements arrivés à échéance soient déjà comptés.

Le solde après chaque opération se calcule de la plus ancienne à la plus récente, en ajoutant chaque montant au précédent. La liste est ensuite affichée dans l'ordre inverse.

Le solde affiché n'est pas le montant qu'on peut encore envoyer. Pour un nouveau virement, la fonction SQL `creer_virement` calcule un disponible, qui est le solde moins les virements encore en attente sur ce compte. Un virement en attente apparaît donc dans « À venir » sans changer le solde, mais il réduit déjà le disponible.

## La sécurité

Le RLS ne renvoie à un client que ses propres comptes et les opérations de ces comptes. Quand on ouvre l'adresse du compte d'un autre client, la requête ne trouve rien et la page affiche « Ce compte est introuvable » avec un lien vers l'accueil. Un identifiant qui n'a pas la forme d'un uuid donne le même message. La page ne contourne jamais le RLS.

La table `operations` n'a aucune règle d'écriture, donc le navigateur ne peut rien y ajouter ni rien y modifier. Seules les fonctions SQL du serveur y écrivent.

Les tests ouvrent de vrais comptes de test avec la clé publishable seulement. Ils n'utilisent jamais la clé secrète.

## Les décisions prises

Les périodes partent de minuit. Pour « 30 derniers jours », on remonte de 30 jours à partir de minuit le jour même, pour garder des journées entières. Ainsi le « Solde reporté (démo) » d'un nouveau compte reste visible au départ.

Sur téléphone, on montre une liste plutôt qu'un tableau. Chaque opération reste lisible à 390 comme à 320 pixels, sans défilement horizontal, et les filtres passent les uns sous les autres.

Le contenu de l'espace client est placé sous un `Suspense` dans `app/(banque)/layout.tsx`. Next.js 16 avec Cache Components prépare les pages à l'avance, mais l'identifiant du compte n'est connu qu'à la requête. Le menu et la vérification de session lisent l'adresse avec `usePathname`, ce qui doit alors se faire sous `Suspense`, sinon la construction échoue. Le repli reste vide, car l'espace client est déjà caché tant que la session n'est pas vérifiée. Les autres pages restent préparées à l'avance.

Quand l'horloge de l'appareil avance, le compte à rebours finit avant que la base considère le virement échu. Le rechargement arrive alors trop tôt et le virement resterait dans « À venir ». Tant qu'un virement affiché a dépassé son heure sans être parti, la page recharge donc ses données toutes les cinq secondes.

## La vérification

Le test `tests/historique.spec.ts` tourne sur ordinateur et dans WebKit avec l'émulation d'un iPhone. Un compte de test ouvre l'accueil, clique sur son compte chèques et voit « Forfait cellulaire ». Le solde affiché égale la somme des opérations. Le filtre Sorties retire « Solde reporté (démo) », et la recherche trouve « Abonnement de diffusion ». Un deuxième compte qui ouvre l'adresse du compte du premier voit « Ce compte est introuvable ». Un troisième compte fait le Check avec le premier, qui lui envoie un virement avec un délai de 3 jours. L'historique du compte chèques montre alors « À venir » avec le nom du bénéficiaire, le montant, le badge En attente et « Part dans », et celui du compte épargne ne le montre pas.

`tests/pages.spec.ts` charge aussi la page d'historique à 1 440 et à 390 pixels, sans erreur ni défilement horizontal.

Le 19 décembre 2026, les 54 tests de la suite passent sur le site en ligne. Lighthouse donne 100 en accessibilité et 100 en bonnes pratiques sur l'accueil et sur l'historique d'un compte, sur ordinateur comme sur mobile.
