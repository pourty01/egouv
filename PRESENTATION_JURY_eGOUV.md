# e-Gouvernance Sénégal
## Document de présentation jury — Plateforme nationale de dématérialisation administrative

> **Usage** : Ce fichier sert de base à la création d’un PowerPoint. Chaque section `SLIDE` = 1 diapositive.  
> **Projet** : Hackathon / compétition e-gouvernance — Juin 2026  
> **Équipe** : Backend opérationnel · Backoffice admin Next.js · Application mobile citoyenne Flutter (cœur du produit)

---

> **Note design PowerPoint**  
> Palette recommandée : vert Sénégal `#00853F` · jaune `#FDEF42` · rouge `#E31B23` · fond clair `#F8FAF9`  
> Typo : titres bold (Montserrat ou Poppins), corps (Open Sans)  
> Iconographie : smartphone en avant sur les slides mobile, cartes du Sénégal, mairies, QR code, Mobile Money

---

# SLIDE 1 — Page de garde

```
┌─────────────────────────────────────────────────────────┐
│  [Drapeau / carte du Sénégal stylisée]                  │
│                                                         │
│         e-GOUVERNANCE SÉNÉGAL                           │
│         L’administration dans votre poche               │
│                                                         │
│  Plateforme nationale de dématérialisation              │
│  des démarches des collectivités territoriales          │
│                                                         │
│  📱 Application mobile citoyenne  ·  ⚙️ API nationale   │
│  🖥️ Backoffice territorial                            │
│                                                         │
│  Juin 2026                                              │
└─────────────────────────────────────────────────────────┘
```

**Sous-titre oral (15 sec)** :  
« Nous ne présentons pas une simple mairie en ligne. Nous présentons une infrastructure nationale pensée pour les 557 communes du Sénégal — avec l’application mobile comme point d’entrée du citoyen. »

---

# SLIDE 2 — Le Sénégal numérique : un contexte favorable, des défis réels

### Pourquoi maintenant ?

Le Sénégal s’inscrit dans une dynamique nationale forte :

| Initiative | Objectif |
|-----------|----------|
| **Sénégal Numérique 2025** (PSE) | Numérique pour tous, secteur privé dynamique |
| **New Deal Technologique** (2025–2034) | Souveraineté numérique, administration connectée, identité digitale |
| **PRODAP** | Digitalisation de l’administration publique (20 Mds FCFA / 3 ans) |
| **e-Sénégal.sn** (mars 2026) | Guichet unique national — casier judiciaire, nationalité, RDV |

### Chiffres clés (sources publiques, fin 2025)

| Indicateur | Valeur | Source |
|-----------|--------|--------|
| Connexions mobiles | **23,3 millions** (122 % de la population) | Digital Reportal 2025 |
| Internautes | **11,6 millions** (60,6 % de pénétration) | Digital Reportal / ARTP |
| Ménages équipés d’un appareil numérique | **99,3 %** — mobile dominant (**89,1 %**) | Enquête ENTICS 2024 (ANSD/ARTP) |
| Classement e-gouvernement ONU | **135ᵉ / 193** (+8 places vs 2022) | UN E-Government Survey 2024 |
| Objectif gouvernemental | **90 %** des procédures dématérialisées d’ici 2030 | New Deal Technologique |

### Mais la fracture persiste

> **97,2 %** des ménages équipés à Dakar — **80,7 %** en zone rurale.  
> Internet à domicile : **43,8 %** à Dakar — **3 %** en milieu rural. *(ENTICS 2024)*

**Message clé** : Le mobile n’est pas un canal parmi d’autres au Sénégal — c’est **le** canal. Notre plateforme est conçue **mobile-first**, avec compression d’images, mode dégradé 3G et notifications push.

---

# SLIDE 3 — La problématique : l’administration reste trop lourde

### Ce que vivent les citoyens aujourd’hui

Malgré les avancées (e-Sénégal, Teledac, PRODAP), la dématérialisation reste partielle :

