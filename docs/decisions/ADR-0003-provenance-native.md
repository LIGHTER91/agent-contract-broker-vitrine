# ADR-0003 — Faire de la provenance une capacité native du système

## Statut

Accepté

## Contexte

Le projet ne vise pas seulement à exécuter des agents, mais à conserver une trace exploitable de :

- ce qui a été exécuté,
- avec quelles données,
- avec quel modèle,
- via quel agent,
- pour produire quels artifacts,
- jusqu’à quelle décision.

Dans de nombreux systèmes, la traçabilité est réduite à :

- des logs techniques,
- des traces ad hoc,
- des métadonnées incomplètes.

Cela rend difficile :

- l’audit d’une décision,
- la comparaison entre runs,
- l’explication d’un résultat,
- la compréhension des dépendances entre composants.

Or la provenance constitue un élément différenciant majeur du projet.

---

## Décision

La provenance est intégrée comme capacité native du système dès le MVP.

Chaque run doit pouvoir référencer de manière structurée :

- les entrées utilisées,
- l’agent exécuté,
- le modèle ou les ressources importantes associées,
- les outputs produits,
- les liens avec d’éventuels runs parents,
- les décisions éventuellement dérivées.

Le système doit permettre de reconstruire une chaîne de type :

`dataset → model → agent → run → artifact → decision`

---

## Conséquences positives

- auditabilité accrue ;
- meilleure explicabilité ;
- forte différenciation du projet ;
- base solide pour la visualisation future ;
- préparation naturelle aux workflows multi-agents ;
- meilleure compréhension des dépendances.

---

## Conséquences négatives

- coût de modélisation plus élevé ;
- overhead de stockage supplémentaire ;
- nécessité de définir des relations minimales cohérentes dès le début.

---

## Alternatives considérées

### 1. Ajouter la provenance plus tard

Rejeté.

Raisons :

- risque de conception bancale,
- instrumentation tardive coûteuse,
- perte d’information sur les premières exécutions.

### 2. Ne conserver que des logs texte

Rejeté.

Raisons :

- insuffisant pour l’audit structuré,
- difficilement exploitable,
- peu adapté à des graphes de dépendance.

### 3. Utiliser immédiatement une graph database spécialisée

Rejeté pour le MVP.

Raisons :

- surcharge technique trop précoce,
- pas nécessaire pour démontrer la valeur initiale,
- possibilité de commencer avec une modélisation relationnelle simple.

---

## Conséquence pratique immédiate

Le modèle métier inclura explicitement :

- `ArtifactRecord`
- `DecisionRecord`
- `ProvenanceNode`
- `ProvenanceEdge`

Même si la première implémentation reste simple, les relations structurées doivent être présentes dès le départ.

Le broker devra produire plus qu’un simple résultat : il devra produire un résultat **traçable**.

---

## Révision future possible

Cette décision pourra évoluer vers :

- une représentation en graphe plus riche,
- une visualisation interactive,
- des requêtes de lineage plus avancées,
- l’intégration de standards de provenance.

Mais le principe reste inchangé :

> aucune exécution importante ne doit être opaque