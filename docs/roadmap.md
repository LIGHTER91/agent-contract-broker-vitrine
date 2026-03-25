# Roadmap - Broker d'execution IA pour actions sensibles

## 1. Objectif global

L'objectif du projet est de construire un broker capable de :

- decrire des operations via des contrats explicites ;
- recevoir des demandes d'actions sensibles ;
- statuer proprement sur ces actions ;
- executer les actions autorisees ;
- conserver une preuve exploitable de toute la chaine.

La roadmap est organisee pour privilegier d'abord :

1. le **noyau de decision d'action** ;
2. la **preuve et la provenance** ;
3. l'**integration avec des orchestrateurs existants**.

---

## 2. Principes de progression

Le developpement suit les principes suivants :

1. construire le **coeur du broker** avant l'interface ;
2. privilegier la **clarte du domaine** avant la sophistication technique ;
3. traiter l'**action sensible** comme primitive de premier rang ;
4. garantir un **enforcement partiel mais reel** ;
5. ne pas diluer le projet dans un orchestrateur generaliste.

---

## 3. Phase 0 - Cadrage

### Objectif

Figer le langage metier, le perimetre, les concepts principaux et les decisions d'architecture.

### Livrables

- `docs/architecture.md`
- `docs/domain-model.md`
- `docs/roadmap.md`
- `docs/decisions/ADR-0001-modular-monolith.md`
- `docs/decisions/ADR-0002-contract-first.md`
- `docs/decisions/ADR-0003-provenance-native.md`
- `docs/decisions/ADR-0004-sensitive-action-broker.md`

### Resultats attendus

- vision du projet stabilisee ;
- MVP borne ;
- objets de domaine cibles identifies ;
- premier cas canonique choisi ;
- langage commun pret pour l'implementation.

---

## 4. Phase 1 - Noyau contractuel

### Objectif

Conserver et durcir le socle contract-first du broker.

### Ce que cette phase doit inclure

- modeles de domaine d'operation ;
- registre d'agents en memoire ;
- registre de contrats d'operations ;
- moteur de matching ;
- strategie de selection simple ;
- service broker local ;
- executeur local minimal ;
- tests unitaires.

### Entites et composants attendus

- `OperationContract`
- `OperationBinding`
- `AgentSpec`
- `TaskRequest`
- `RunRecord`
- `OperationContractRegistry`
- `OperationContractMatcher`
- `BrokerService`
- `ExecutorPort`

### Criteres de reussite

- un contrat d'operation peut etre enregistre ;
- un agent peut etre enregistre ;
- une operation peut etre routee proprement ;
- le matching fonctionne ;
- le tout est testable localement.

---

## 5. Phase 2 - Broker d'actions sensibles

### Objectif

Introduire la vraie couche differenciante du projet : la decision d'action sensible.

### Ce que cette phase doit inclure

- `ActionRequest` immuable ;
- `ActionDecision` ;
- `ApprovalRecord` ;
- `ActionExecution` ;
- `ExternalEffectRecord` ;
- etats `AUTHORIZED` / `REQUIRES_APPROVAL` / `REJECTED` ;
- cle d'idempotence ;
- references immuables vers le contenu soumis a decision.

### Premier cas canonique

- `send_external_email`

### Criteres de reussite

- une action sensible peut etre exprimee sans ambiguite ;
- le broker peut rendre une decision explicite ;
- une action non autorisee est bloquee ;
- une action autorisee peut etre executee ;
- l'effet externe reste rattache a la demande et a la decision.

---

## 6. Phase 3 - API et persistance du control plane

### Objectif

Passer du prototype en memoire a un service exploitable.

### Ce que cette phase doit inclure

- API FastAPI minimale ;
- persistance SQLite ou relationnelle simple ;
- repositories concrets alignes sur le nouveau domaine ;
- endpoints pour operations, agents, action requests, decisions et executions ;
- persistance des artefacts snapshots ;
- lecture des preuves.

### Endpoints minimaux envisages

- `POST /operations`
- `POST /agents`
- `POST /action-requests`
- `GET /action-decisions/{id}`
- `GET /action-executions/{id}`
- `GET /external-effects/{id}`

### Criteres de reussite

- les contrats persistent entre les redemarrages ;
- les actions sensibles persistent entre les redemarrages ;
- les decisions sont consultables ;
- les executions et effets externes sont retrouvables ;
- le broker est appelable via HTTP.