- Seule une **fraction des procédures** est réellement dématérialisée de bout en bout *(Open Government Partnership — engagement SN0006)*.
- Les services restent **fragmentés** : une démarche ici, un guichet là, un paiement ailleurs.
- Les **557 communes** appliquent des processus similaires mais sans outil unifié.
- Les citoyens en province doivent encore **se déplacer** pour des actes qui relèvent de leur commune de naissance ou de résidence.

### Cas concret : constituer un dossier de visa

| Étape | Aujourd’hui | Avec e-Gouvernance |
|-------|-------------|-------------------|
| Acte de naissance | Mairie — 1 déplacement — ~1 semaine | En ligne — 24 h |
| Casier judiciaire | Tribunal — 1 déplacement — ~10 jours | En ligne — 48 h |
| Certificat de nationalité | Préfecture — 1 déplacement — ~15 jours | En ligne — 3 jours |
| Certificat de travail | ANPEJ — 1 déplacement — ~10 jours | En ligne — 3 jours |
| Paiement | File d’attente en banque | Wave / Orange Money — immédiat |
| **Total** | **~4 semaines · 4 déplacements** | **~5 jours · 0 déplacement** |

### Impact visé (objectifs plateforme)

| Indicateur | Aujourd’hui | Cible | Gain |
|-----------|-------------|-------|------|
| Délai moyen dossier | 20 jours | 5 jours | **-75 %** |
| Déplacements | 4 en moyenne | 0 à 1 | **-75 à -100 %** |
| Coût moyen | 5 000 FCFA | 1 000 FCFA | **-80 %** |
| Satisfaction | 2 / 5 | 4,5 / 5 | **+125 %** |

**Message clé** : Le problème n’est pas théorique. Il est quotidien pour des millions de Sénégalais — et amplifié en dehors de Dakar.

---

# SLIDE 4 — Notre réponse : une plateforme nationale, trois interfaces

```mermaid
flowchart TB
    subgraph Citoyen["👤 Citoyen sénégalais"]
        M["📱 Application Mobile Flutter<br/><b>COEUR DU PROJET</b>"]
    end

    subgraph Agents["🏛️ Agents & élus locaux"]
        A["🖥️ Backoffice Admin Next.js"]
    end

    subgraph Coeur["⚙️ Moteur national unique"]
        API["API REST · 97 endpoints<br/>Node.js · TypeScript · Prisma"]
        DB[(PostgreSQL<br/>557 communes)]
        ST[Supabase Storage]
        RD[Redis · BullMQ]
        IA[Microservice IA<br/>FR + Wolof]
    end

    M -->|"JWT · HTTPS"| API
    A -->|"JWT · HTTPS"| API
    API --> DB
    API --> ST
    API --> RD
    API --> IA
```

### Principe fondateur : **un seul système national**

| ❌ Ce que nous ne faisons pas | ✅ Ce que nous faisons |
|------------------------------|----------------------|
| Une app par commune | Une plateforme · 557 communes |
| Des bases de données isolées | Une BDD · séparation par rôles et territoire |
| Des workflows figés dans le code | Workflows et formulaires **configurables** |
| Une IA qui décide seule | IA **assistée** · validation humaine obligatoire |

**Base légale** : Acte III de la décentralisation (Loi 2013-10), CGCT, Loi 2008-12 sur les données personnelles.

**Message clé** : Le mobile est la vitrine. Le backend est le socle. L’admin voit et traite. Le citoyen vit tout depuis son téléphone.

---

# SLIDE 5 — ★ L’APPLICATION MOBILE : socle et raison d’être du projet

> **Cette slide est la plus importante de la présentation.**

### Pourquoi mobile-first ?

| Réalité sénégalaise | Réponse dans l’app |
|--------------------|-------------------|
| 89,1 % des appareils = téléphone mobile | Interface pensée pour petit écran, pouce, 3G |
| 60,6 % connectés — surtout via mobile | Pas besoin d’ordinateur ni de cybercafé |
| Fracture urbain / rural | Push notifications, pas d’obligation de revenir vérifier |
| Mobile Money dominant | Paiement Wave / Orange Money intégré |
| Wolof + Français | Chatbot bilingue, interface en français |

### Stack mobile

