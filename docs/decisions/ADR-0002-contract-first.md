# ADR-0002 - Adopter une approche contract-first pour les operations

## Statut

Accepte

## Contexte

Le projet repose sur l'enregistrement et l'orchestration d'agents heterogenes :

- agents LLM,
- agents de vision,
- scripts Python,
- moteurs de regles,
- services externes.

Sans description explicite, l'integration d'agents devient vite fragile :

- les entrees/sorties ne sont pas claires,
- le matching est approximatif,
- l'orchestration repose sur des hypotheses implicites,
- l'auditabilite est faible.

Dans beaucoup de systemes, un agent est seulement decrit par une fonction ou un endpoint.
Cela suffit pour une execution ponctuelle, mais pas pour un broker charge de choisir un agent de maniere explicable.

Le point important est le suivant : le systeme ne route pas seulement des agents, il route des implementations d'operations.
Il faut donc distinguer :

- le contrat canonique de l'operation ;
- la declaration par un agent du fait qu'il supporte cette operation ;
- les details d'execution propres a cet agent.

---

## Decision

Le systeme adopte un modele contract-first centre sur l'operation.

Le contrat est un objet metier de premier rang, mais il est porte par l'operation, pas embarque directement comme objet unique dans chaque agent.

Le modele metier distingue donc :

- `OperationContract` : definition canonique d'une operation et de ses attentes ;
- `OperationBinding` : declaration par un agent du fait qu'il supporte une operation donnee ;
- `AgentSpec` : description d'un agent, de son runtime et de ses bindings d'operations ;
- `TaskRequest` : demande d'execution d'une operation donnee.

Un `OperationContract` doit, a minima, decrire :

- le nom de l'operation ;
- la version de l'operation ;
- une politique de compatibilite de version ;
- les types d'entree acceptes ;
- les types de sortie produits ;
- des ports d'entree/sortie si le niveau de formalisation l'exige ;
- les schemas d'entree/sortie dans un format stable ;
- les exigences de contexte ;
- les preconditions et postconditions pertinentes ;
- les exigences de qualite et de provenance.

Le broker s'appuie sur ce contrat pour :

- valider une task vis-a-vis de l'operation demandee ;
- evaluer l'eligibilite des agents qui declarent supporter cette operation ;
- selectionner un agent ;
- verifier, apres execution, que la promesse contractuelle a bien ete tenue ;
- produire une explication minimale du choix effectue.

---

## Consequences positives

- contrat canonique partage entre plusieurs agents ;
- semantique d'operation plus stable ;
- meilleure separation entre intention metier et details d'execution ;
- matching plus explicite ;
- meilleure base pour l'explicabilite du routage ;
- meilleure gestion de l'heterogeneite.

---

## Consequences negatives

- cout initial de modelisation plus eleve ;
- besoin de distinguer ce qui releve du contrat d'operation et ce qui releve du binding agent-operation ;
- migration plus exigeante si un ancien modele "agent + contrat embarque" existe deja.

---

## Alternatives considerees

### 1. Decrire les agents uniquement par texte libre

Rejete.

Raisons :

- non exploitable de maniere fiable ;
- matching trop flou ;
- explicabilite faible.

### 2. Deduire les contrats implicitement du code

Rejete pour le MVP.

Raisons :

- fragile ;
- depend du runtime ;
- complique la validation ;
- peu portable.

### 3. Contrat optionnel

Rejete.

Raisons :

- introduit une ambiguite forte ;
- affaiblit l'identite meme du projet.

### 4. Mettre un contrat complet et autonome dans chaque agent

Non retenu comme modele principal.

Raisons :

- duplique la semantique metier entre agents ;
- melange contrat canonique et details d'implementation ;
- complique le versioning d'une meme operation supportee par plusieurs agents.

---

## Consequence pratique immediate

Le modele metier inclut :

- un registre de `OperationContract` ;
- des `AgentSpec` qui declarent des `OperationBinding` ;
- des `TaskRequest` qui referencent une `requested_operation` et eventuellement une version.

Les premiers champs du contrat portent sur :

- `operation_name`
- `operation_version`
- `version_compatibility_policy`
- `input_ports`
- `output_ports`
- `input_schema`
- `output_schema`
- `context_schema`
- `required_context_keys`
- `preconditions`
- `postconditions`
- `quality_requirements`
- `provenance_requirements`

Une task est d'abord comparee au `OperationContract`, puis les agents candidats sont filtres selon leurs bindings et leurs contraintes d'execution.

Le moteur de matching fonctionne en quatre temps :

1. validation de la task contre le contrat d'operation canonique ;
2. evaluation des `OperationBinding` des agents candidats ;
3. scoring et selection ;
4. validation post-execution des garanties declarees par le contrat.

En consequence :

- le matcher ne doit pas seulement verifier `supports_operation` ;
- il doit aussi lire `supported_input_types` et `supported_output_types` du binding ;
- la compatibilite de version doit suivre une politique explicite ;
- les schemas et le contexte doivent etre validables de maniere stable ;
- `postconditions`, `quality_requirements` et `provenance_requirements` doivent etre relies a des controles moteur explicites s'ils restent dans le coeur du modele.

---

## Revision future possible

Cette decision pourra evoluer vers :

- des schemas plus riches ;
- une ontologie plus forte des operations ;
- des bindings agents plus expressifs ;
- des contrats negociables entre agents ;
- une distinction plus fine entre garanties canoniques et garanties specifiques a un agent.

Mais le principe de base restera inchange :

> un agent brokerable implemente explicitement une operation contractuellement decrite
