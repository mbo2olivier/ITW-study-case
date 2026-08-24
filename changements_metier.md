# Changements métier cachés pour la soutenance

Ce document est réservé à l’évaluateur. La variante ne doit pas être communiquée pendant le travail autonome. En choisir une par candidat et la révéler pendant la soutenance. Accorder 10 à 15 minutes pour poser des questions, analyser l’impact, modifier le code et exécuter au moins un test. L’objectif est d’observer le raisonnement et la maîtrise du code, pas de provoquer une refonte.

## Variante A — Commentaire obligatoire au-dessus d’un seuil

**Annonce au candidat**

> Pour tout ordre strictement supérieur à `10000.00 USD`, l’approbateur doit fournir un commentaire de décision de 10 à 280 caractères. À `10000.00 USD` ou moins, le commentaire reste facultatif.

### Comportement attendu

- La règle s’applique à l’approbation, sans modifier le parcours de rejet ou d’annulation.
- L’absence ou la longueur invalide du commentaire renvoie HTTP `422` avec le code `APPROVAL_COMMENT_REQUIRED` ou un code équivalent clairement documenté.
- Une validation en échec ne modifie ni le solde ni l’état de l’ordre.
- Le commentaire accepté est persisté et exposé dans la réponse de l’ordre; le candidat adapte le contrat OpenAPI ou fournit un diff.

### Tests rapides

1. `10000.00 USD` sans commentaire : accepté.
2. `10000.01 USD` sans commentaire : refusé sans effet de bord.
3. `10000.01 USD` avec un commentaire valide : approuvé et commentaire restitué.

**Difficulté indicative : faible à moyenne.** Révèle la capacité à localiser une règle, préserver l’atomicité et faire évoluer un DTO.

## Variante B — Référence bénéficiaire obligatoire

**Annonce au candidat**

> La création d’un ordre exige désormais une référence bénéficiaire composée de 3 à 20 caractères parmi les lettres majuscules, les chiffres et le tiret. Elle doit être conservée et renvoyée lors de la consultation.

### Comportement attendu

- Ajouter `beneficiaryReference` au DTO de création et au DTO de sortie.
- Appliquer le motif `^[A-Z0-9-]{3,20}$`; une valeur absente ou invalide renvoie HTTP `400` avec une erreur conforme au contrat.
- Persister la valeur et l’inclure dans la représentation de l’ordre.
- Mettre à jour le contrat OpenAPI ou fournir un diff lisible.

### Tests rapides

1. `FACT-2026-08` : accepté et restitué.
2. Valeur absente : refusée.
3. `réf client` ou une chaîne de 21 caractères : refusée.

**Difficulté indicative : faible à moyenne.** Révèle la cohérence entre contrat, validation, persistance et tests.

## Variante C — Fenêtre d’annulation de quinze minutes

**Annonce au candidat**

> Le créateur ne peut annuler son ordre que pendant les quinze minutes qui suivent sa création. Au-delà, l’ordre doit suivre le processus d’approbation ou de rejet.

### Comportement attendu

- Calculer la limite en UTC à partir de `createdAt`.
- Autoriser l’annulation lorsque le temps écoulé est inférieur ou égal à quinze minutes.
- Après la fenêtre, renvoyer HTTP `409` avec le code `CANCELLATION_WINDOW_EXPIRED`, sans changer l’ordre.
- Rendre la logique testable avec une horloge injectée ou une abstraction équivalente, sans attente réelle.

### Tests rapides

1. Annulation à 14 min 59 s : acceptée.
2. Annulation à exactement 15 min : acceptée.
3. Annulation à 15 min 01 s : refusée.

**Difficulté indicative : moyenne.** Révèle le traitement des frontières temporelles et la testabilité.

## Conseils d’utilisation

- Donner la variante oralement puis remettre son texte au candidat au même moment.
- Demander d’abord un bref plan d’impact avant toute modification du code.
- Observer les fichiers identifiés, le test choisi et la capacité à préserver les invariants existants.
- Une implémentation partielle mais correctement expliquée peut obtenir des points; une modification opaque qui « semble marcher » ne suffit pas.
- Utiliser la même variante pour les candidats que vous souhaitez comparer directement.
