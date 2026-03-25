# Architecture - Broker d'execution IA pour actions sensibles

## 1. Vision

Ce projet vise a construire un **broker d'execution IA audit-grade** capable de :

- decrire des operations via des contrats explicites ;
- recevoir des demandes d'action sensibles ;
- statuer explicitement sur ces actions ;
- autoriser, bloquer ou escalader selon des politiques lisibles ;
- executer l'action au point sensible ;
- conserver une trace defendable de toute la chaine de decision.

Le projet ne cherche pas a remplacer n8n, LangGraph ou d'autres orchestrateurs.
Il se place **au-dessus ou au point critique** des actions qui engagent le systeme vers l'exterieur.

Sa valeur centrale repose sur quatre piliers :

1. **Contrats explicites d'operation**
2. **Decision explicite sur l'action sensible**
3. **Enforcement partiel mais reel**
4. **Provenance et preuve natives**

---

## 2. Probleme adresse

Dans beaucoup de systemes agentiques ou workflows IA :

- les agents peuvent atteindre des outils sensibles trop directement ;
- les orchestrateurs decrivent le flux, mais pas la legitimite finale de l'action ;
- le choix d'agir reste opaque ;
- l'attribution "qui a demande quoi, au nom de qui, avec quel contenu" est incomplete ;
- l'audit se reduit a des logs techniques ;
- les effets externes irreversibles sont difficiles a rejouer ou a defendre apres incident.

Le projet repond a ce probleme en fournissant un noyau capable de faire le lien entre :

- **ce qu'une operation signifie contractuellement** ;
- **ce qu'un agent sait implementer** ;
- **ce qu'une action sensible demande reellement** ;
- **pourquoi cette action a ete autorisee, bloquee ou escaladee** ;
- **comment l'effet externe a ete effectivement emis**.

---

## 3. Positionnement conceptuel

Le systeme ne doit pas etre pense comme un simple orchestrateur d'agents.

Il doit etre pense comme un :

> **control plane pour actions IA sensibles**

Plus precisement :

- il reste un broker d'IA ;
- il ne cherche pas a posseder tout le workflow ;
- il cherche a posseder la **decision d'action** ;
- il controle les points d'effet externe ;
- il laisse l'orchestration generale a des outils existants quand cela fait sens.

Le projet se situe donc a l'intersection de :

- orchestration d'agents ;
- contrats d'operation ;
- gouvernance d'action ;
- provenance / audit ;
- enforcement sur actions sensibles.

---

## 4. Objectifs

### 4.1 Objectif principal

Construire un broker capable de statuer proprement sur une action sensible demandee par un workflow IA, puis de conserver une trace exploitable de cette decision et de son execution.

### 4.2 Objectifs fonctionnels

Le systeme doit permettre de :

- enregistrer un agent avec ses bindings d'operations ;
- enregistrer un contrat d'operation ;
- recevoir une `ActionRequest` immuable ;
- evaluer cette demande vis-a-vis du contrat, du contexte, de la policy et du risque ;
- produire une `ActionDecision` explicite ;
- executer l'action si elle est autorisee ;
- enregistrer l'execution et l'effet externe ;
- reconstruire la chaine complete de responsabilite.

### 4.3 Objectifs techniques

Le systeme doit etre :

- modulaire ;
- testable ;
- extensible a plusieurs types d'agents et de points d'integration ;
- independant autant que possible des details d'infrastructure ;
- fail-closed sur les actions a impact ;
- assez simple pour un MVP, mais assez rigoureux pour un incident post-mortem.

---

## 5. Non-objectifs du MVP

Le MVP ne cherche pas a fournir :

- un orchestrateur complet concurrent de n8n ou LangGraph ;
- une marketplace d'agents ;
- un builder no-code generaliste ;
- une plateforme d'autorisation universelle remplacant tous les systemes d'authZ ;
- un moteur distribue de scheduling ;
- un systeme de consensus multi-agent ;
- une UI enterprise complete ;
- une gouvernance exhaustive de toutes les donnees de l'entreprise.

Le MVP cherche a controler **une categorie precise d'actions sensibles**.

---

## 6. Perimetre du systeme

### 6.1 Dans le systeme

Le broker prend en charge :

- le registre d'agents ;
- le registre des contrats d'operations ;
- la lecture et validation des contrats d'operation ;
- le matching operation -> agent ;
- la creation d'une `ActionRequest` ;
- la decision `AUTHORIZED` / `REQUIRES_APPROVAL` / `REJECTED` ;
- l'execution de l'action au point sensible ;
- l'enregistrement des runs, preuves et effets externes ;
- l'explication minimale de la decision prise.

