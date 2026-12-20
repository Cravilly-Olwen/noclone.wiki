# Scénario de démonstration

Le tour complet des protections de Noclone, en onze étapes qu'on refait soi-même sur le site en ligne (T22).

Le tour dure environ 10 minutes, soit à peu près une minute par étape. Chaque étape donne le geste à faire, ce qu'on doit voir à l'écran, le temps d'attente et la protection montrée.

## Avant de commencer

- On ouvre [le site de Noclone](https://noclone-fawn.vercel.app) sur deux appareils, un ordinateur et un téléphone. Chacun aura son propre compte, créé à l'étape 2.
- Les deux appareils doivent pouvoir créer une passkey, donc avoir une empreinte, un visage ou un NIP déjà configuré.
- Sur le téléphone, on utilise le navigateur par défaut, car c'est lui que l'appareil photo ouvre pendant le Check.
- On retient la règle de la démonstration, une minute pour un jour. Un bandeau la rappelle en haut de l'espace client, et la page [Bêta et mode démonstration](Bêta-et-mode-démonstration) donne tous les délais.
- Noclone est une banque fictive. On n'entre aucune vraie donnée bancaire.

Dans la suite, Julie est sur l'ordinateur et Marc sur le téléphone. On peut prendre d'autres prénoms.

## Le parcours

### 1. La vitrine

- **Le geste.** Sur l'ordinateur, on ouvre le site et on clique sur « Voir les protections ».
- **À l'écran.** Le titre « Copiez-nous. Vous n'y arriverez pas. », puis la liste « Une protection pour chaque arnaque », qui met une arnaque en face de chaque protection.
- **L'attente.** Aucune.
- **La protection.** On part toujours d'une arnaque précise, comme l'explique [Arnaques et parcours de protection](Arnaques-et-parcours-de-protection).

### 2. L'inscription par passkey

- **Le geste.** Sur chaque appareil, on clique sur « Ouvrir un compte », on remplit le prénom, le nom et le courriel, puis on appuie sur « Ouvrir mon compte ». On confirme avec l'empreinte, le visage ou le NIP. Les deux comptes prennent deux courriels différents.
- **À l'écran.** « Aucun mot de passe. » en haut du formulaire, « Confirmez sur votre appareil. » pendant la création, puis « Bonjour Julie » sur l'accueil.
- **L'attente.** Aucune.
- **La protection.** Sans mot de passe, il n'y a rien à voler par hameçonnage. Le détail est dans [WebAuthn et passkeys](WebAuthn-et-passkeys).

### 3. L'accueil et l'historique d'un compte

- **Le geste.** Sur l'ordinateur, on lit l'accueil, puis on clique sur « Voir l'historique du compte chèques ». On tape « épicerie » dans « Rechercher dans le libellé ».
- **À l'écran.** Un Compte chèques à 2 445,37 $ et un Compte épargne à 5 068,12 $, puis « Dernières opérations ». Dans l'historique, la recherche affiche « 2 opérations affichées. ».
- **L'attente.** Aucune.
- **La protection.** Un client qui retrouve vite ses opérations repère celle qu'il n'a pas faite. Voir [Tableau de bord et historique](Tableau-de-bord-et-historique).

### 4. Le Check en personne

- **Le geste.** Sur l'ordinateur, on ouvre « Amis », puis « Faire un Check », et on appuie sur « Afficher mon code ». Marc scanne le code QR avec l'appareil photo du téléphone, puis appuie sur « Valider le Check ». Chacun confirme avec sa passkey.
- **À l'écran.** Sous le code QR, « Expire dans » et un compte à rebours. Sur le téléphone, « Faites-le seulement si votre ami est devant vous. ». À la fin, « Check réussi. Vous et Marc êtes maintenant amis checkés. » sur l'ordinateur, et le même message avec Julie sur le téléphone.
- **L'attente.** Quelques secondes, le temps que l'ordinateur voie la validation. Le code reste valable 2 minutes, en temps réel.
- **La protection.** Un pirate à distance ne peut pas voir ce code, et seul un ami checké peut demander ou recevoir de l'argent. Voir [Connexion, confirmations et Check](Connexion-confirmations-et-Check#le-check).

### 5. La demande d'argent signée, puis son lien modifié

- **Le geste.** Sur l'ordinateur, dans « Amis », on choisit Marc, 25,00 $ et le motif « Pizza de vendredi », puis on appuie sur « Signer la demande ». On envoie le lien à Marc, qui l'ouvre, ou qui retrouve la demande dans « Mes demandes » sur sa page Amis. Ensuite, on remplace le dernier caractère du lien par un autre chiffre et on ouvre ce faux lien.
- **À l'écran.** « Demande signée. Envoyez ce lien à votre ami. » chez Julie. Chez Marc, le vrai lien montre « Demande vérifiée », avec la date de la signature et celle du Check. Le lien modifié montre « Attention, demande non vérifiée » et « N'envoyez pas d'argent. ».
- **L'attente.** Aucune. On peut laisser la demande sans réponse. Si Marc la paie avec « Payer dans 6 heures », l'argent part après 15 secondes.
- **La protection.** Un pirate qui vole le compte Instagram d'un ami ne peut pas fabriquer une demande vérifiée. Voir [les demandes d'argent](Virements-et-délai-de-sécurité#les-demandes-dargent).

### 6. Le virement confirmé, puis annulé

- **Le geste.** Sur l'ordinateur, dans « Virements », on choisit le compte chèques, Marc, 40,00 $ et 3 jours, puis on appuie sur « Envoyer dans 3 jours » et on confirme avec la passkey. On montre le virement en attente, puis on clique sur « Annuler le virement ».
- **À l'écran.** Dans « En attente », « Part dans » et un compte à rebours. Chez Marc, la page Virements montre « À recevoir » et « Arrive dans ». Après l'annulation, la ligne passe dans « Historique » avec « Annulé ».
- **L'attente.** Aucune si on annule tout de suite. Sans annulation, le virement part après 3 minutes.
- **La protection.** Un faux conseiller compte sur la panique, et le délai laisse le temps de raccrocher. L'annulation se fait en un clic, sans passkey. Voir [Virements et délai de sécurité](Virements-et-délai-de-sécurité).

### 7. Le coffre et son retrait annulé

- **Le geste.** Sur l'accueil, on clique sur « Ranger de l'argent dans un coffre ». On crée un coffre « Voyage » avec « Créer le coffre », on y met 100,00 $ avec « Ranger dans le coffre », puis on demande 50,00 $ avec « Demander le retrait » et la passkey. On retourne sur l'accueil, on clique sur « Voir mes coffres », puis sur « Annuler la demande ».
- **À l'écran.** « Coffre « Voyage » créé. », puis « Retrait demandé. Le coffre s'ouvre dans 3 jours. » et « S'ouvre dans » avec un compte à rebours. Sur l'accueil, l'alerte « Retrait de coffre demandé » donne le montant, l'heure et l'appareil, avec « Si ce n'est pas vous, annulez-le. ». À la fin, « Demande de retrait annulée. L'argent reste dans le coffre. » et le coffre redevient « Verrouillé ».
- **L'attente.** Aucune si on annule tout de suite. Sans annulation, le coffre s'ouvre après 3 minutes.
- **La protection.** Un pirate qui prend le compte ne peut pas vider l'épargne avant que le client soit prévenu. Voir [Coffre à retardement](Coffre-à-retardement).

### 8. Le code de détresse et le faux compte

- **Le geste.** Sur l'ordinateur, dans « Sécurité », on choisit un code habituel et un code de détresse de 6 chiffres, puis on appuie sur « Activer le code de détresse ». On recharge la page et on tape le code de détresse. On tente un virement de 20,00 $ à Marc. On recharge encore, on tape le code habituel et on ouvre l'accueil. Pour finir, on retourne dans « Sécurité » et on appuie sur « Désactiver le code de détresse ».
- **À l'écran.** « Votre code Noclone » à chaque rechargement. Avec le code de détresse, l'accueil montre un Compte chèques à 37,12 $ et un Compte épargne à 15,03 $, sans le coffre, et le virement échoue avec « Service indisponible. Réessayez dans un instant. ». Avec le code habituel, le vrai compte revient, et l'accueil montre l'alerte « Ouverture avec le code de détresse ».
- **L'attente.** Aucune.
- **La protection.** Sous la menace, on obéit sans rien perdre, et rien à l'écran ne trahit la différence. Voir [Code de détresse](Code-de-détresse).

### 9. Quittes

- **Le geste.** Sur l'ordinateur, on clique sur « Partager une dépense » dans l'accueil, on choisit Marc, 12,50 $ et le motif « Taxi », puis « Envoyer pour validation ». Sur le téléphone, Marc ouvre « Amis », puis « Partager une dépense avec Quittes », et appuie sur « Valider avec ma passkey », puis sur « Payer maintenant ».
- **À l'écran.** « Dépense envoyée à Marc pour validation. » chez Julie. Chez Marc, « À valider », puis « Vous devez 12,50 $ à Julie » et « Un règlement est en cours. ». Une fois le virement parti, « Vous êtes quittes » et la dépense passe à « Réglée ».
- **L'attente.** Une minute pour le règlement. La page de Marc se met à jour seule, et on passe à l'étape 10 en attendant.
- **La protection.** Une dette inventée par un faux ami ne compte jamais sans la passkey de celui qui doit. Voir [Quittes](Quittes).

### 10. Le billet quantique

- **Le geste.** Sur l'ordinateur, on ouvre [la page du billet](https://noclone-fawn.vercel.app/billet-quantique) et on descend jusqu'à « À vous de jouer ». On appuie sur « Émettre un billet », puis sur « Deviner au hasard » et « Copier le billet », et enfin sur « Faire vérifier ».
- **À l'écran.** Après l'émission, « Hasard quantique de l'ANU », ou « Générateur de secours » si l'API ne répond pas. À la fin, presque toujours « Faux démasqué. » avec le nombre de photons qui ont trahi la copie.
- **L'attente.** Aucune. Chaque étape glisse seule vers la suivante en un peu plus d'une seconde.
- **La protection.** On ne peut pas lire un photon sans risquer de le changer, donc la copie se trahit. Un faux passe environ une fois sur cent, avec « Le faux est passé. ». Voir [Billet quantique](Billet-quantique).

### 11. « Un appel ? »

- **Le geste.** On revient dans [l'espace client](https://noclone-fawn.vercel.app/accueil) et on ouvre « Un appel ? » dans le menu. On clique sur « Vérifier l'appel en cours ». On clique ensuite sur « Simuler un appel de Noclone », puis de nouveau sur « Vérifier l'appel en cours ». On finit avec « J'ai raccroché ».
- **À l'écran.** D'abord « Non, personne chez Noclone ne vous appelle » et « Raccrochez. ». Après la simulation, « Oui, c'est bien Noclone », avec le prénom du conseiller et le code à 4 chiffres qu'il doit donner.
- **L'attente.** Aucune. L'appel simulé dure 5 minutes, en temps réel.
- **La protection.** Le numéro affiché par un téléphone peut être falsifié, pas cette page. Voir [le faux conseiller](Arnaques-et-parcours-de-protection#le-faux-conseiller).

## Si une étape bloque

- **La passkey est refusée.** Le message « Opération annulée. Réessayez. » apparaît quand on ferme la fenêtre ou qu'on attend trop. On appuie de nouveau sur le bouton.
- **Le téléphone demande de se connecter pendant le Check.** Le code s'est ouvert dans un autre navigateur que celui du compte de Marc. On s'y connecte, puis on scanne de nouveau.
- **Le code QR a expiré.** On appuie de nouveau sur « Afficher mon code ».
- **On n'a pas de téléphone.** Le lien affiché sous le code QR s'ouvre dans un autre navigateur du même ordinateur, avec le second compte.
- **Une demande ou une dépense n'apparaît pas chez l'autre.** On recharge sa page.
- **Le code Noclone est refusé.** Après 5 codes faux, l'ouverture est bloquée 15 minutes, même pour le bon code. On continue avec l'autre appareil.
- **Toutes les opérations répondent « Service indisponible. Réessayez dans un instant. ».** On est encore en détresse. On recharge la page et on tape le code habituel.
- **On ne peut plus ajouter de passkey.** C'est voulu pendant 24 heures après une ouverture en détresse. Pour recommencer, on ouvre un nouveau compte avec un autre courriel.
