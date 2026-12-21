# Journal IA

Règle d'or : je dois pouvoir expliquer chaque ligne que je commite.
Une entrée par usage en zone orange (et par usage notable en zone verte).

| Date | TP | Outil | Prompt (résumé) | Gardé | Modifié ou rejeté, et pourquoi | Vérifié par |
|---|---|---|---|---|---|---|
| 2026-09-15 | TP1 | Assistant de l'établissement | « Explique la différence entre git add et git commit » | L'explication des zones | Rien : confirmée par le chapitre 2 de Pro Git | Lecture de la doc |
| 2026-12-21 | Modélisation OOP | Assistant autorisé | « Modélise les produits et les paiements de SoukConnect en Python orienté objet. » | Garder `Produit` simple (SKU, nom, prix en `Decimal`, stock) et distinguer le paiement de la commande | Aucun objet `Paiement` séparé : `Commande.payer()` passe seulement la commande à PAYEE, sans tenter ni enregistrer un paiement. Les `isinstance` repérés servent à valider des types ou l'égalité, pas à remplacer le polymorphisme. Je n'ai pas trouvé d'héritage sur quatre niveaux, de classe fourre-tout, de noms vagues ou de prix en `float`. J'aurais ajouté un objet `Paiement` et un moyen de paiement interchangeable, puis marqué la commande payée seulement après confirmation du paiement. | Lecture de `produit.py`, `commande.py` et `demo.py` |