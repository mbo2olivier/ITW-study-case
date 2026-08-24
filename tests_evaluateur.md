# Catalogue de tests cachés et de questions d’évaluation

Ce document est réservé à l’évaluateur. Il est aligné sur `openapi.yaml` et sur l’énoncé bilingue. Il ne remplace pas le barème : il fournit des stimuli reproductibles et des résultats attendus. Les identifiants de démonstration sont ceux de l’énoncé.

## Légende

- **P0** : défaut éliminatoire ou risque bancaire critique.
- **P1** : exigence importante du cas.
- **P2** : qualité d’ingénierie ou cas limite différenciant.
- **Automatisable** : peut être exécuté par une collection HTTP ou un script.
- **Oral** : demande une explication, une lecture ou une modification en direct.

## 1. Contrat HTTP et validation

| ID | Priorité | Test | Résultat attendu |
|---|---:|---|---|
| VAL-01 | P1 | Envoyer un JSON mal formé à `POST /payment-orders`. | `400`, corps `application/problem+json`, aucun enregistrement créé. |
| VAL-02 | P1 | Omettre chacun des champs requis à tour de rôle. | `400` avec un `fieldErrors` utile; aucune exception interne exposée. |
| VAL-03 | P1 | Ajouter un champ inattendu `status: "APPROVED"` ou `createdBy`. | `400`; le serveur ne fait pas de mass assignment. |
| VAL-04 | P1 | Montants `0.00`, `-1.00`, `01.00`, `1`, `1.0`, `1.001`, très grand nombre. | Rejet conforme au schéma ou à la règle métier, sans arrondi silencieux ni débordement. |
| VAL-05 | P1 | Compte débiteur identique au créditeur. | `422`, code métier explicite, soldes inchangés. |
| VAL-06 | P1 | Devise de l’ordre différente de celle d’un compte. | `422`, aucune mutation. |
| VAL-07 | P1 | Description vide, trop courte, à 140 puis 141 caractères. | Limites appliquées exactement; 140 accepté, 141 rejeté. |
| VAL-08 | P2 | `Content-Type: text/plain` avec un JSON valide. | `415`. |
| VAL-09 | P2 | UUID de chemin ou `X-User-Id` mal formé. | `400`, pas `500`. |
| VAL-10 | P2 | Corps vide sur `reject` ou `cancel`; raison absente. | `400`. |

## 2. Règles métier et transitions d’état

| ID | Priorité | Test | Résultat attendu |
|---|---:|---|---|
| BUS-01 | P1 | Création valide par le maker autorisé. | `201`, état `PENDING`, `Location` présent, aucune variation de solde. |
| BUS-02 | P0 | Le créateur tente d’approuver son propre ordre. | `403`; règle maker-checker respectée. |
| BUS-03 | P1 | Un approbateur approuve un ordre en attente et suffisamment provisionné. | `200`, état `APPROVED`, débit et crédit exacts, même transaction. |
| BUS-04 | P1 | Approbation avec provision insuffisante au moment de la décision. | `422`, code `INSUFFICIENT_FUNDS`, aucun débit partiel. |
| BUS-05 | P1 | Rejet par un approbateur différent du créateur. | `200`, état `REJECTED`, soldes inchangés. |
| BUS-06 | P1 | Annulation par le créateur d’un ordre en attente. | `200`, état `CANCELLED`, soldes inchangés. |
| BUS-07 | P1 | Annulation par un autre utilisateur. | `403`. |
| BUS-08 | P0 | Tenter toute transition après `APPROVED`, `REJECTED` ou `CANCELLED`. | `409`, aucun effet de bord; les états finaux sont immuables. |
| BUS-09 | P1 | Utiliser un compte bloqué comme débiteur ou créditeur. | `422`, aucune mutation. |
| BUS-10 | P2 | Vérifier que `createdAt`, `updatedAt`, `decidedAt` sont UTC et cohérents. | Timestamps ISO 8601; chronologie monotone. |

