# Bêta et mode démonstration

Pourquoi le site compte une minute pour un jour, et ce que contient la bêta (T19).

## Pourquoi un mode démonstration ?

Chez Noclone, un virement part après un délai de 1 à 30 jours, et le coffre ne s'ouvre qu'après plusieurs jours. Avec ces vrais délais, on ne pourrait rien montrer pendant une démonstration de quelques minutes. Comme prévu dans le plan de travail, on compte donc une minute pour un jour.

## Comment ça marche ?

La règle est appliquée côté serveur, dans la fonction SQL `creer_virement` écrite par Adam (T14) : la date d'exécution vaut `now() + delai_jours * interval '1 minute'`. Un virement envoyé dans 3 jours part donc 3 minutes plus tard. Le minimum de 1 jour reste imposé par le SQL : même en démonstration, personne ne peut envoyer un virement tout de suite.

Comme la règle était déjà en place, on n'a pas touché au SQL la veille de la démonstration, pour ne prendre aucun risque sur les virements. On a ajouté un bandeau, `components/demo/BandeauDemo.tsx`, placé sous le menu de l'espace client : il rappelle la bêta et le mode démonstration sur chaque page.

## Comment revenir aux vrais délais ?

Il suffirait d'une nouvelle migration qui remplace `interval '1 minute'` par `interval '1 day'`, puis de retirer le bandeau. Le coffre suit la même règle que les virements, dans `demander_retrait_coffre`.

## La bêta

La version [v1.0.0-beta](https://github.com/Cravilly-Olwen/noclone/releases/tag/v1.0.0-beta), publiée le 9 décembre 2026, est la première version publique. Ses notes listent ce qu'elle contient. Le site en ligne suit ensuite chaque fusion dans `main`.
