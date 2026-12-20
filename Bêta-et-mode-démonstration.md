# Bêta et mode démonstration

Pourquoi le site compte une minute pour un jour, et ce que contient la bêta (T19).

## Pourquoi un mode démonstration ?

Chez Noclone, un virement part après un délai de 1 à 30 jours, et le coffre ne s'ouvre qu'après plusieurs jours. Avec ces vrais délais, on ne pourrait rien montrer pendant une démonstration de quelques minutes. Comme prévu dans le plan de travail, on compte donc une minute pour un jour.

## Comment ça marche ?

La règle est appliquée côté serveur, dans les fonctions SQL. La première est `creer_virement`, écrite par Adam (T14). La date d'exécution vaut `now() + delai_jours * interval '1 minute'`, donc un virement envoyé dans 3 jours part 3 minutes plus tard. Le minimum de 1 jour reste imposé par le SQL, et même en démonstration personne ne peut envoyer un virement tout de suite. La fonction a été redéfinie le 19 décembre avec la confirmation par passkey, en gardant la même règle.

Comme la règle était déjà en place, on n'a pas touché au SQL la veille de la démonstration, pour ne prendre aucun risque sur les virements. On a ajouté un bandeau, `components/demo/BandeauDemo.tsx`, placé sous le menu de l'espace client. Il rappelle la bêta et le mode démonstration sur chaque page. Il dit qu'une minute vaut un jour, avec l'exemple d'un virement envoyé dans 3 jours qui part 3 minutes plus tard.

Depuis, d'autres délais suivent la même échelle. Voici la liste exacte des délais de démonstration dans `main`.

| Délai | Vraie durée | En démonstration | Fonction | Dernière migration |
| --- | --- | --- | --- | --- |
| Virement | De 1 à 30 jours | De 1 à 30 minutes, `delai_jours * interval '1 minute'` | `creer_virement` | `20261219000000_confirmation_virements.sql` |
| Paiement d'une demande | 6 heures | 15 secondes, `interval '15 seconds'` | `payer_demande` | `20261219000000_confirmation_virements.sql` |
| Fin de la protection d'un ange gardien | 3 jours | 3 minutes, `interval '3 minutes'` | `retirer_ange_gardien` | `20261211000000_ange_gardien.sql` |
| Virement annulé sans réponse de l'ange gardien | 7 jours | 7 minutes, `interval '7 minutes'` | `executer_virements_echus` | `20261219010000_coffre.sql` |
| Retrait d'un coffre | 3 jours | 3 minutes, `3 * interval '1 minute'` | `demander_retrait_coffre` | `20261219010000_coffre.sql` |

## Ce qui reste en temps réel

Certaines durées ne suivent pas la règle. Ce sont des fenêtres de sécurité, qui doivent rester courtes ou longues comme dans la vraie vie, même en démonstration.

| Durée | Valeur | Où | Pourquoi |
| --- | --- | --- | --- |
| Défi WebAuthn | 180 secondes, usage unique | Fonction Edge `passkeys`, constante `DUREE_DEFI` | Un défi intercepté ne doit pas resservir plus tard |
| Confirmation par passkey | 2 minutes, usage unique | Fonction Edge `passkeys`, constante `DUREE_CONFIRMATION` | Une signature ne vaut que pour l'opération qui la suit tout de suite |
| Code Check | 2 minutes, usage unique | `creer_code_check` | Le code se montre en personne et ne doit pas pouvoir être partagé à distance |
| Appel de la banque | 5 minutes | `simuler_appel_banque` | C'est la durée d'un vrai appel, que le client vérifie pendant qu'il parle au conseiller |
| Blocage après 5 codes faux | 15 minutes | `ouvrir_avec_code` | Une attente réelle freine celui qui essaie de deviner le code |
| Aucune nouvelle passkey après une ouverture en détresse | 24 heures | Déclencheur `passkey_apres_detresse` | La protection doit durer au-delà de la menace |
| Alerte d'ouverture en détresse | 7 jours | Page d'accueil | Le client doit la voir à son retour, même plusieurs jours après |
| Expiration d'une carte | 4 ans | Valeur par défaut de `cartes.date_expiration` | Une carte fictive expire comme une vraie |

## Comment revenir aux vrais délais ?

Il suffirait d'une nouvelle migration qui redéfinit chaque fonction avec son vrai délai.

- Dans `creer_virement`, `delai_jours * interval '1 minute'` devient `delai_jours * interval '1 day'`.
- Dans `payer_demande`, `interval '15 seconds'` devient `interval '6 hours'`.
- Dans `retirer_ange_gardien`, `interval '3 minutes'` devient `interval '3 days'`.
- Dans `executer_virements_echus`, `interval '7 minutes'` devient `interval '7 days'`.
- Dans `demander_retrait_coffre`, `3 * interval '1 minute'` devient `interval '3 days'`.

Il faudrait ensuite retirer le bandeau `BandeauDemo`, placé dans `app/(banque)/layout.tsx` et sur l'écran du code, `components/securite/CodeRequis.tsx`. Les durées en temps réel ne changent pas.

## La bêta

La version [v1.0.0-beta](https://github.com/Cravilly-Olwen/noclone/releases/tag/v1.0.0-beta), publiée le 9 décembre 2026, est la première version publique. Ses notes listent ce qu'elle contient. Le site en ligne suit ensuite chaque fusion dans `main`.