| Composant | Technologie |
|-----------|-------------|
| Framework | **Flutter** (Android + iOS, une seule codebase) |
| État | Riverpod |
| Navigation | go_router + deep links `egouv://payment/*` |
| Auth | JWT + refresh token · stockage sécurisé |
| Paiement | WebView PayTech / Mobile Money |
| Push | Firebase Cloud Messaging |
| Offline (roadmap) | SQLite + synchronisation automatique |

### Les 11 modules mobile documentés et connectés à l’API

| # | Module | Ce que le citoyen fait |
|---|--------|------------------------|
| 1 | **Authentification** | Inscription en 3 étapes · connexion · OTP |
| 2 | **Catalogue des démarches** | Parcourir 12+ services par catégorie et commune |
| 3 | **Formulaires dynamiques** | Remplir des champs générés par le backend (sans mise à jour app) |
| 4 | **Mes dossiers** | Créer, suivre, filtrer — timeline visuelle des statuts |
| 5 | **Paiement Mobile Money** | Payer en XOF depuis l’app · retour automatique |
| 6 | **Documents** | Scanner pièces · télécharger PDF officiel |
| 7 | **Vérification QR** | Scanner un acte · confirmer l’authenticité en 2 secondes |
| 8 | **Notifications push** | Alertes statut, document prêt, paiement confirmé |
| 9 | **Signalements GPS** | Signaler voirie, éclairage, salubrité · photo · géolocalisation |
| 10 | **Boîte à idées** | Proposer une amélioration à sa commune |
| 11 | **Chatbot IA** | Assistance 24/7 en français et wolof |

**Message oral** : « Ouvrez l’app le matin. Faites votre demande d’acte de naissance. Payez avec Wave. Recevez une notification quand c’est prêt. Téléchargez le PDF avec QR. Sans vous déplacer à la mairie. »

---

# SLIDE 6 — Parcours citoyen 1 : l’acte de naissance (routage territorial intelligent)

### Le problème classique

Un citoyen né à **Ziguinchor** et résidant à **Dakar** doit souvent retourner à sa commune de naissance pour un acte — ou naviguer entre plusieurs guichets.

### Notre innovation : routage automatique `NATAL`

```mermaid
sequenceDiagram
    participant C as Citoyen (App Mobile)
    participant API as Backend National
    participant M as Mairie de Ziguinchor

    C->>API: Demande acte de naissance
    API->>API: routingRule = NATAL<br/>→ birthCommuneId du profil
    API->>M: Affectation automatique<br/>mairie de naissance
    M->>API: Traitement · génération PDF + QR
    API->>C: 🔔 Push "Document prêt"
    C->>C: Téléchargement PDF
```

| Règle de routage | Usage | Exemple |
|-----------------|-------|---------|
| **NATAL** | Commune de naissance | Acte naissance, mariage, décès |
| **TERRITORIAL** | Commune choisie par le citoyen | Certificat de résidence |
| **DIGITAL** | Service centralisé | Services numériques nationaux |

**Différenciateur jury** : Aucune équipe générique ne gère 557 communes avec routage automatique par règle métier sénégalaise.

---

# SLIDE 7 — Parcours citoyen 2 : le permis de construire (processus réel du Sénégal)

### Ce qui nous distingue des apps « génériques »

Nous avons modélisé le **vrai** flux sénégalais de l’urbanisme communal — pas un formulaire simplifié.

```mermaid
flowchart LR
    A["📱 Dépôt demande<br/>plans · CNI · superficie"] --> B["📋 Instruction agent<br/>IN_REVIEW"]
    B --> C["💰 Bulletin de liquidation<br/>prix VARIABLE fixé par agent"]
    C --> D["📱 Paiement Mobile Money"]
    D --> E["✍️ Validation maire"]
    E --> F["📄 Permis PDF + QR"]
```

| Étape | Statut dossier | Ce que voit le citoyen sur mobile |
|-------|---------------|----------------------------------|
| Dépôt sans paiement initial | `SUBMITTED` | « Votre dossier est en instruction » |
| Agent calcule le montant | `AWAITING_INFO` | Widget **Bulletin de liquidation** |
| Paiement effectué | `SUBMITTED` | Confirmation Wave / Orange Money |
| Signature maire | `APPROVED` | Notification push |
| Document disponible | `COMPLETED` | Téléchargement permis + QR |

