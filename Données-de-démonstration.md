# Données de démonstration

Comment chaque nouveau client reçoit des comptes fictifs dès son inscription (T03).

## Pourquoi des données fictives ?

Noclone est une banque fictive. Un client qui vient de s'inscrire n'aurait aucun argent et aucune opération : sa page d'accueil serait vide, et il ne pourrait faire aucun virement. Pour que le site ressemble à une vraie banque dès l'inscription, chaque nouveau client reçoit donc des comptes de démonstration. Aucune vraie donnée bancaire n'est jamais demandée.

## Comment ça marche ?

À chaque création d'une fiche client, le déclencheur `donnees_demo` lance la fonction SQL `creer_donnees_demo()`, écrite par Olwen (migration `20261129000100_donnees_demo.sql`). Elle ouvre un compte chèques et un compte épargne, puis ajoute un mois d'opérations fictives : paies, loyer, épicerie, factures et intérêts. En tout, 20 opérations, qui donnent 2 445,37 $ sur le compte chèques et 5 068,12 $ sur l'épargne.

## Les décisions prises

- Les dates sont relatives au jour de l'inscription, par exemple `now() - interval '30 days'`, pour que l'historique paraisse toujours récent.
- Les montants sont stockés en cents, dans des entiers, pour éviter les erreurs d'arrondi des nombres à virgule. Le solde d'un compte est la somme de ses opérations.
- Le RLS laisse un client lire ses propres comptes et ses opérations, sans pouvoir les modifier. La fonction est en `security definer` pour écrire malgré le RLS, et personne ne peut l'appeler directement : seul le déclencheur l'utilise.
- Les deux soldes de départ portent la mention « (démo) ».

## Ce qu'on a appris

Au début, ce SQL était un fichier à part, `supabase/donnees-demo.sql`. Il a ensuite rejoint les migrations de Supabase, avec le reste du schéma, pour que toute la base soit décrite dans le dépôt, dans l'ordre où elle a été construite. Comme cette migration est déjà appliquée sur Supabase, on ne la modifie plus : pour changer ces données, on crée une nouvelle migration.

## Vérification

Le 9 décembre, on a créé un nouveau compte sur le site en ligne. Il a bien reçu ses deux comptes, avec 2 445,37 $ et 5 068,12 $. C'est aussi ce que verra le professeur s'il s'inscrit pendant la démonstration.

Le détail des tables `comptes` et `operations` se trouve dans [docs/supabase/base-de-donnees.md](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/supabase/base-de-donnees.md).
