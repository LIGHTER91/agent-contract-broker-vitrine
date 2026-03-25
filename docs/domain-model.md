# Domain Model - Broker d'execution IA pour actions sensibles

## 1. But du document

Ce document definit le modele metier cible du broker :

- vocabulaire metier ;
- entites principales ;
- relations entre objets ;
- chaine de preuve et de provenance ;
- invariants non negociables.

L'objectif n'est plus seulement de router des agents.
L'objectif est de statuer proprement sur des **actions sensibles**.

---

## 2. Glossaire metier

### Agent

Composant executable fournissant une ou plusieurs implementations d'operations.

### Operation

Capacite metier adressable par le broker.

Exemples :

- `summarize_text`
- `classify_document`
- `draft_external_email`
- `send_external_email`

### OperationContract

Description formelle d'une operation :

- entrees attendues ;
- sorties promises ;
- schemas ;
- preconditions et postconditions ;
- exigences de qualite et de provenance.

### OperationBinding

Declaration par un agent du fait qu'il supporte une operation donnee dans une version donnee.

### TaskRequest

Demande generique soumise au broker pour obtenir un resultat metier.

`TaskRequest` reste utile pour des operations internes ou non engageantes.

### ActionRequest

Demande immuable portant sur une **action sensible precise**.

Elle ne dit pas seulement "je veux un resultat".
Elle dit "je veux que cette action a impact ait lieu".

### ActionDecision

Decision explicite du broker sur une `ActionRequest`.

### ApprovalRecord

Trace d'une approbation ou d'un refus humain lorsqu'une policy l'exige.

### ActionExecution

Tentative concrete d'execution de l'action apres decision.

### ExternalEffectRecord

Trace de l'effet externe effectivement emis.

### Artifact

Objet manipule, produit ou snapshotte dans le systeme.

### Provenance

Reseau de relations retracant l'origine d'une decision et d'un effet externe.

---

## 3. Vue d'ensemble du domaine

Le domaine repose sur deux axes complementaires :

- un axe **contractuel d'operation** ;
- un axe **decisionnel d'action sensible**.

La logique cible est la suivante :

- une **operation** declare un **contrat canonique** ;
- un **agent** declare qu'il sait executer une ou plusieurs operations ;
- une **task** peut demander une operation generique ;
- une **action request** demande qu'une action sensible precise ait lieu ;
- le broker produit une **action decision** ;
- si l'action est autorisee, une **action execution** est tentee ;
- si le monde change, un **external effect record** est cree ;
- l'ensemble est relie par des relations de **provenance**.

Le premier cas canonique du projet est :

- `send_external_email`

---

## 4. Entites principales

## 4.1 AgentSpec

### Definition

`AgentSpec` represente la description enregistree d'un agent dans le systeme.

### Role

Il decrit :

- l'identite de l'agent ;
- son type ;
- les operations qu'il supporte ;
- son mode d'execution ;
- ses references vers modeles ou ressources associees.

### Attributs conceptuels

- `agent_id`
- `name`
- `version`
- `kind`
- `executor_type`
- `operations`
- `runtime_config`
- `model_refs`
- `status`
- `metadata`

---

## 4.2 OperationContract

### Definition

`OperationContract` formalise les attentes d'entree/sortie et les contraintes generales d'une operation.

### Role

Le contrat sert a :

- valider une demande vis-a-vis d'une operation ;
- fournir une semantique commune a plusieurs agents ;
- documenter l'operation independamment de son implementation ;
- preparer l'auditabilite.

### Attributs conceptuels

- `operation_name`
- `operation_version`
- `version_compatibility_policy`
- `input_ports`
- `input_schema`
- `output_ports`
- `output_schema`
- `context_schema`
- `required_context_keys`
- `preconditions`
- `postconditions`
- `quality_requirements`
- `provenance_requirements`

### Invariant de conception

Un `OperationContract` n'est pas une simple fiche descriptive.
Il doit rester une source de verite exploitable par le broker.

---

## 4.3 OperationBinding

### Definition

`OperationBinding` represente le lien entre un agent et une operation donnee.

### Role

Le binding sert a :

- declarer qu'un agent supporte une operation ;
- indiquer la version supportee ;
- annoncer les types effectivement geres par cet agent ;
- annoncer les types de sortie effectivement produits par cet agent ;
- porter des hints d'execution propres a l'implementation.

### Attributs conceptuels

- `operation_name`
- `operation_version`
- `supported_input_types`
- `supported_output_types`
- `execution_hints`

---

## 4.4 TaskRequest

### Definition

`TaskRequest` represente une demande soumise au broker pour obtenir un resultat.

### Role

Il exprime :

- ce qu'on veut obtenir ;
- a partir de quelles entrees ;
- sous quelles contraintes.