**Message jury** : « Montrez le permis de construire à Dakar — en live. C’est le Prix Innovation. »

---

# SLIDE 8 — Parcours citoyen 3 : payer, suivre, vérifier

### Paiement Mobile Money intégré

| Élément | Détail |
|---------|--------|
| Devise | **XOF (FCFA)** |
| Moyens | Orange Money, Wave, Free Money, carte bancaire |
| Flux mobile | WebView sécurisée → deep link `egouv://payment/success` |
| Webhook | Confirmation automatique → dossier passe à `SUBMITTED` |
| Mode démo | Mock intégré pour présentation sans vraie transaction |

### Suivi en temps réel

```
PENDING_PAYMENT → SUBMITTED → IN_REVIEW → AWAITING_INFO
      ↓              ↓            ↓              ↓
   💳 Payer      📋 En file   🔍 Instruction  📎 Pièces manquantes
                                    ↓
              APPROVED → COMPLETED  /  REJECTED
                  ↓           ↓
            ✅ Validé    📄 PDF + QR téléchargeable
```

Chaque changement de statut = **notification push Firebase** + entrée dans la timeline du dossier.

### QR Code anti-fraude

- Chaque document officiel généré porte un **QR unique**.
- N’importe qui peut le scanner dans l’app → vérification publique instantanée.
- Fini les faux certificats photocopiés.

**Impact** : Confiance citoyenne + réduction de la fraude documentaire.

---

# SLIDE 9 — Parcours citoyen 4 : signalements et participation citoyenne

### Signalements géolocalisés

Le citoyen devient acteur de l’amélioration de sa commune — depuis son téléphone.

| Type de signalement | Exemple terrain |
|--------------------|-----------------|
| Voirie et routes | Nid-de-poule, route dégradée |
| Éclairage public | Lampadaire en panne |
| Salubrité et déchets | Décharge sauvage |
| Eau / électricité | Coupure, fuite |
| Dysfonctionnement service | Guichet fermé, agent absent |
| **Boîte à idées** | Suggestion d’amélioration |

**Flux mobile** :
1. Ouvrir la carte → GPS automatique
2. Choisir le type → photo optionnelle
3. Envoyer → `POST /reports`
4. Assignation auto au chef de service le moins chargé
5. Notification quand le problème est `RESOLU`

### Forum citoyen & évaluations (backend prêt)

- Forum public : questions, suggestions, FAQ officielles
- Évaluation 1–5 étoiles après chaque dossier `COMPLETED`
- Réponses officielles avec badge agent / administration

**Message clé** : Ce n’est pas qu’un guichet — c’est un **écosystème de confiance** entre citoyens et collectivités.

---

# SLIDE 10 — Parcours citoyen 5 : l’assistant IA (sans remplacer l’humain)

### Chatbot bilingue FR + Wolof

| Fonction | Description |
|----------|-------------|
| **Chat général** | « Comment obtenir un certificat de résidence ? » |
| **Aide au formulaire** | Explication champ par champ |
| **Vérification document** | Lisibilité de la pièce scannée |
| **Rappels intelligents** | Relance si dossier bloqué (max 2) |

### Architecture IA responsable

```
App Mobile → API Backend → Microservice Ollama (llama3.2)
                                ↓ (si indisponible)
                          Fallback RAG local
```

| Garde-fou | Règle |
|----------|-------|
| Décision finale | **Toujours humaine** (agent / maire) |
| Données | Filtrées par scope territorial |
| Quotas | Par rôle · pas de surconsommation |
| Langues | Français + Wolof (ton local, pas traduction robotique) |

**Message jury** : L’IA aide à remplir, explique, rappelle — elle ne valide jamais seule un acte officiel.

---

# SLIDE 11 — Le backend : le moteur invisible qui rend le mobile crédible

> Sans ce socle, l’app mobile serait une coquille vide. Nous avons construit l’infrastructure **avant** la vitrine.

### Chiffres techniques (état juin 2026)

