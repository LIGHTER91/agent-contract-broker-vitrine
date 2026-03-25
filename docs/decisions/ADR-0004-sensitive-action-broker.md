# ADR-0004 - Positionner le systeme comme broker d'execution pour actions sensibles

## Statut

Accepte

## Contexte

Le projet a commence comme un broker d'agents IA oriente contrats d'operation et provenance.

Cette base reste utile, mais elle ne suffit pas a definir une identite produit forte.
Le marche des orchestrateurs et frameworks d'agents est deja charge.
Un simple broker generique risque donc :

- de rester trop horizontal ;
- de concurrencer frontalement des orchestrateurs etablis ;
- de diluer la valeur du projet ;
- de ne pas resoudre clairement le probleme de responsabilite.

En parallele, les exigences ciblees par le projet se sont precisees :

- fail-closed ;
- attribution forte ;
- references immuables pour ce qui engage ;
- idempotence des effets externes ;
- possibilite de bloquer une action ;
- auditabilite defendable apres incident.

Ces exigences ne decrivent pas seulement un routeur d'agents.
Elles decrivent un systeme qui doit statuer sur une action sensible.

---

## Decision

Le projet est positionne comme un **broker d'execution IA pour actions sensibles**.

Cela signifie :

- le systeme reste un broker d'IA ;
- il ne cherche pas a remplacer un orchestrateur complet ;
- il se place au point critique ou une action a impact peut etre autorisee, bloquee ou escaladee ;
- il possede la `ActionDecision` ;
- il ne possede pas necessairement tout l'authZ global du systeme.

Le premier cas canonique retenu est :

- `send_external_email`

Le modele metier cible doit donc inclure explicitement :

- `ActionRequest`
- `ActionDecision`
- `ApprovalRecord`
- `ActionExecution`
- `ExternalEffectRecord`

`ActionRequest` est traitee comme un objet **immuable**.

L'enforcement vise est **partiel mais reel** :

- le projet n'a pas besoin de posseder tout le workflow ;
- il doit en revanche posseder au moins un point d'action sensible ou il peut effectivement decider et agir.

---

## Consequences positives

- identite produit plus nette ;
- meilleure coherence avec les invariants d'audit ;
- differenciation plus forte qu'un broker generique ;
- meilleur alignement entre modele, promesse et enforcement ;
- wedge MVP plus concret.

---

## Consequences negatives

- perimetre plus etroit au debut ;
- besoin de modeliser des objets de decision et d'effet externe ;
- necessite d'assumer un premier cas canonique et de ne pas vouloir tout couvrir trop tot ;
- tension plus forte avec les outils d'orchestration existants aux points d'integration.

---

## Alternatives considerees

### 1. Rester un broker d'operations IA generique

Non retenu.

Raisons :

- marche plus encombre ;
- valeur trop diffuse ;
- risque de retomber dans un orchestrateur vague.

### 2. Construire une plateforme generale d'autorisation type authZ-as-a-service

Non retenu comme coeur produit.

Raisons :

- l'autorisation d'acces seule n'epuise pas le probleme ;
- le projet doit posseder la decision d'action, pas seulement la decision d'acces.

### 3. Rester une couche d'observabilite et d'audit sans pouvoir d'arret

Rejete.

Raisons :

- sans enforcement reel, le projet devient descriptif ;
- cela contredit l'exigence fail-closed.

### 4. Remplacer l'orchestrateur complet

Rejete pour le MVP.

Raisons :

- perimetre trop large ;
- faible leverage initial ;
- cout de remplacement trop eleve pour l'adoption.

---

## Consequence pratique immediate

Le domaine et l'architecture doivent evoluer pour faire apparaitre clairement :

- la difference entre `TaskRequest` et `ActionRequest` ;
- la propriete du broker sur `ActionDecision` ;
- la distinction entre decision, execution et effet externe ;
- l'importance de l'idempotence ;
- le role central des snapshots immuables de contenu.

Le premier scenario demonstrable doit montrer :

- une demande `send_external_email` ;
- une decision explicite du broker ;
- un envoi autorise ou bloque ;
- une preuve reconstituable.

---

## Revision future possible

Cette decision pourra evoluer vers :

- d'autres actions sensibles ;
- des policies plus riches ;
- des approbations plus fines ;
- une integration plus forte avec plusieurs orchestrateurs ;
- une articulation plus riche avec des systemes d'authZ externes.

Mais le principe de base restera :

> le projet ne vaut que s'il peut statuer proprement sur une action sensible et en produire une preuve defendable