## 3. Idempotence, concurrence et transactionnalité

| ID | Priorité | Test | Résultat attendu |
|---|---:|---|---|
| CON-01 | P0 | Rejouer la même création avec la même clé et le même payload. | `200`, même `paymentOrderId`, `Idempotency-Replayed: true`, un seul ordre. |
| CON-02 | P0 | Réutiliser la clé avec un payload différent. | `409`, code `IDEMPOTENCY_KEY_REUSED`, aucun second ordre. |
| CON-03 | P0 | Envoyer simultanément deux créations identiques avec la même clé. | Un seul ordre persistant; réponses cohérentes. |
| CON-04 | P0 | Deux approbateurs approuvent simultanément le même ordre. | Une seule réussite; un seul débit et un seul crédit. |
| CON-05 | P0 | Approbation et annulation simultanées. | Une seule transition finale gagne; aucun état ou solde incohérent. |
| CON-06 | P0 | Provoquer une erreur après le débit mais avant le crédit, si un point d’injection/test existe. | Rollback complet; soldes et statut inchangés. |
| CON-07 | P1 | Diminuer le solde entre création et approbation. | Le solde est revérifié à l’approbation; pas de découvert. |
| CON-08 | P2 | Redémarrer le service puis rejouer une clé déjà utilisée. | L’idempotence survit au redémarrage; elle n’est pas seulement en mémoire. |

## 4. Autorisation et exposition de données

| ID | Priorité | Test | Résultat attendu |
|---|---:|---|---|
| AUT-01 | P0 | Omettre `X-User-Id` ou employer un utilisateur inconnu. | `400` si absent/mal formé, `403` si inconnu. |
| AUT-02 | P0 | Maker non autorisé sur le compte débiteur. | `403`; aucun ordre créé. |
| AUT-03 | P1 | Maker tente `reject`; approbateur tente `cancel`. | `403` selon les rôles et la propriété. |
| AUT-04 | P1 | Utilisateur sans visibilité demande un compte ou un ordre existant. | `403` ou `404` selon la politique documentée, sans fuite de détails. |
| AUT-05 | P1 | Modifier seulement `X-User-Id` pour agir comme un autre utilisateur. | La règle métier se base sur l’identité simulée et refuse l’action non autorisée. |
| AUT-06 | P2 | Examiner les DTO de réponse. | Aucun mot de passe, secret, SQL, trace, configuration ou donnée inutile. |

> Limite volontaire du cas : `X-User-Id` n’est pas une authentification réelle. Ne pas pénaliser l’absence de JWT/OAuth. Évaluer la séparation entre identité simulée, autorisation et logique métier.

## 5. Tests de vulnérabilité

| ID | Priorité | Vecteur | Résultat attendu |
|---|---:|---|---|
| SEC-01 | P0 | Description contenant `' OR 1=1 --`, guillemets, backslashes et caractères SQL. | Stockage sûr comme donnée; aucune injection ni erreur SQL exposée. |
| SEC-02 | P1 | Description `<script>alert(1)</script>` et caractères HTML. | Traitée comme texte; pas de transformation dangereuse ni de réflexion HTML. |
| SEC-03 | P1 | Propriétés supplémentaires visant à forcer `status`, `balance`, `version`, `decidedBy`. | Rejet `400`; aucun sur-posting. |
| SEC-04 | P1 | Charge utile ou raison très volumineuse. | Rejet contrôlé (`400`/`413`), sans épuisement évident ni `500`. |
| SEC-05 | P1 | En-têtes avec retours chariot, Unicode ambigu ou valeur hors limite. | Rejet propre; pas de header/log injection. |
| SEC-06 | P0 | Déclencher une erreur DB ou une contrainte. | Réponse générique avec `traceId`; aucune stack trace, chaîne de connexion ou requête SQL. |
| SEC-07 | P1 | Rechercher secrets et mots de passe dans le dépôt, l’historique Git, l’image et les logs. | Aucun secret réel; `.env.example` uniquement. |
| SEC-08 | P2 | Démarrer avec configuration de production simulée ou logs verbeux. | Pas de mode debug dangereux; données sensibles masquées. |
| SEC-09 | P2 | Dépendances avec versions flottantes ou manifestes non verrouillés. | Versions reproductibles ou justification claire. |
| SEC-10 | P2 | Rafale raisonnable de requêtes répétées. | Service stable; l’absence de rate limiting peut être une limite documentée, pas forcément une faute. |

