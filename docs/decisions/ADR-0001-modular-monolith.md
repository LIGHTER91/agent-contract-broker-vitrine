# ADR-0001 — Démarrer avec un modular monolith

## Statut

Accepté

## Contexte

Le projet vise à construire un broker d’agents IA orienté contrats et provenance.

À ce stade, le principal défi est de :

- clarifier le domaine,
- stabiliser les concepts métier,
- construire un noyau de routage et de traçabilité,
- itérer rapidement.

Une architecture microservices pourrait sembler séduisante car le projet évoque des agents, des plugins, de l’orchestration et des composants potentiellement hétérogènes.  
Cependant, introduire des services séparés trop tôt augmenterait fortement la complexité :

- orchestration réseau,
- déploiement,
- observabilité,
- gestion des contrats inter-services,
- tests d’intégration plus lourds,
- coût cognitif supérieur.

Le besoin principal du MVP n’est pas la distribution, mais la qualité du modèle métier.

---

## Décision

Le projet démarre sous la forme d’un **modular monolith**.

Cela signifie :

- une seule base de code exécutable,
- une séparation stricte des modules logiques,
- un domaine central indépendant de l’infrastructure,
- la possibilité d’extraire certains composants plus tard si nécessaire.

L’architecture suivra une logique proche de l’architecture hexagonale :

- domaine,
- application,
- infrastructure,
- interfaces.

---

## Conséquences positives

- développement plus rapide ;
- plus grande facilité de refactorisation ;
- meilleure cohérence du domaine ;
- coûts de déploiement réduits ;
- tests simplifiés ;
- possibilité de prototyper les règles métier avant d’introduire une complexité distribuée.

---

## Conséquences négatives

- moins réaliste pour une distribution immédiate à grande échelle ;
- certaines frontières techniques restent logiques plutôt que physiques ;
- une future extraction en services séparés demandera de la discipline.

---

## Alternatives considérées

### 1. Microservices dès le départ

Rejeté pour le MVP.

Raisons :

- complexité trop élevée,
- ralentit l’exploration du domaine,
- surcharge technique inutile au début.

### 2. Prototype monolithique non structuré

Rejeté.

Raisons :

- rapide au tout début mais difficile à faire évoluer,
- forte dette technique,
- frontières métier floues.

---

## Conséquence pratique immédiate

Le code sera organisé autour de modules explicites :

- `domain`
- `application`
- `infrastructure`
- `interfaces`

Le broker, le registry, les repositories et les adaptateurs cohabiteront dans une seule application, mais avec des dépendances contrôlées.

---

## Révision future possible

Cette décision pourra être revue si :

- certains adaptateurs doivent être isolés pour des raisons d’exécution,
- la montée en charge justifie une séparation physique,
- certains sous-domaines deviennent suffisamment stables et autonomes.

Pour le MVP, le modular monolith reste le meilleur compromis.