### Attributs conceptuels

- `task_id`
- `goal`
- `requested_operation`
- `requested_operation_version`
- `input_artifacts`
- `constraints`
- `selection_policy`
- `trace_level`
- `context`
- `submitted_at`

### Limite

`TaskRequest` ne suffit pas pour gouverner une action sensible.
Il manque notamment :

- l'attribution forte ;
- l'identite d'envoi ;
- la cle d'idempotence ;
- la reference immuable du contenu engageant ;
- la distinction entre demande et autorisation.

---

## 4.5 ActionRequest

### Definition

`ActionRequest` represente une demande immuable portant sur une action sensible precise.

### Role

Elle sert a :

- fixer l'intention exacte a juger ;
- porter les references necessaires a une decision defendable ;
- separer clairement la demande de la decision et de l'execution.

### Invariant central

Une `ActionRequest` est **immuable** une fois acceptee par le broker.
Si le contenu, les destinataires ou le contexte engageant changent, une nouvelle `ActionRequest` doit etre creee.

### Premier cas canonique

Pour le MVP, la premiere action sensible reelle est :

- `send_external_email`

### Attributs conceptuels minimaux

- `action_request_id`
- `action_type`
- `tenant_id`
- `requested_by`
- `acting_as`
- `recipients`
- `content_snapshot_ref`
- `source_artifact_refs`
- `business_context_ref`
- `idempotency_key`
- `trace_context`
- `requested_at`

### Description des champs

#### `action_request_id`

Identifiant immuable de la demande.

#### `action_type`

Type canonique de l'action.
Au MVP, la valeur principale visee est `send_external_email`.

#### `tenant_id`

Frontiere d'autorite et de segregation.

#### `requested_by`

Reference vers le principal demandeur.

#### `acting_as`

Reference vers l'identite d'envoi au nom de laquelle l'action partirait.

#### `recipients`

Destinataires explicites de l'action.

#### `content_snapshot_ref`

Reference vers un **snapshot fige** du contenu exact soumis a decision.

#### `source_artifact_refs`

References vers les artefacts qui ont servi a produire ou justifier l'action.

#### `business_context_ref`

Reference vers le contexte metier pertinent : ticket, dossier, opportunite, conversation, commande, etc.

#### `idempotency_key`

Cle permettant d'empecher la duplication d'un effet externe.

#### `trace_context`

Contexte technique de correlation : workflow, run amont, agent, etape, correlation id.

#### `requested_at`

Horodatage de la demande.

### Value objects typiques

Sans imposer encore un modele trop lourd, une `ActionRequest` s'appuie en pratique sur quelques references stables :

- `PrincipalRef`
- `SenderRef`
- `RecipientRef`
- `ArtifactSnapshotRef`
- `TraceContext`

---

## 4.6 ActionDecision

### Definition

`ActionDecision` represente la decision explicite du broker sur une `ActionRequest`.

### Role

Elle sert a :

- rendre une decision lisible ;
- expliquer la base de cette decision ;
- separer le jugement de l'execution ;
- permettre un audit post-incident.

### Proprietaire

Le broker est proprietaire de `ActionDecision`.
Il ne possede pas necessairement tout l'authZ global du systeme, mais il possede la decision d'action sensible.

### Attributs conceptuels minimaux

- `decision_id`
- `action_request_id`
- `status`
- `policy_refs`
- `reason_codes`
- `decided_at`
- `decided_by`
- `expires_at`

### Etats possibles

- `AUTHORIZED`
- `REQUIRES_APPROVAL`
- `REJECTED`

---

## 4.7 ApprovalRecord

### Definition

`ApprovalRecord` represente une intervention humaine explicite dans la chaine de decision.

### Role

Il sert a :

- debloquer une action si la policy l'exige ;
- enregistrer un refus humain ;
- conserver la trace d'un consentement ou d'une validation explicite.

### Attributs conceptuels minimaux

- `approval_id`
- `action_request_id`
- `approver_id`
- `outcome`
- `comment`
- `approved_at`

### Etats possibles

- `APPROVED`
- `DENIED`

---

## 4.8 ActionExecution

### Definition

`ActionExecution` represente la tentative concrete d'execution apres decision.

### Role

Elle sert a :

- tracer l'execution technique ;
- separer la decision de l'emission effective ;
- conserver la reponse du fournisseur externe ou de l'adaptateur.

### Attributs conceptuels minimaux

- `execution_id`
- `action_request_id`
- `decision_id`
- `executor_ref`
- `status`
- `started_at`
- `ended_at`
- `provider_response_ref`
- `error_code`

### Etats possibles

- `PENDING`
- `RUNNING`
- `SUCCEEDED`
- `FAILED`

---

## 4.9 ExternalEffectRecord

### Definition