### 6.2 Hors du systeme

Restent hors du perimetre initial :

- l'orchestration complete de tous les workflows ;
- la gestion globale des identites et des roles de l'entreprise ;
- le remplacement complet des outils d'automation existants ;
- la facturation ;
- le deploiement distribue avance ;
- l'observabilite infra a grande echelle ;
- l'edition visuelle complete de pipelines.

---

## 7. Concepts architecturaux centraux

### 7.1 Agent

Un agent est un composant executable qui expose une ou plusieurs implementations d'operations.

### 7.2 Contrat d'operation

Le contrat d'operation decrit :

- ce qu'une operation accepte ;
- ce qu'elle produit ;
- sous quelles contraintes generales ;
- avec quels elements de qualite et de provenance.

### 7.3 Operation binding

Un binding relie un agent a une operation donnee.
Il indique ce que l'agent sait reellement executer pour cette operation.

### 7.4 TaskRequest

`TaskRequest` reste utile pour le routage generique d'operations internes ou non sensibles.

### 7.5 ActionRequest

`ActionRequest` est la primitive centrale pour une action sensible.
Elle represente une intention d'action precise, attribuee, immuable et jugeable.

### 7.6 ActionDecision

`ActionDecision` est la decision explicite du broker sur une action sensible.
Le broker en est proprietaire.

### 7.7 ApprovalRecord

`ApprovalRecord` capture une approbation ou un refus humain lorsque la policy l'exige.

### 7.8 ActionExecution

`ActionExecution` represente la tentative concrete d'execution apres autorisation.

### 7.9 ExternalEffectRecord

`ExternalEffectRecord` represente l'effet externe effectivement emis.

### 7.10 Artifact

Un artifact est un objet consomme, produit ou snapshotte pour supporter la decision et l'execution.

### 7.11 Provenance

La provenance retrace les dependances entre :

- acteur demandeur ;
- artefacts ;
- operation ;
- agent ;
- decision ;
- execution ;
- effet externe.

---

## 8. Principes d'architecture

### 8.1 Contract-first

Aucune operation ne doit etre integree sans contrat explicite.
Le contrat d'operation est un objet de premier rang du systeme.

### 8.2 Action-decision-first

Le coeur du produit ne doit pas etre la simple permission d'acceder a un outil.
Il doit etre la decision explicite sur une action sensible precise.

Le broker ne possede pas necessairement tout l'authZ global.
En revanche, il possede la `ActionDecision`.

### 8.3 Fail-closed

En cas de doute, le systeme doit :

- bloquer ;
- demander une approbation ;
- ou rejeter explicitement.

Il ne doit pas deviner en production.

### 8.4 References immuables pour ce qui engage

Toute action sensible doit etre jugee a partir d'artefacts references de maniere stable.

Le broker doit autoriser un **snapshot** de contenu, pas un brouillon mutable.

### 8.5 Enforcement partiel mais reel

Le systeme n'a pas besoin de posseder tout le workflow.
Il doit en revanche posseder au moins un point critique ou il peut effectivement :

- autoriser ;
- bloquer ;
- escalader ;
- executer.

### 8.6 Provenance-native

La provenance ne doit pas etre un logging cosmetique.
Elle fait partie du coeur metier.

### 8.7 Heterogeneite par adaptateurs

Le noyau metier ne depend pas directement du type d'agent ou de l'orchestrateur amont.

### 8.8 Coeur metier independant de l'infrastructure

Le domaine ne doit pas dependre directement de FastAPI, SQLAlchemy ou d'un orchestrateur donne.

### 8.9 Modular monolith d'abord

Le systeme demarre sous forme de monolithe modulaire.

---

## 9. Style d'architecture retenu

Le style retenu pour le MVP est :

- **modular monolith**
- **hexagonal architecture**
- **domain-centered design leger**

Pourquoi ce choix ?

Parce que le probleme principal est un probleme de modelisation metier, de decision d'action et de preuve, pas de scalabilite distribuee.

---

## 10. Decoupage logique des modules

### 10.1 Domaine

Contient :

- les entites metier ;
- les value objects ;
- les regles metier ;
- les interfaces metier.

Exemples :

- `OperationContract`
- `OperationBinding`
- `TaskRequest`
- `ActionRequest`
- `ActionDecision`
- `ApprovalRecord`
- `ActionExecution`
- `ExternalEffectRecord`

### 10.2 Application

Contient :

- les cas d'usage ;
- les orchestrations metier ;
- les DTO applicatifs ;
- la coordination entre validation, decision, execution et persistance.