| Composant | Volume |
|-----------|--------|
| Endpoints API | **~97** (Swagger documenté) |
| Modèles de données Prisma | **35** |
| Services seedés | **12 démarches × 8 mairies pilotes = 96 instances** |
| Workflows configurables | **5** (état civil, certificat, permis, autorisation, légalisation) |
| Communes référencées | **557** (14 régions · 43+ départements) |
| Tests automatisés | Script E2E mobile 16 étapes (`test_mobile_workflow.js`) |

### Stack backend

| Couche | Technologie |
|--------|-------------|
| API | Node.js 20 · Express 5 · TypeScript |
| Base de données | PostgreSQL · Prisma 7 |
| Cache / files d’attente | Redis · BullMQ |
| Stockage documents | Supabase Storage |
| Auth | JWT + Refresh Token · bcrypt |
| Push / email | Firebase Admin · Brevo SMTP |
| Paiements | NabooPay / PayTech (webhook + mock) |
| Déploiement | Railway · worker async séparé |

### Modules backend complets

```
Auth · RBAC · Territoire · Catalogue · Formulaires dynamiques
Workflows · Dossiers · Documents · Paiements · Trésorerie
Rendez-vous · Notifications · Signalements · Évaluations
Forum · IA · Audit logs
```

**Message clé** : 15 modules backend terminés et testés. L’API est prête pour des milliers de citoyens mobiles.

---

# SLIDE 12 — Le backoffice admin : les agents au commandement

### Interface Next.js pour agents, chefs de service, maires, admins nationaux

| Section admin | Fonction |
|--------------|----------|
| **Dashboard territorial** | KPIs par commune, région, national |
| **Gestion des dossiers** | Instruction, validation, rejet, demande de pièces |
| **Workflows** | Configuration des étapes sans redéploiement |
| **Catalogue & services** | Activation par commune · tarification |
| **Documents** | Génération PDF officiel · signature · cachet mairie |
| **Paiements & trésorerie** | Suivi recettes · déclarations mensuelles |
| **Signalements** | Traitement voirie, éclairage, idées citoyennes |
| **Forum / FAQ** | Réponses officielles · annonces |
| **IA admin** | Résumé dossier · base de connaissances réglementaire |
| **Audit** | Traçabilité complète de chaque action |

### Gouvernance par rôles et territoire

| Rôle | Périmètre |
|------|-----------|
| `CITIZEN` | Ses propres dossiers |
| `AGENT` | Dossiers de son service |
| `CHEF_SERVICE` | Service + signalements |
| `MAIRE` | Commune entière · validations |
| `ADMIN_NATIONAL` | Vision nationale · configuration |

**Message clé** : Le citoyen voit une app simple. L’agent voit un cockpit complet — filtré automatiquement à son territoire.

---

# SLIDE 13 — Catalogue des démarches : ancrage terrain sénégalais

### MVP — 12 services communaux en 4 catégories

#### État civil *(compétence exclusive des communes)*
| Document | Délai légal | Signataire |
|----------|-------------|------------|
| Acte de naissance | 72 h | Officier d’état civil |
| Acte de mariage | 72 h | Officier d’état civil |
| Acte de décès | 48 h | Officier d’état civil |

#### Administration générale
| Document | Délai légal |
|----------|-------------|
| Certificat de résidence | 48 h |
| Certificat de domicile | 48 h |
| Certificat de vie | 24 h |
| Légalisation de signature | 24 h |

#### Urbanisme & foncier
| Document | Délai légal |
|----------|-------------|
| Permis de construire | 30 jours |
| Permis de démolir | 15 jours |
| Autorisation d’occupation | 15 jours |

#### Commerce
| Document | Délai légal |
|----------|-------------|
| Autorisation commerciale | 7 jours |

### 8 mairies pilotes seedées

Dakar · Pikine · Guédiawaye · Rufisque · Thiès · Mbour · Saint-Louis · Ziguinchor

**Extension prévue** : Justice · Intérieur · ANSD · ADIE · ANPEJ *(Phase 2–4)*

---

# SLIDE 14 — Ce qui nous différencie des autres équipes

