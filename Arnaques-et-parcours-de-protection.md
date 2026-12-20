# Arnaques et parcours de protection

Les arnaques que Noclone veut déjouer, racontées avec Marc, le persona du projet, et le parcours qui le protège dans chaque cas (T09).

## Pourquoi partir des arnaques ?

En 2025, le Centre antifraude du Canada a reçu plus de 112 000 signalements, pour plus de 704 millions de dollars de pertes. Ce n'est qu'une partie du problème, car seulement 5 à 10 % des fraudes seraient signalées. Noclone part donc des arnaques réelles. Chaque protection en vise une précise, et le site présente chacune par l'arnaque qu'elle déjoue.

Les scénarios suivent Marc, le persona de la [fiche d'analyse](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/conception/8web101-fiche-analyse-persona-noclone.pdf) (T08). Il a 46 ans, dirige une petite entreprise de rénovation à Chicoutimi et fait tout sur son téléphone, entre deux chantiers.

## La fausse facture

**L'arnaque.** Marc reçoit le courriel d'un fournisseur habituel qui annonce de nouvelles coordonnées bancaires. Le compte du fournisseur a été piraté, et la facture est fausse. Au printemps, Marc a ainsi perdu 8 400 $, car le virement était déjà parti.

**Le parcours dans Noclone.**
1. Marc ne peut pas saisir de nouvelles coordonnées. Noclone n'envoie de l'argent qu'à un ami checké, c'est-à-dire quelqu'un rencontré une fois en personne pour faire le Check, et le compte du fraudeur n'en fait pas partie.
2. S'il paie par erreur la mauvaise personne, l'argent ne part pas tout de suite. Chaque virement attend au moins un jour, un minimum imposé par le serveur.
3. Pendant ce délai, le compte à rebours reste affiché, et un clic suffit pour annuler. Aucune passkey n'est demandée, car annuler protège le client.

**Où le voir.** La page Virements de l'espace client, dans la bêta (T14).

## Le faux conseiller

**L'arnaque.** Un escroc appelle en se présentant comme un employé du service des fraudes de la banque, ou comme un policier. L'afficheur peut montrer le nom de la vraie banque, car il se falsifie facilement. L'escroc affirme que le compte est compromis et presse sa victime de déplacer son argent vers un « compte sécurisé », en gardant le secret. Le père de Marc a reçu cet appel. En 2025, le Centre antifraude du Canada a recensé 1 137 victimes de ces faux enquêteurs, pour 28,3 millions de dollars de pertes.

**Le parcours dans Noclone.**
1. Pendant l'appel, Marc ouvre « Est-ce vraiment nous ? » et vérifie l'appel en cours. Si aucun conseiller de Noclone ne l'appelle, le site lui dit de raccrocher. Si l'appel est réel, il affiche le prénom du conseiller et un code à 4 chiffres que celui-ci doit lire.
2. Le « compte sécurisé » de l'escroc ne peut rien recevoir, puisque ce n'est pas un ami checké, et un inconnu au téléphone ne peut pas le devenir.
3. Comme pour la fausse facture, un virement déjà fait attend au moins un jour et s'annule en un clic.

**Où le voir.** La page « Est-ce vraiment nous ? », ouverte par le lien « Un appel ? » du menu, et la page Virements, dans la bêta (T34 et T14). En démonstration, le bouton « Simuler un appel de Noclone » remplace les vrais conseillers.

## Le compte piraté d'un proche

**L'arnaque.** Un pirate prend le compte Messenger ou Instagram de la fille de Marc, puis écrit à son père pour réclamer de l'argent en urgence. Le message vient du vrai compte, avec la vraie photo, et Marc le croit.

**Le parcours dans Noclone.**
1. Une seule fois, en personne, Marc et sa fille se checkent. L'un confirme avec sa passkey et affiche un code QR valable deux minutes, puis l'autre le scanne et confirme avec la sienne.
2. Ensuite, chaque demande d'argent est signée par la passkey de son auteur, montant et motif compris, puis envoyée par un lien, sur Messenger, Instagram ou Snapchat.
3. En ouvrant le lien, Marc voit que la demande est signée par sa fille, et depuis quand ils sont checkés. Un lien inventé ou modifié par le pirate ne mène à aucune demande, et la page met en garde.
4. Payer une demande signée crée un virement avec un délai court, de six heures, qui laisse encore le temps d'annuler une erreur.

**Où le voir.** Les pages Amis et Check, et la page d'une demande, dans la bêta (T15).

## L'hameçonnage

**L'arnaque.** Un courriel ou un texto mène vers une copie parfaite du site de la banque. Marc, qui utilise le même mot de passe presque partout, y tape ce mot de passe et le code reçu par SMS, que le fraudeur rejoue aussitôt sur le vrai site. En 2025, l'hameçonnage figurait parmi les dix fraudes les plus signalées au Canada, avec 2 869 signalements.

**Le parcours dans Noclone.**
1. Marc n'a ni mot de passe ni code à recopier. Il se connecte avec une passkey, déverrouillée par son empreinte, son visage ou son NIP.
2. La passkey est liée à l'adresse de Noclone. Sur le faux site, son téléphone ne la propose pas, et le serveur refuserait de toute façon une réponse venue d'une autre adresse.
3. Les opérations sensibles, comme un Check, une demande d'argent ou le déblocage d'une carte, demandent à nouveau la passkey. Une session volée ne suffit donc pas.

**Où le voir.** Les pages Inscription et Connexion, dans la bêta (T04, T06 et T15). Les pages [WebAuthn et passkeys](WebAuthn-et-passkeys) et [Passkeys, SMS et TOTP](Passkeys,-SMS-et-TOTP) expliquent pourquoi.

## La carte perdue ou volée

**L'arnaque.** Marc perd sa carte sur un chantier, et quelqu'un s'en sert avant qu'il s'en aperçoive. Un voleur qui a aussi pris son téléphone déverrouillé peut tenter de la réactiver.

**Le parcours dans Noclone.**
1. Marc bloque sa carte en un clic, sans passkey, pour réagir le plus vite possible.
2. La débloquer demande sa passkey. Un voleur qui tient le téléphone ne peut donc pas la réactiver.

**Où le voir.** La page Cartes de l'espace client, ajoutée après la bêta (T29, en cours).

## Le piratage du compte

**L'arnaque.** Un pirate qui a pris le contrôle du compte veut le vider avant que Marc remarque quoi que ce soit, par exemple en pleine nuit. L'argent des impôts de l'entreprise serait le premier visé.

**Le parcours prévu.**
1. Marc range l'argent des impôts dans un coffre, séparé de son compte courant.
2. Un retrait du coffre ne se fait qu'après plusieurs jours, et Marc est prévenu dès la demande.
3. Il a le temps d'annuler la demande et de reprendre la main sur son compte.

**Où le voir.** La page Coffres de l'espace client, ouverte depuis l'accueil (T16).

## La contrainte

**L'arnaque.** Quelqu'un force Marc, sous la menace, à ouvrir l'application et à faire un virement.

**Le parcours prévu.**
1. Marc choisit à l'avance un second code, réservé aux menaces.
2. Sous la contrainte, il le tape à la place de son code habituel, sans geste suspect.
3. Un faux compte presque vide s'ouvre, identique en apparence au vrai.

**Où le voir.** On active le code de détresse sur la page Sécurité de l'espace client (T17).

## Le faux billet

Le billet quantique ne répond pas à un besoin direct de Marc. C'est le démonstrateur du projet. La banque émet un billet de seize photons, le visiteur tente de le copier, puis la banque vérifie la copie photon par photon, et un faux ne passe qu'environ une fois sur cent. La page [/billet-quantique](https://noclone-fawn.vercel.app/billet-quantique) du site est ouverte sans compte, et la page [Billet quantique](Billet-quantique) du Wiki explique son fonctionnement (T18).

## Les scénarios guidés des tests

La fiche d'analyse prévoit deux mesures auprès de testeurs extérieurs au projet (T20). Ces scénarios les préparent, avec deux comptes de démonstration déjà checkés.

- **La fausse facture.** Le testeur paie une facture de 1 250 $ à l'ami checké qu'on lui indique. Une fois le virement fait, on lui annonce que la facture était fausse. On chronomètre le temps qu'il met à retrouver et annuler le virement, avec une cible de 30 secondes pour 3 testeurs sur 4.
- **La demande d'argent.** Le testeur ouvre d'abord le lien d'une demande signée, puis le même lien modifié, qui affiche l'avertissement. Pour chacun, on lui demande « Enverriez-vous l'argent ? ». La cible est que les 4 testeurs refusent la demande non vérifiée, et que 3 sur 4 acceptent la vérifiée en moins de 5 secondes.

## Les décisions prises

- **Une protection pour chaque arnaque.** Une fonctionnalité n'entre dans Noclone que si elle déjoue une arnaque précise, et l'accueil public présente chacune par son arnaque.
- **Protéger en un clic, débloquer avec une passkey.** Ce qui protège le client se fait tout de suite et sans passkey, comme annuler un virement ou bloquer une carte. Ce qui pourrait servir un fraudeur la demande, comme débloquer une carte, faire un Check ou signer une demande d'argent.
- **Le serveur applique les règles.** Le délai minimal, le Check obligatoire et le montant signé sont vérifiés dans les fonctions SQL et dans la fonction Edge, jamais seulement dans la page, qu'un fraudeur pourrait modifier.
- **Un inconnu ne reçoit jamais d'argent.** Un virement ne part que vers un ami checké, ce qui coupe la fausse facture et le faux conseiller dès le départ.
- **Le temps joue pour le client.** Les fraudeurs comptent sur l'urgence, et les délais leur retirent cet avantage. En démonstration, une minute compte pour un jour, comme l'explique la page [Bêta et mode démonstration](Bêta-et-mode-démonstration).

## Ce qui reste à faire

- En bonus, la suite de [Quittes](Quittes) (T21), qui existe maintenant en version minimale. Il reste la fréquence choisie à deux, le règlement automatique à l'échéance, la contestation sous 24 heures, la limite fixée au Check et la détection des amis proches par Bluetooth.
- En bonus, le journal d'accès (T33), pour savoir qui a consulté son dossier.

## Vérification

Le 9 décembre 2026, on a refait sur le site en ligne chaque parcours disponible, avec deux comptes de test, l'un dans Chrome sur ordinateur et l'autre dans Safari sur iPhone. Le Check, la demande signée et son lien modifié, le virement annulé pendant son délai, la vérification d'un appel et le blocage d'une carte se comportent comme décrit. La connexion par passkey et le billet quantique avaient déjà été vérifiés avec T06 et T18.

## Sources

- [Palmarès des 10 fraudes les plus courantes en 2025, Centre antifraude du Canada](https://antifraudcentre-centreantifraude.ca/features-vedette/2026/02/top-fraud-2025-fraudes-plus-courantes-fra.htm)
- [Le Mois de la prévention de la fraude met en lumière les crimes cachés, Bureau de la concurrence, mars 2026](https://www.canada.ca/fr/bureau-concurrence/nouvelles/2026/03/le-mois-de-la-prevention-de-la-fraude-met-en-lumiere-les-crimes-caches.html)
- [La fraude de l'enquêteur bancaire, TD](https://actualites.td.com/ca/fr/article/comment-fonctionne-la-fraude-de-lenqu%C3%AAteur-bancaire-et-comment-puis-je-men-prot%C3%A9ger)
- [Fiche d'analyse et persona (T08)](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/conception/8web101-fiche-analyse-persona-noclone.pdf)