`ExternalEffectRecord` represente l'effet externe effectivement emis.

### Role

Il sert a :

- attester qu'une action a quitte le systeme ;
- relier l'effet a la demande, la decision et l'execution ;
- porter l'idempotence des effets externes.

### Attributs conceptuels minimaux

- `effect_id`
- `action_request_id`
- `effect_type`
- `target_ref`
- `provider_message_id`
- `idempotency_key`
- `emitted_at`

### Premier effet vise

Pour `send_external_email`, le premier `effect_type` cible est :

- `message_sent`

---

## 4.10 RunRecord

### Definition

`RunRecord` represente l'execution effective d'un agent pour une operation.

### Role

Il conserve :

- l'agent choisi ;
- l'etat de l'execution ;
- les timestamps ;
- les entrees/sorties ;
- les erreurs ;
- les metriques.

### Attributs conceptuels

- `run_id`
- `task_id`
- `agent_id`
- `status`
- `selection_reason`
- `started_at`
- `ended_at`
- `input_refs`
- `output_refs`
- `error`
- `metrics`
- `parent_run_ids`
- `decision_refs`

### Position dans le modele

`RunRecord` reste utile pour le routage et l'execution d'operations.
Mais pour une action sensible, il ne remplace ni `ActionDecision` ni `ExternalEffectRecord`.

---

## 4.11 ArtifactRecord

### Definition

`ArtifactRecord` represente une donnee ou un resultat consomme, produit ou snapshotte dans le systeme.

### Role

Il permet de referencer proprement :

- des entrees ;
- des sorties ;
- des fichiers ;
- des blobs structures ;
- un contenu fige servant de base a une decision.

### Attributs conceptuels

- `artifact_id`
- `type`
- `format`
- `location`
- `schema_ref`
- `hash`
- `version`
- `created_at`
- `created_by_run`
- `source_ref`
- `metadata`

### Invariant important

Tout artefact engageant doit etre reference de maniere immuable.

---

## 4.12 DecisionRecord

### Definition

`DecisionRecord` represente une conclusion produite par le systeme dans un flux analytique plus general.

### Role

Il permet d'isoler la notion de decision analytique de la simple sortie brute.

### Distinction

`DecisionRecord` n'est pas `ActionDecision`.

- `DecisionRecord` : conclusion metier ou analytique issue d'un run ;
- `ActionDecision` : jugement du broker sur une action sensible.

---

## 4.13 ProvenanceNode

### Definition

Noeud du graphe de provenance.

### Types de noeuds possibles

- principal
- artifact
- agent
- operation
- task
- action_request
- action_decision
- action_execution
- external_effect
- run

---

## 4.14 ProvenanceEdge

### Definition

Relation orientee entre deux noeuds de provenance.

### Types de relations possibles

- `REQUESTED_BY`
- `ACTS_AS`
- `USES`
- `JUSTIFIED_BY`
- `EVALUATED_AGAINST`
- `DECIDED_AS`
- `APPROVED_BY`
- `EXECUTED_AS`
- `EMITTED_AS`
- `PRODUCED`

---

## 5. Relations principales du domaine

Les relations metier principales sont :

- un `OperationContract` decrit une operation ;
- un `AgentSpec` declare un ou plusieurs `OperationBinding` ;
- une `TaskRequest` reference une operation demandee ;
- une `ActionRequest` reference une action sensible precise ;
- une `ActionDecision` statue sur une `ActionRequest` ;
- un `ApprovalRecord` peut debloquer ou refuser une action ;
- une `ActionExecution` execute une action autorisee ;
- un `ExternalEffectRecord` atteste l'effet externe emis ;
- la provenance relie l'ensemble.

---

## 6. Vue relationnelle simplifiee

### Operation -> Contrat

- 1 operation canonique
- 1 contrat principal minimal par version

### Agent -> Operation

- un agent peut supporter plusieurs operations
- une operation peut etre supportee par plusieurs agents

### ActionRequest -> ActionDecision

- une action request donne lieu a une decision explicite
- une nouvelle version engageante de la demande implique une nouvelle action request

### ActionDecision -> ApprovalRecord

- une decision peut exiger 0..n approbations

### ActionDecision -> ActionExecution

- une action autorisee ou approuvee peut donner lieu a 0..n executions techniques

### ActionExecution -> ExternalEffectRecord

- une execution peut produire 0..n effets externes
- un effet externe engageant doit etre relie a une cle d'idempotence

---

## 7. Invariants metier v1

Les invariants suivants doivent rester vrais.

### 7.1 Une operation sensible sans contrat exploitable n'est pas valide

Aucune action sensible ne doit s'appuyer sur une operation non contractualisee.

### 7.2 Une ActionRequest acceptee est immuable

Le broker juge une demande figee, pas un brouillon mouvant.