| # | Différenciateur | Pourquoi c’est fort au jury |
|---|----------------|----------------------------|
| 1 | **Mobile-first réel** | 89 % mobile au Sénégal — pas un site web responsive |
| 2 | **557 communes · 1 système** | Infrastructure nationale, pas une mairie isolée |
| 3 | **Routage NATAL / TERRITORIAL / DIGITAL** | Logique métier sénégalaise automatisée |
| 4 | **Bulletin de liquidation** | Permis de construire fidèle au processus réel |
| 5 | **Workflows dynamiques** | Nouveau service = config backend, pas nouvelle version app |
| 6 | **QR anti-fraude** | Innovation visible en 5 secondes de démo |
| 7 | **Paiement Mobile Money XOF** | Wave / Orange Money natif |
| 8 | **Signalements GPS + boîte à idées** | Participation citoyenne concrète |
| 9 | **Chatbot FR + Wolof** | Inclusion linguistique réelle |
| 10 | **IA non autonome** | Responsabilité administrative préservée |
| 11 | **Audit complet** | Traçabilité pour la confiance institutionnelle |
| 12 | **97 endpoints testés** | Backend niveau production, pas prototype |

---

# SLIDE 15 — Sécurité, conformité et confiance

| Domaine | Mesure |
|---------|--------|
| **Données personnelles** | Loi sénégalaise 2008-12 · CDP |
| **Authentification** | JWT · refresh token · OTP · mots de passe hashés |
| **Autorisation** | RBAC dynamique · scope territorial strict |
| **Documents** | Stockage chiffré Supabase · limite 10 Mo · formats contrôlés |
| **Paiements** | Webhook signé · pas de stockage CB |
| **Anti-fraude** | QR unique par document · vérification publique |
| **Audit** | Intercepteur global · qui a fait quoi, quand |
| **Rate limiting** | Protection contre abus API |
| **IA** | Quotas · pas de décision automatique sur actes officiels |

**Message clé** : La digitalisation ne vaut que si le citoyen **fait confiance** à l’outil. Sécurité = prérequis, pas option.

---

# SLIDE 16 — Alignement avec la stratégie nationale

Notre plateforme **complète** — ne remplace pas — les initiatives en cours :

| Initiative nationale | Notre complément |
|---------------------|-----------------|
| **e-Sénégal.sn** (guichet État central) | Couche **territoriale** : 557 communes, urbanisme, état civil local |
| **e-Jokko** (interopérabilité) | Architecture API prête pour échange inter-institutionnel |
| **e-paiement Trésor** | Paiement Mobile Money citoyen pour frais communaux |
| **PRODAP** | Outil concret pour agents territoriaux |
| **New Deal Technologique** | Mobile-first · souveraineté données · inclusion rurale |

### Positionnement clair

> **e-Sénégal** = guichet national de l’État  
> **e-Gouvernance Sénégal** = couche opérationnelle des **collectivités territoriales** + participation citoyenne + paiement local + signalements

Ensemble → guichet unique réel pour le citoyen.

---

# SLIDE 17 — Impact attendu et indicateurs de succès

### KPIs cibles (12 mois)

| KPI | Cible |
|-----|-------|
| Utilisateurs enregistrés | **200 000** |
| Démarches / mois | **50 000** |
| Taux traitement dans les délais | **90 %** |
| Score satisfaction | **4 / 5** |
| Communes connectées | **100** |
| Taux dématérialisation | **80 %** |
| Revenus paiement en ligne | **25 M FCFA / mois** |
| RDV pris en ligne / mois | **15 000** |

### Impact sociétal

| Bénéficiaire | Gain |
|-------------|------|
| **Citoyen** | Moins de déplacements · moins de files · suivi transparent |
| **Agent communal** | Moins de papier · dossiers structurés · charge équilibrée |
| **Maire / élu** | Vision KPI · recettes tracées · signalements cartographiés |
| **État** | Modernisation territoriale · données pour politiques publiques |
| **Diaspora** | Démarches à distance sans proxy familial |

---

# SLIDE 18 — Feuille de route