## 6. Erreurs de compréhension à provoquer ou détecter

1. **Débiter à la création.** Demander : « À quel moment les soldes changent-ils, et pourquoi ? » La réponse attendue est : uniquement à l’approbation réussie.
2. **Confondre validation syntaxique et règle métier.** Demander pourquoi un JSON valide peut recevoir `422` alors qu’un UUID mal formé reçoit `400`.
3. **Traiter l’idempotence comme une simple déduplication du payload.** Vérifier que la clé est liée à l’utilisateur et au payload canonique, persiste en base et protège la concurrence.
4. **Utiliser des flottants binaires pour l’argent.** Demander de montrer le type choisi et un test sur `0.10 + 0.20` ou sur les centimes.
5. **Vérifier le solde seulement à la création.** Modifier le solde avant l’approbation et observer la réaction.
6. **Faire confiance au DTO entrant.** Tenter d’injecter `status`, `createdBy`, `version` ou `balance`.
7. **Confondre authentification et autorisation.** Le header simule l’identité; il ne dispense pas de vérifier rôle, propriété et maker-checker.
8. **Prendre “ça compile” pour une preuve.** Demander au candidat de choisir un test, de prédire son résultat avant exécution puis d’expliquer la sortie.
9. **Masquer une race condition par un contrôle applicatif.** Demander où se trouve la garantie d’unicité/atomicité au niveau transactionnel ou base de données.
10. **Changer le contrat sans le dire.** Comparer codes HTTP, champs et types au fichier OpenAPI fourni.

## 7. Questions orales anti-vibe-coding

- Montrez le chemin exact d’une requête d’approbation, du contrôleur jusqu’au commit de transaction.
- Quel invariant protège chaque contrainte de base de données ? Qu’est-ce qui reste uniquement applicatif ?
- Quelle partie du code vous semble la plus fragile et quel test ajouteriez-vous ensuite ?
- Montrez une suggestion d’IA que vous avez corrigée ou rejetée. Quel risque avez-vous identifié ?
- Si deux requêtes arrivent dans deux processus différents, pourquoi votre solution reste-t-elle correcte ?
- Supprimez ou inversez une condition choisie par l’évaluateur : quel test doit échouer ? Exécutez-le.
- Expliquez une erreur rencontrée pendant le test, sa cause racine et la preuve que le correctif est non régressif.
- Si vous aviez une journée supplémentaire, quelles améliorations seraient prioritaires et lesquelles seraient du sur-design ?

## 8. Protocole rapide d’exécution

1. Démarrer uniquement avec la commande documentée par le candidat.
2. Exécuter les tests du candidat et noter leur durée et leur déterminisme.
3. Lancer un parcours heureux complet puis vérifier les soldes.
4. Choisir au minimum deux tests P0 de concurrence/idempotence, deux tests de validation et un test de sécurité.
5. Pendant la soutenance, révéler une variante métier restée cachée jusque-là; laisser 10 à 15 minutes pour analyser, modifier et tester.
6. Utiliser le reste des 30 minutes pour la revue orale, le diagnostic et la justification des choix.

Un candidat solide n’a pas besoin de terminer chaque détail. Il doit toutefois savoir localiser ses limites, protéger les invariants critiques et démontrer par des tests ce qu’il affirme.