### 7.3 Aucune action sensible n'est executee sans ActionDecision

L'execution sans decision explicite est interdite.

### 7.4 Une ActionDecision porte sur un snapshot de contenu

Le broker autorise un contenu reference de maniere stable.

### 7.5 Les effets externes doivent etre idempotents

Une meme `idempotency_key` ne doit pas produire deux emissions engageantes distinctes.

### 7.6 Le systeme est fail-closed

En cas de doute sur la legitimite d'une action, le systeme bloque ou escalade.

### 7.7 La provenance doit etre reconstituable

A partir d'un effet externe, il doit etre possible de remonter vers :

- la demande ;
- la decision ;
- l'identite d'envoi ;
- les artefacts de contenu ;
- l'execution ;
- l'agent et l'operation.

---

## 8. Chaine de provenance cible

La chaine cible de provenance est :

`requester -> action_request -> content_snapshot -> operation_contract -> action_decision -> action_execution -> external_effect`

Toutes les actions n'utiliseront pas necessairement tous ces maillons, mais le modele doit permettre de les representer.

---

## 9. Exemple metier canonique

## 9.1 Cas d'usage

On veut autoriser ou bloquer un envoi d'email externe.

### Etapes

1. un workflow amont produit un brouillon d'email ;
2. ce brouillon est fige comme `content_snapshot_ref` ;
3. une `ActionRequest` de type `send_external_email` est creee ;
4. le broker valide le contrat d'operation et le contexte ;
5. le broker rend une `ActionDecision` ;
6. si la decision est `AUTHORIZED`, une `ActionExecution` est lancee ;
7. si l'email part, un `ExternalEffectRecord` est cree ;
8. toute la chaine reste audit-able.

### Objets impliques

- `OperationContract`
- `OperationBinding`
- `ActionRequest`
- `ActionDecision`
- `ApprovalRecord`
- `ActionExecution`
- `ExternalEffectRecord`
- `ArtifactRecord`

---

## 10. Distinctions importantes

### Access control vs action decision

Le systeme peut consommer des informations d'autorisation globale.
Mais son coeur n'est pas de dire seulement "qui peut acceder a quoi".
Son coeur est de dire "cette action sensible precise peut-elle avoir lieu maintenant".

### Task vs action request

Une `TaskRequest` demande un resultat.
Une `ActionRequest` demande un effet potentiel sur le monde.

### Decision analytique vs decision d'action

Une conclusion metier n'est pas encore une permission d'agir.

### Snapshot vs contenu mutable

Le broker n'autorise pas un brouillon mouvant.
Il autorise un contenu fige.

### Execution vs effet externe

Une execution technique reussie n'est pas encore, a elle seule, une preuve d'effet externe correctement attribue.

---

## 11. Operations, contrats, actions et decisions

L'operation exprime **ce que le systeme sait demander**.
Le contrat d'operation exprime **ce que cette operation attend et produit**.
Le binding exprime **comment un agent concret couvre cette operation**.
L'action request exprime **ce qu'un workflow veut effectivement faire**.
L'action decision exprime **ce que le broker autorise ou refuse**.

### Point cle

Le projet reste contract-first, mais il ne s'arrete pas au routage d'agents.
Il devient un broker quand il possede la `ActionDecision`.

---

## 12. Hypotheses de modelisation pour la phase 1

Pour garder la mise en oeuvre simple au debut :

- le premier cas canonique est `send_external_email` ;
- `ActionRequest` est traitee comme objet immuable ;
- l'enforcement peut rester limite a un petit nombre de points sensibles ;
- le format des policies peut rester simple ;
- la persistance peut rester relationnelle ;
- l'UI peut rester secondaire.

---

## 13. Questions ouvertes

Certaines decisions restent ouvertes pour les phases suivantes :

- faut-il typer fortement `PrincipalRef`, `SenderRef` et `RecipientRef` des la premiere phase ?
- faut-il garder `TaskRequest` comme primitive generale ou la faire reculer au profit d'objets plus specialises ?
- faut-il introduire une `RiskClass` explicite des la phase suivante ?
- faut-il porter plus d'elements de consentement dans le modele central ?
- faut-il versionner explicitement les policies au meme niveau que les contrats d'operation ?
- comment generaliser `send_external_email` vers d'autres actions sensibles sans rediluer le modele ?

---

## 14. Resume

Le modele metier cible du broker repose sur deux familles d'objets :

- les objets de contrat et d'execution d'operation ;
- les objets de demande, decision et effet pour les actions sensibles.

Le noyau distinctif du projet n'est donc plus seulement :

- choisir un agent compatible ;

mais aussi :

- juger une action sensible precise ;
- l'autoriser, l'escalader ou la refuser ;
- et conserver une trace defendable de cette decision.
