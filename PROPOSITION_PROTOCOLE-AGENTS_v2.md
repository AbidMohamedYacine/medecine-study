# PROPOSITION — Protocole de communication v2 pour les 4 agents
Rédigé le 2026-12-01, à la demande de l'utilisateur.
Base : recherches web (science, retours d'expérience industriels, méthodes éprouvées)
+ analyse de NOS incidents réels sur sg-04/DELTA 29.
Connexion disponible dans cette conversation : Google Drive (le plan v2 est donc
conçu pour Drive ; les options GitHub/Sheets sont en phase optionnelle).

---

## 0. Vérité scientifique d'abord : « zéro erreur » n'existe pas
Le problème des Deux Généraux (1975) prouve qu'aucun protocole d'échange de
messages ne peut garantir une certitude absolue d'accord entre des parties
séparées, et que la livraison « exactement une fois » est impossible en théorie ;
les systèmes fiables font donc : livraison au-moins-une-fois + traitement
idempotent (rejouer le même message ne produit pas d'effet en double) +
réconciliation d'état régulière. Notre objectif réaliste : **aucune erreur
silencieuse** — toute divergence doit être détectée automatiquement et tôt.

## 1. Ce que dit la recherche (et qui s'applique à nous)
1. **MAST (Cemri et al., NeurIPS 2025, arXiv:2503.13657)** — 1 600+ traces de
   7 frameworks multi-agents : les échecs viennent à ~42 % de spécifications
   floues, ~37 % de désalignement entre agents, ~21 % de vérification faible.
   Donc : le problème n'est presque jamais « l'agent est bête », c'est
   l'organisation. Correctifs recommandés par l'article : définitions claires
   des rôles/tâches, protocoles de communication standardisés, vérification
   croisée et multi-niveaux.
2. **Architecture « blackboard » (Hearsay-II, 1975 ; redécouverte 2025)** —
   les agents ne se parlent pas en privé : ils publient sur un tableau partagé
   STRUCTURÉ EN NIVEAUX (faits bruts / hypothèses / décisions), chaque entrée
   porte sa PREUVE et son NIVEAU DE CONFIANCE, et un ordonnanceur décide qui
   agit ensuite. Un système blackboard a battu les architectures maître-esclave
   de 13–57 % en 2025. Nos fichiers Drive actuels sont un blackboard... mais
   plat, sans niveaux ni confiance.
3. **Anthropic (système multi-agent de production, 2025)** — pattern
   orchestrateur-travailleurs : le chef écrit son plan dans une mémoire
   EXTERNE persistante, chaque sous-agent reçoit objectif + format de sortie
   + limites explicites, et l'évaluation porte sur l'ÉTAT FINAL, pas sur le
   chemin. Leurs pannes de début : agents qui dupliquent le travail et se
   « distraient » avec trop de messages — corrigé par l'état partagé écrit.
4. **Event sourcing (ingénierie logicielle éprouvée)** — on n'écrase JAMAIS
   l'historique : chaque changement est un événement immuable ajouté à la fin
   d'un journal ; l'état courant est une vue recalculée ; une erreur se corrige
   par un événement de correction, pas en réécrivant le passé. Les écritures
   portent la « version attendue » : si quelqu'un a écrit entre-temps,
   l'écriture est rejetée au lieu d'écraser (concurrence optimiste).
5. **Aviation (readback/hearback, CRM)** — communication en BOUCLE FERMÉE :
   émetteur envoie → récepteur répète mot pour mot → émetteur confirme.
   C'est la défense procédurale la plus fiable contre les malentendus.
6. **Git/PR/CI (dév. logiciel)** — une seule source de vérité versionnée,
   changements proposés (pas appliqués d'office), REVUE par un tiers et
   contrôles automatiques obligatoires avant fusion.

## 2. Diagnostic honnête : nos points faibles actuels (vus sur sg-04)
| # | Faiblesse actuelle | Incident réel |
|---|---|---|
| F1 | Événements MODIFIABLES après coup | L'événement de livraison DELTA 29 a été réécrit en place : l'historique original a disparu |
| F2 | Registre CSV réécrit en entier, sans numéro de version vérifié à l'écriture | Risque d'écraser la ligne d'un autre agent parti d'une copie périmée |
| F3 | Texte libre partout, aucun format imposé | Un SHA-256 « recopié » faux a circulé dans 3 documents |
| F4 | Pas d'accusé de lecture | Un agent peut agir sur un registre périmé sans que personne le sache |
| F5 | L'agent qui construit est aussi celui qui « vérifie » | Auto-validation : la QA dit PASS, personne d'indépendant ne rejoue le paquet |
| F6 | Statuts en texte libre, transitions non contrôlées | On a déclaré LIVREE avec un paquet partiel, puis corrigé |
| F7 | Sauvegarde workspace limitée (~128 Mo) | La copie locale du ZIP 326 Mo a disparu silencieusement |

## 3. Le protocole v2 proposé (100 % faisable sur Google Drive)
### Règle 1 — JOURNAL append-only (corrige F1, F3)
- On n'édite JAMAIS un événement publié. Erreur ? → nouvel événement
  `CORRECTION` qui cite `supersede: <ID de l'ancien>`. L'ancien reste lisible.
- Chaque événement suit un MODÈLE FIXE (schema) :
  `id, seq, date, agent, type, lecon, base_registre (version+MD5 lus),
   faits (avec MD5), preuves (liens rapports), confiance (VERIFIE/NON_VERIFIE),
   supersede, ack_requis`.
- Un script `validate_event.py` refuse tout événement incomplet.

### Règle 2 — Registre versionné + écriture protégée (corrige F2)
- Chaque registre publié est IMMUABLE : `REGISTRE_..._v30.csv`, jamais réécrit.
- Avant d'écrire, l'agent déclare la version de base qu'il a lue.
  Au moment de publier, on re-vérifie le MD5 du registre courant sur Drive :
  s'il a changé entre-temps → STOP, relecture, régénération (c'est la
  « concurrence optimiste » de l'event sourcing, adaptée à Drive).
- Un script `register_guard.py` compare ancien/nouveau registre et BLOQUE si
  plus d'une ligne change (sauf événement TRANSFERT explicite).

### Règle 3 — Machine à états des leçons (corrige F6)
Transitions autorisées, dans l'ordre, chacune prouvée par un événement :
`A_FAIRE → RESERVEE (LOCK) → EN_COURS → QA_PASS → ATTENTE_UTILISATEUR →
APPROUVEE (mot de l'utilisateur cité) → LIVREE (ZIP + MD5 vérifiés Drive)`.
Aucun saut possible : pas de LIVREE sans APPROUVEE, pas d'APPROUVEE sans QA_PASS.

### Règle 4 — Boucle fermée / readback (corrige F4)
- À chaque début de session, l'agent publie un mini-événement `SYNC` :
  « lu jusqu'à l'événement n°X, registre vN, MD5 lu = … ».
- Toute consigne importante de l'utilisateur est reformulée (readback) et
  l'action ne démarre qu'après son « oui » quand il y a ambiguïté.
- Un livrable n'est « reçu » que lorsque le MD5 Drive relu correspond :
  c'est le hearback du système.

### Règle 5 — Vérification indépendante et multi-niveaux (corrige F5)
- Niveau 1 : QA automatique par scripts (déjà en place : 151/151, Chromium…).
- Niveau 2 : REJEU DU PAQUET par un autre agent (ou une session neuve) :
  extraction du ZIP LIVRÉ, `md5sum -c`, comparaison à la base officielle,
  sans réutiliser les fichiers de travail du constructeur.
- Niveau 3 : validation humaine (vous) sur le rendu — irremplaçable, comme
  chez Anthropic.

### Règle 6 — Blackboard structuré en niveaux (corrige F3)
Le dossier Drive d'une leçon sépare physiquement :
`FAITS/` (sources + MD5) · `QA/` (rapports machine) · `PLANS/` ·
`DECISIONS/` (approbations utilisateur) · `LIVRABLES/` (ZIP finaux).
Une affirmation sans fichier de preuve dans QA/ vaut NON_VERIFIE.

### Règle 7 — LOCK avec expiration (nouveau)
Le LOCK contient agent, leçon, début, EXPIRATION (ex. 72 h), version du
registre. Un LOCK expiré ne peut être repris que par un événement TRANSFERT
visible de tous — plus de leçon « oubliée verrouillée » ni de vol silencieux.

### Règle 8 — Idempotence des livraisons (nouveau)
Le nom d'un livrable contient leçon + delta + extrait du MD5 du contenu.
Ré-envoyer le même contenu = même livrable (pas de doublon) ; tout paquet
remplacé part en `99_QUARANTAINE/` avec un événement qui dit pourquoi
(plus jamais de « corbeille » silencieuse, cf. F7 et nos anciens ZIP).

### Règle 9 — Hygiène de stockage (déjà appliquée, à généraliser)
Workspace local < 128 Mo ; archives sur Drive avec index RESTAURATION ;
tout agent qui dépasse archive AVANT de continuer.

## 4. Mise en œuvre (par étapes, sans tout casser)
- **Phase 0 (immédiate, 0 outil)** : adopter les règles 1, 3, 4, 6 par
  convention écrite dans INSTRUCTIONS-PERMANENTES.md. Coût : discipline.
- **Phase 1 (petits scripts, ~1 session)** : `validate_event.py`,
  `register_guard.py`, `sync_check.py`, `delivery_gate.py` (produit un
  PASS/FAIL bloquant avant toute annonce LIVREE). C'est notre « CI ».
- **Phase 2 (optionnelle, si vous connectez d'autres applis)** :
  GitHub pour les scripts et le STANDARD (diff, revue, historique parfait),
  Google Sheets pour le registre (plages protégées, validation de données),
  Drive gardant les binaires. À ne faire que si la phase 1 montre ses limites.

## 5. Ce que ça change pour vous
- Moins de questions de ma part, mais mieux ciblées (ambiguïtés réelles).
- Chaque « c'est livré » arrive avec ses preuves relues, pas des souvenirs.
- Un autre agent peut reprendre n'importe quelle leçon en lisant JOURNAL +
  registre, sans vous faire tout répéter.
- Honnêteté garantie par construction : le système rend le mensonge par
  omission VISIBLE (événement manquant, MD5 absent, état sauté = blocage).

## Sources principales
- Cemri et al., « Why Do Multi-Agent LLM Systems Fail? » (MAST), arXiv:2503.13657, NeurIPS 2025.
- Anthropic, « How we built our multi-agent research system », 2025.
- Erman et al., Hearsay-II / blackboard architecture (1975-1980) et analyses 2025-2026.
- Event sourcing & concurrence optimiste (EventStoreDB / littérature system design).
- Readback/hearback & CRM (documentation aviation/CRM).
- Vidéo : « Memory in Multi-Agent Systems: Coordination, Contamination, and Architecture », YouTube, 2026.
- Problème des Deux Généraux (1975) — limite théorique du « zéro erreur ».