### 10.3 Infrastructure

Contient :

- repositories ;
- adaptateurs d'execution ;
- stockage d'artifacts ;
- connecteurs vers orchestrateurs ou outils externes ;
- API externes.

### 10.4 Interfaces

Contient :

- API REST ;
- CLI ;
- UI future ;
- points d'integration vers orchestrateurs existants.

---

## 11. Patterns principaux

### 11.1 Adapter

Pour encapsuler differents runtimes et differents points d'effet externe.

### 11.2 Strategy

Pour choisir un agent parmi plusieurs candidats compatibles.

### 11.3 Specification

Pour exprimer les regles de compatibilite :

- task -> operation ;
- operation -> agent ;
- action -> decision autorisable.

### 11.4 Policy decision

Pour rendre une decision explicite sur l'action :

- `AUTHORIZED`
- `REQUIRES_APPROVAL`
- `REJECTED`

### 11.5 Repository

Pour separer le domaine du stockage.

### 11.6 State machine

Pour modeliser les transitions :

- de la decision ;
- de l'execution ;
- de l'effet externe.

### 11.7 Domain events

Pour tracer le cycle de vie :

- `ActionRequested`
- `ActionAuthorized`
- `ActionApprovalRequired`
- `ActionRejected`
- `ActionExecutionStarted`
- `ExternalEffectEmitted`

---

## 12. Flux fonctionnel nominal

Le premier scenario nominal cible est :

1. un orchestrateur ou workflow amont prepare une intention `send_external_email` ;
2. cette intention devient une `ActionRequest` immuable ;
3. le broker valide le contrat d'operation, le contexte et les references d'artefacts ;
4. le broker choisit un agent ou adaptateur compatible ;
5. le broker rend une `ActionDecision` ;
6. si la decision est `AUTHORIZED`, l'action est executee ;
7. si la decision est `REQUIRES_APPROVAL`, un `ApprovalRecord` est attendu ;
8. si l'action part, un `ExternalEffectRecord` est cree ;
9. toute la chaine reste reconstituable.

---

## 13. Premiere cible MVP

Le MVP doit demontrer :

- un registre de contrats d'operations ;
- un registre d'agents ;
- un moteur de matching simple ;
- une `ActionRequest` immuable ;
- une `ActionDecision` explicite ;
- une execution controlee ;
- un enregistrement d'effet externe ;
- une trace defendable.

### Demo cible

Exemple :

- un workflow prepare un email externe ;
- le broker verifie le contrat `send_external_email` ;
- le broker autorise ou bloque l'envoi ;
- si autorise, l'envoi est execute via un point controle ;
- le systeme affiche la chaine :

`requester -> action request -> operation contract -> action decision -> execution -> external effect`

---

## 14. Risques principaux

### 14.1 Risque de retour au flou

Si le systeme retombe dans un simple `TaskRequest` generique pour les actions sensibles, il perd sa force.

### 14.2 Risque d'enforcement cosmetique

Si le broker ne peut pas reellement bloquer ou autoriser au point sensible, il devient un simple outil d'observabilite.

### 14.3 Risque de contrat trop faible

Si le contrat d'operation n'est qu'une description textuelle, la decision reste fragile.

### 14.4 Risque de provenance incomplete

Si la decision, le snapshot de contenu et l'effet externe ne sont pas relies, l'audit devient indefendable.

---

## 15. Decisions structurantes deja prises

1. le projet demarre en **modular monolith** ;
2. le systeme est **contract-first** ;
3. la tracabilite est **native** ;
4. le broker possede la **decision d'action** ;
5. `ActionRequest` doit etre **immuable** ;
6. le premier cas canonique est **`send_external_email`** ;
7. l'enforcement doit etre **partiel mais reel**.

---

## 16. Ce que prepare cette architecture

Cette architecture prepare les evolutions futures suivantes :

- approbations humaines explicites ;
- policies plus riches ;
- autres actions sensibles : ecriture CRM, signature, remboursement, suppression ;
- integrations avec orchestrateurs existants ;
- replay controle ;
- visualisation de preuve et de provenance ;
- enrichissement progressif des garanties d'audit.

---

## 17. Resume

Le systeme est concu comme un **broker d'execution IA pour actions sensibles**, centre sur :

- la description formelle des operations ;
- la decision explicite sur l'action ;
- l'execution au point sensible ;
- la provenance exploitable ;
- l'enforcement reel.

L'objectif du MVP n'est pas de posseder toute l'orchestration IA, mais de posseder ce qui compte vraiment :

> la decision defendable d'agir ou de ne pas agir
