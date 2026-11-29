# Spécifications produit

Une spécification décrit une fonctionnalité ou une livraison bornée. Elle ne remplace pas
la vérité durable de `PRODUCT.md`.

Créer `docs/specs/<sujet>.md` seulement lorsqu'un travail a besoin d'un périmètre et de
critères propres. Une spec contient au minimum :

1. problème et preuve ;
2. résultat attendu ;
3. périmètre inclus et hors périmètre ;
4. parcours ou cas d'usage ;
5. critères d'acceptation observables ;
6. mesure de succès et source ;
7. dépendances, risques et plan de livraison ;
8. questions ouvertes et décisions requises.

État recommandé : `brouillon`, `validée`, `livrée`, `abandonnée` ou `remplacée`.
Une spec livrée reste consultable, mais `docs/STATE.md` ne doit pas devenir son archive.