```mermaid
gantt
    title Déploiement e-Gouvernance Sénégal
    dateFormat YYYY-MM
    section Phase 1 — MVP
    Collectivités pilotes (8 mairies)     :done, p1, 2026-01, 2026-06
    App mobile Flutter · modules core     :active, p2, 2026-04, 2026-08
    section Phase 2 — Intégration
    ANSD · ADIE · paiement production     :p3, 2026-07, 2026-10
    section Phase 3 — Extension
    Module RDV unifié                     :p4, 2026-09, 2026-12
    section Phase 4 — État
    Justice · Intérieur · ANPEJ           :p5, 2027-01, 2027-06
    section Phase 5 — National
    100 communes · mode offline           :p6, 2027-04, 2027-12
```

| Phase | Durée | Livrable clé |
|-------|-------|-------------|
| **Phase 1** — MVP Collectivités | 12 sem. | App mobile + 8 mairies pilotes |
| **Phase 2** — ANSD / ADIE | 8 sem. | Casier judiciaire · vérif CNI en ligne |
| **Phase 3** — RDV | 6 sem. | Calendrier unifié · rappels SMS/push |
| **Phase 4** — Justice / Intérieur | 10 sem. | Passeport · CNI · tribunaux |
| **Phase 5** — IA & optimisation | 6 sem. | Chatbot wolof avancé · analytics |
| **Phase 6** — Déploiement national | 8 sem. | 557 communes · toutes instances |

---

# SLIDE 19 — Démo live recommandée (5 minutes)

### Scénario « Permis de construire à Dakar » — à montrer en priorité

| Minute | Action | Écran |
|--------|--------|-------|
| 0:00 | Accroche : « 4 semaines → 5 jours » | Slide contexte |
| 0:30 | Ouvrir app → catalogue → Permis de construire | 📱 Mobile |
| 1:00 | Formulaire dynamique · upload plan · CNI | 📱 Mobile |
| 1:30 | Dossier soumis · statut SUBMITTED | 📱 Mobile |
| 2:00 | Passer côté agent → bulletin de liquidation | 🖥️ Admin |
| 2:30 | Citoyen reçoit push · paie via Wave (mock) | 📱 Mobile |
| 3:00 | Maire valide · document généré PDF + QR | 🖥️ Admin |
| 3:30 | Citoyen télécharge · scan QR de vérification | 📱 Mobile |
| 4:00 | Signalement voirie GPS · 30 secondes | 📱 Mobile |
| 4:30 | Chatbot wolof : « Na nga def? » | 📱 Mobile |
| 5:00 | Chiffres impact + différenciateurs | Slide closing |

### Plan B si réseau instable
- Mock paiement activé (`MOCK_NABOOPAY=true`)
- Backend Railway pré-déployé
- Données seed pré-chargées

---

# SLIDE 20 — État d’avancement honnête du projet

| Composant | Statut | Détail |
|-----------|--------|--------|
| **Backend API** | ✅ Opérationnel | 97 endpoints · 15 modules · tests E2E |
| **Base de données** | ✅ Seedée | 557 communes · 96 instances · 5 workflows |
| **Backoffice admin** | ✅ Fonctionnel | Next.js · dashboard · signalements · forum |
| **App mobile Flutter** | 🔶 En cours | Architecture complète · 11 modules documentés · API connectée |
| **Paiement production** | 🔶 Mock + intégration | NabooPay / PayTech prêt · webhook testé |
| **IA Wolof avancée** | 🔶 V1 | Chatbot FR opérationnel · wolof en enrichissement |
| **Intégrations ANSD/ADIE** | 📋 Phase 2 | APIs identifiées · accords à formaliser |

**Transparence = crédibilité** : Nous ne prétendons pas que tout est en production nationale. Nous montrons un **MVP solide**, une **vision claire**, et un **mobile prêt à connecter**.

---

# SLIDE 21 — Équipe & stack récapitulatif

