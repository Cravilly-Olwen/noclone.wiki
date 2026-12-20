# Journal d'apprentissage de Noclone

Ce Wiki compile ce que nous apprenons sur WebAuthn (passkeys) et l'API QRNG de l'ANU, et les décisions prises pendant le projet.

## Pages

- [Données de démonstration](Données-de-démonstration) : les comptes fictifs créés à l'inscription (T03)
- [WebAuthn et passkeys](WebAuthn-et-passkeys) : ce qu'on a appris, les décisions prises et les difficultés (T04)
- [Hasard quantique](Hasard-quantique) : l'API QRNG de l'ANU et son générateur de secours (T05)
- [Preuve de concept par passkey](WebAuthn-et-passkeys#la-preuve-de-concept-t06) : l'inscription et la connexion de bout en bout (T06)
- [Passkeys, SMS et TOTP](Passkeys,-SMS-et-TOTP) : comparaison des trois méthodes, base de la vidéo (T07)
- [Fiche d'analyse et persona](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/conception/8web101-fiche-analyse-persona-noclone.pdf) : objectifs, persona, besoins et contraintes (T08)
- [Arnaques et parcours de protection](Arnaques-et-parcours-de-protection) : les arnaques visées, racontées avec le persona Marc, et le parcours qui protège le client (T09)
- [Maquettes fil de fer](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/conception/8web101-maquettes-fil-de-fer-noclone.pdf) : les écrans principaux en basse fidélité, l'arborescence du site et les écarts avec le site livré (T10)
- [Base de données](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/supabase/base-de-donnees.md) : le modèle des données, les règles d'accès, les délais et les plafonds (T11)
- [Charte graphique](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/conception/8web101-charte-graphique-noclone.pdf) et [prototype interactif](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/conception/8web101-prototype-interactif-noclone.pdf), la charte du site livré et le premier prototype (T12)
- [Tableau de bord et historique](Tableau-de-bord-et-historique), l'accueil, l'historique de chaque compte et ses filtres (T13)
- [Virements et délai de sécurité](Virements-et-délai-de-sécurité), les virements, les demandes d'argent et leur confirmation par passkey (T14)
- [Connexion, confirmations et Check](Connexion-confirmations-et-Check), la connexion par passkey, les confirmations des opérations sensibles, le Check et la récupération (T15)
- [Coffre à retardement](Coffre-à-retardement), les coffres d'épargne, le retrait confirmé par passkey et son délai annulable (T16)
- [Code de détresse](Code-de-détresse), les deux codes, le faux compte et ce que bloque le serveur sous la contrainte (T17)
- [Billet quantique](Billet-quantique) : le démonstrateur, sa logique et ses difficultés (T18)
- [Bêta et mode démonstration](Bêta-et-mode-démonstration) : une minute pour un jour, et le contenu de la bêta (T19)
- [Tests et accessibilité](Tests-et-accessibilité), les tests automatiques, Lighthouse, le clavier, le zoom et le test d'utilisabilité (T20)
- [Quittes](Quittes), les dépenses entre amis validées par passkey et le règlement de la différence (T21)
- [Scénario de démonstration](Scénario-de-démonstration) et [journal des commits clés](Journal-des-commits-clés), le tour complet du site et les moments qui ont compté (T22)
- Vidéo de présentation, la vidéo de 10 minutes 39 secondes en trois parties, [jointe à la version 1.0.0](https://github.com/Cravilly-Olwen/noclone/releases/tag/v1.0.0), produite par les scripts de docs/video (T23)
- Affiche du projet, au format Lettre avec les codes QR du site, du code et de la vidéo, [en PDF sur main](https://github.com/Cravilly-Olwen/noclone/blob/main/docs/8web101-affiche-noclone.pdf) (T24)
- [Mise en ligne](Mise-en-ligne) : publication sur Vercel, variables et sites autorisés (T25)


## Liens utiles

- [Site de Noclone](https://noclone-fawn.vercel.app) : la version en ligne, mise à jour à chaque fusion dans `main`
- [README du dépôt](https://github.com/Cravilly-Olwen/noclone#readme) : présentation du projet, équipe et lancement en local
- [Tableau des tâches](https://github.com/users/Jerem-ctrl/projects/2) : les 34 tâches du plan avec leur responsable, leur phase et leur échéance

## Comment écrire dans le Wiki

1. On crée une page par sujet.
2. En haut de la page, on indique la tâche concernée, par exemple T25.
3. On y note ce qu'on a appris, les difficultés rencontrées et les décisions prises.
4. On ajoute un lien vers la nouvelle page dans la liste « Pages » ci-dessus.