---

## 7. Phase 4 - Provenance et preuve natives

### Objectif

Faire de la preuve d'action un objet central et exploitable.

### Ce que cette phase doit inclure

- references immuables vers le contenu autorise ;
- liens entre demandeur, action request, decision, execution et effet ;
- lineage vers les artefacts sources ;
- traces de policy appliquee ;
- reconstitution d'une chaine de responsabilite.

### Criteres de reussite

A partir d'un effet externe, on peut remonter vers :

- le demandeur ;
- l'identite d'envoi ;
- la demande ;
- la decision ;
- les artefacts de contenu ;
- l'execution ;
- l'operation et l'agent.

---

## 8. Phase 5 - Integrations et enforcement reel

### Objectif

Brancher le broker sur des points sensibles d'execution reels.

### Ce que cette phase doit inclure

- adaptateur email minimal ;
- point d'enforcement sur un outil ou connecteur de send ;
- integration avec un orchestrateur amont ou workflow existant ;
- support explicite de l'idempotence au point d'emission.

### Exemples de points d'integration

- adaptateur SMTP / provider email ;
- wrapper autour d'un node d'envoi ;
- connecteur HTTP ou MCP si pertinent.

### Criteres de reussite

- le broker peut reellement bloquer ou autoriser un envoi ;
- le workflow amont ne contourne pas le point critique cible ;
- une emission est reliee a une idempotency key exploitable.

---

## 9. Phase 6 - Approbations et explicabilite

### Objectif

Rendre les refus, escalades et autorisations lisibles.

### Ce que cette phase doit inclure

- motifs de rejet ;
- politiques appliquees ;
- approbations humaines explicites ;
- justification minimale de la decision du broker ;
- resume lisible de la chaine de decision.

### Criteres de reussite

Le broker peut repondre aux questions :

- pourquoi l'action a-t-elle ete autorisee ?
- pourquoi a-t-elle ete bloquee ?
- qui l'a approuvee si elle a ete escaladee ?

---

## 10. Phase 7 - Extension a d'autres actions sensibles

### Objectif

Generaliser progressivement le modele sans le rediluer.

### Actions candidates

- `write_crm_record`
- `send_external_message`
- `create_contractual_document`
- `request_signature`
- `issue_refund`

### Criteres de reussite

- chaque nouvelle action est modelisee sans casser les invariants du coeur ;
- l'idempotence et la preuve restent traitees comme des primitives.

---

## 11. Ce qu'il faut deprioriser

Pour preserver le projet, il faut deprioriser au debut :

- orchestrateur complet concurrent de n8n ;
- multi-agent complexe ;
- UI riche ;
- consensus entre agents ;
- plugins nombreux ;
- systeme d'authZ global universel ;
- gouvernance exhaustive de toute la donnee de l'entreprise.

---

## 12. Premier chemin critique

Le chemin critique recommande est :

1. phase 0 - cadrage ;
2. phase 1 - noyau contractuel ;
3. phase 2 - action decision ;
4. phase 3 - API + persistance ;
5. phase 4 - preuve et provenance ;
6. phase 5 - enforcement reel ;
7. phase 6 - approbations et explicabilite.

---

## 13. Premier scenario de demonstration recommande

Le premier scenario demonstrable recommande est :

1. un workflow amont prepare un email externe ;
2. le contenu est snapshotte ;
3. une `ActionRequest` `send_external_email` est soumise ;
4. le broker evalue le contrat et les regles ;
5. le broker autorise, bloque ou escalade ;
6. si autorise, l'envoi est execute ;
7. l'effet externe est enregistre ;
8. le systeme affiche la chaine complete.

### Pourquoi ce scenario ?

Parce qu'il montre en une seule demo :

- contrat d'operation ;
- decision d'action ;
- fail-closed ;
- idempotence ;
- provenance ;
- enforcement reel.

---

## 14. Resume

La roadmap du projet suit une logique simple :

- d'abord figer correctement le domaine ;
- ensuite construire le coeur de decision d'action ;
- puis rendre la preuve exploitable ;
- enfin brancher le systeme sur des points d'execution reels.

Le projet doit rester gouverne par son idee centrale :

> un broker d'execution IA pour actions sensibles, capable de statuer proprement et de produire une preuve defendable