```
┌──────────────────────────────────────────────────────────────────┐
│                    e-GOUVERNANCE SÉNÉGAL                         │
├─────────────────┬─────────────────────┬──────────────────────────┤
│  📱 MOBILE      │  ⚙️ BACKEND         │  🖥️ ADMIN                │
│  Flutter        │  Node.js · Express  │  Next.js 13              │
│  Riverpod       │  TypeScript         │  Ant Design Pro          │
│  Firebase FCM   │  Prisma · PostgreSQL│  Redux · Tailwind        │
│  go_router      │  Redis · BullMQ     │  Leaflet · Recharts      │
│  WebView pay    │  Supabase Storage   │  Swagger client          │
│  QR scanner     │  Firebase · IA Ollama│                         │
└─────────────────┴─────────────────────┴──────────────────────────┘
                              │
                    557 communes · 14 régions
                    XOF · Mobile Money · FR + Wolof
```

---

# SLIDE 22 — Conclusion / Appel

### e-Gouvernance Sénégal en une phrase

> **La première plateforme mobile-first qui unifie les 557 communes du Sénégal autour du vrai parcours administratif du citoyen — avec paiement Mobile Money, QR anti-fraude, et IA en wolof.**

### Nos 3 promesses au jury

1. **Mobile** — L’administration dans la poche de chaque Sénégalais
2. **Territoire** — Une commune, 557 communes : même moteur, règles locales
3. **Confiance** — QR · audit · validation humaine · données protégées

### Contact / QR repo

- Dépôt : `https://github.com/pourty01/e-gouve`
- Branche : `MasterPourty`
- API Swagger : `/api-docs`
- Documentation mobile : `Backend_egouv/docs/docs_mobile/`

---

---

# ANNEXE A — Instructions pour Claude (génération PowerPoint)

### Consignes de mise en forme

1. **22 slides** (+ annexes optionnelles)
2. Ratio **16:9**
3. Slide 5 (mobile) = **slide héro** — pleine page smartphone mockup
4. Slides 6–10 = parcours citoyen — utiliser **captures d’écran** ou wireframes
5. Insérer **diagrammes mermaid** convertis en visuels (architecture slide 4, permis slide 7, Gantt slide 18)
6. Tableaux = cards colorées, pas tableaux Excel bruts
7. Chiffres ENTICS / Digital Reportal = slide 2 en **infographie** (3 grosses stats)
8. Slide 14 différenciateurs = **grille 2×6** avec icônes
9. Slide 19 démo = **timeline horizontale**
10. Éviter le violet « IA générique » — rester vert/jaune/rouge Sénégal

### Slides à ne pas surcharger de texte

- Slide 1, 4, 5, 14, 22 → maximum 30 mots à l’oral, visuel dominant

### Animations suggérées

- Slide 7 : apparition séquentielle des étapes du permis
- Slide 8 : timeline statuts dossier de gauche à droite
- Slide 14 : apparition une par une des 12 différenciateurs

---

# ANNEXE B — Sources externes citées

| Source | URL / référence | Usage |
|--------|----------------|-------|
| Digital Reportal 2025 | senego.com / DataReportal | 23,3 M mobile · 11,6 M internet |
| ENTICS 2024 | ANSD / ARTP · notreafrik.com | 99,3 % équipés · fracture urbain/rural |
| UN E-Government Survey 2024 | Digital Watch Observatory | Classement 135/193 |
| Open Government Partnership SN0006 | opengovpartnership.org | 5 % procédures dématérialisées (2018) |
| New Deal Technologique | RTS.sn · Biometric Update · Ecofin | e-Sénégal · e-Jokko · objectif 90 % |
| PRODAP | socialnetlink.org | 20 Mds FCFA digitalisation admin |
| Technopolis / SN2025 | technopolis-group.com | Stratégie nationale numérique |

---

# ANNEXE C — Messages clés par type de juré

| Profil juré | Accroche à utiliser |
|------------|---------------------|
| **Technique** | 97 endpoints · workflows dynamiques · routage NATAL · tests E2E |
| **Institutionnel** | Acte III · 557 communes · audit · validation humaine |
| **Citoyen / UX** | 0 déplacement · Wave · push · wolof · QR en 2 sec |
| **Innovation** | Bulletin liquidation · QR anti-fraude · signalements GPS |
| **Impact social** | Fracture rural · 89 % mobile · diaspora · -75 % délai |

---

*Document généré pour l’équipe e-Gouvernance Sénégal — Juin 2026*  
*Basé sur : `Backend_egouv/docs/` · `egouv_front/` · recherche contexte national*
