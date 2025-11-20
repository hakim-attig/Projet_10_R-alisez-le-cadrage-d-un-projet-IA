# 📱 Projet Application Mobile IA - Fashion-Insta

Projet de cadrage d'un projet d'intelligence artificielle dans le cadre du **Master 2 Data Science**.

---

## 🎯 Contexte

**Entreprise fictive :** Fashion-Insta  
**Objectif :** Conception et cadrage d'une application mobile de recommandation vestimentaire basée sur l'analyse de photos par intelligence artificielle.

**Date :** Novembre 2025  
**Formation :** Master 2 Data Science  
**Type :** Dernier projet du parcours (cadrage projet IA)

---

## 📊 Vue d'Ensemble du Projet

### L'Application
Application mobile permettant aux utilisateurs de :
- 📸 Prendre des photos de leurs vêtements favoris
- 🤖 Recevoir des recommandations d'articles similaires via Computer Vision et Machine Learning
- 👗 Visualiser les articles recommandés avec essayage virtuel

### Chiffres Clés
- **💰 Investissement initial :** 268 471 €
- **📈 ROI positif :** Dès fin Année 1 (+628 000 €)
- **⏱️ Durée projet :** 5 mois (10 sprints de 2 semaines)
- **👥 Équipe :** 8 personnes (méthodologie Scrum)
- **🤖 Focus IA :** 60% du projet (12 User Stories IA sur 20)

---

## 📁 Structure du Projet
```
fashion-insta-projet/
├── README.md                                      ← Ce fichier
└── livrables/
    ├── Nom_Prenom_1_backlog_112025.xlsx          ← Backlog User Stories
    ├── Nom_Prenom_2_tableur_112025.xlsx          ← Dimensionnement, CNIL, Risques
    └── Nom_Prenom_3_presentation_112025.pptx     ← Présentation COMEX
```

---

## 📋 Détail des Livrables

### 1️⃣ Backlog (Excel)

**Contenu :**
- **20 User Stories** dont 12 orientées IA
- Priorisation **MoSCoW** (Must/Should/Could/Won't)
- Estimation de complexité (Story Points)
- Identification du **MVP** (11 User Stories essentielles)

**User Stories IA principales :**
- **US06** : Analyse automatique des vêtements (Computer Vision)
- **US07** : Recommandation basée sur garde-robe personnelle (Machine Learning)
- **US08** : Essayage virtuel (feature phare différenciante)
- **US12** : Recommandation basée sur tendances mode
- **US17** : Pipeline MLOps avec réentraînement automatique mensuel
- **US18** : Monitoring temps réel de la qualité des prédictions
- **US19** : Modération automatique de contenus
- **US20** : A/B testing pour optimisation continue

**Méthodologie :** Agile Scrum avec sprints de 2 semaines

---

### 2️⃣ Tableur de Dimensionnement (Excel - 3 onglets)

#### 📊 Onglet 1 : Dimensionnement & Rentabilité

**Chiffrage détaillé :**
- Charge totale : **312 jours** répartis sur 20 User Stories
- Répartition par profil : Product Owner, Scrum Master, Développeurs Mobile/Backend, Data Scientists, Computer Vision Engineer, DevOps, UX/UI Designer
- Coût développement : **216 471 €**

**Infrastructure Azure :**
- Coûts initiaux (one-shot) : **52 000 €** (dev/test, formation, audits)
- Coûts récurrents Année 1 : **44 300 €/an** (production, scaling)

**Analyse de Rentabilité sur 5 ans :**

| Année | Investissement | CA Additionnel | Résultat Cumulé |
|-------|---------------|----------------|-----------------|
| 0 | 268 471 € | 0 € | -268 471 € |
| 1 | 123 771 € | 1 020 000 € | **+628 000 €** ✅ |
| 2 | 150 671 € | 2 040 000 € | +2 517 000 € |
| 3 | 189 171 € | 3 672 000 € | +6 000 000 € |
| 4 | 224 471 € | 5 508 000 € | +11 283 000 € |
| 5 | 259 471 € | 7 140 000 € | **+18 164 000 €** |

**Points clés :**
- 🎯 **Point mort :** Moins de 4 mois d'exploitation
- 📈 **ROI 5 ans :** 6 766%
- ✅ **Rentabilité immédiate** dès fin Année 1

---

#### 📜 Onglet 2 : Registre des Traitements CNIL

**Conformité RGPD :**

**Traitement #1 : Analyse de photos et recommandation IA**
- **Finalité :** Analyser vêtements via Computer Vision, recommander articles similaires
- **Données sensibles :** Photos avec visages (données biométriques - Article 9 RGPD)
- **Base légale :** Consentement explicite (opt-in obligatoire)
- **Conservation :** Maximum 3 ans après dernière activité
- **Sécurité :** Chiffrement AES-256, MFA, accès tracés

**Traitement #2 : Recommandation basée préférences et tendances**
- **Finalité :** Recommandations personnalisées selon styles, marques, tendances
- **Données :** Préférences utilisateur, historique navigation/achats, feedback
- **Conservation :** 2 ans glissants
- **Anonymisation :** Après 6 mois

**Gouvernance :**
- DPO (Délégué à la Protection des Données) dédié
- Purge automatique mensuelle des données expirées
- Droit à l'effacement sous 48h

---

#### ⚠️ Onglet 3 : Analyse des Risques

**Méthodologie :** Spectre 7D (7 dimensions : Données, Développement, Déploiement, Durabilité, Décision, Discernement, Droits)

**15 risques identifiés et évalués :**

**Top 5 Risques Critiques :**

| # | Risque | Criticité | Impact | Mitigation | Budget |
|---|--------|-----------|--------|------------|--------|
| 1 | **Biais algorithmique discriminatoire** | 🔴 9/9 | Bad buzz, perte 30% marché | Audit datasets, métriques fairness, comité éthique IA | 50K€/an |
| 2 | **Compétences Computer Vision manquantes** | 🟠 6/9 | US08 abandonnée, retard 1-2 sprints | Binômage, backup freelances pré-qualifiés | 30K€ |
| 3 | **Fuite de données (photos utilisateurs)** | 🟠 6/9 | Amende CNIL 10-20M€, crise réputationnelle | Chiffrement, MFA, pentest semestriel, bug bounty | 50K€/an |
| 4 | **Model drift (dégradation IA)** | 🟠 6/9 | Précision chute 85%→60%, churn +25% | Pipeline MLOps, réentraînement mensuel auto | 18K€/an |
| 5 | **Retard livraison MVP** | 🟠 6/9 | +6 semaines, +40K€ surcoût | Buffer 20%, Sprint 0, daily scrum rigoureux | Plan B |

**Autres risques :** Non-conformité RGPD, obsolescence techno, dépassement budget Azure, absence roadmap innovation, défaillance monitoring, coûts MLOps explosifs, non-déterminisme IA, demandes RGPD ingérables, accès non autorisé employés, manque explicabilité IA.

**Budget total mitigation risques :** 68 000 €/an récurrent

---

### 3️⃣ Présentation PowerPoint (COMEX)

**Format :** 28 slides - 20 minutes de présentation

**Structure :**
1. **Objectifs & Gains** (3 min) : Business case, ROI, fonctionnalités IA clés
2. **Ressources** (5 min) : Équipe 8 personnes, stack Azure, budget 268K€
3. **Méthodologie Agile SCRUM** (3 min) : Pourquoi Scrum, cérémonies, burndown chart
4. **Planning & Suivi** (3 min) : 10 sprints, roadmap, outils de suivi
5. **RGPD & Éthique** (3 min) : Registre CNIL, obligations légales, prévention biais
6. **Gestion des Risques** (3 min) : Top 5 risques + plans mitigation
7. **Recommandation** (1 min) : Go/No-Go décision COMEX

**Audience :** Comité Exécutif (COMEX) Fashion-Insta

---

## 🤖 Stack Technique

### Technologies
- **Mobile :** React Native (cross-platform iOS/Android)
- **Backend :** Azure App Service, Azure Functions (.NET/Node.js)
- **IA/ML :** Azure Computer Vision API, Azure Custom Vision, Azure Machine Learning
- **Database :** Azure SQL Database
- **Storage :** Azure Blob Storage (photos chiffrées AES-256)
- **MLOps :** Azure ML Pipelines (réentraînement automatique)
- **Monitoring :** Azure Application Insights, Grafana

### Architecture
- **Chiffrement :** AES-256 (repos) + TLS 1.3 (transit)
- **Authentification :** Azure AD B2C avec MFA
- **Hébergement :** Datacenters Azure Europe (RGPD compliant)
- **Scalabilité :** Auto-scaling selon charge

---

## 📅 Planning Projet

### Roadmap (10 sprints × 2 semaines = 5 mois)

**Sprint 0 (S1-2) :** Setup infrastructure Azure, CI/CD, architecture

**Sprints 1-3 (S3-8) : MVP** ⭐
- Authentification, galerie photos
- Analyse IA vêtements (US06)
- Recommandation basique (US07)
- Panier & paiement
- RGPD, MLOps, monitoring
- **📦 Livrable :** MVP pour beta-testeurs

**Sprints 4-7 (S9-16) : Features avancées**
- Essayage virtuel (US08) ⭐
- Recommandation tendances (US12)
- Détection contexte, modération
- **📦 Livrable :** Version 1.0 complète

**Sprints 8-9 (S17-20) : Optimisation**
- Personnalisation couleur/style
- A/B testing, optimisations performance
- **📦 Livrable :** Version 1.1 optimisée

**Sprint 10 (S21-22) : Lancement**
- Tests finaux, documentation
- Formation support, campagne marketing
- **🚀 Livrable :** Lancement public App Stores

---

## 👥 Équipe Projet

**Méthodologie :** Scrum (8 personnes)

| Rôle | Nombre | Responsabilités |
|------|--------|----------------|
| Product Owner | 1 | Vision produit, priorisation backlog (Alicia - VP Product) |
| Scrum Master | 1 | Animation cérémonies, résolution blocages |
| Développeur Mobile | 2 | Application React Native (iOS + Android) |
| Développeur Backend | 1 | APIs, microservices Azure |
| Data Scientist | 1 | Algorithmes ML, recommandation |
| Computer Vision Engineer | 1 | Analyse images, essayage virtuel |
| DevOps | 1 | Infrastructure Azure, CI/CD |
| UX/UI Designer | 1 | Interfaces, expérience utilisateur |

**Capacité par sprint :** 64 jours effectifs (80j théoriques -20% réunions/imprévus)  
**Vélocité cible :** 30 Story Points par sprint

---

## ⚖️ Conformité & Éthique

### RGPD
- ✅ DPO (Délégué à la Protection des Données) dédié
- ✅ Consentement explicite pour données biométriques (photos)
- ✅ Durée conservation : 3 ans max + purge automatique mensuelle
- ✅ Droits utilisateurs : Accès, rectification, suppression sous 48h
- ✅ Chiffrement AES-256 + MFA obligatoire
- ✅ Registre des traitements CNIL formalisé

### Éthique IA
- **Comité éthique IA :** Réunion trimestrielle (Data Scientist + Juriste + Sociologue + Utilisateur)
- **Audit datasets :** Vérification représentativité (morphologies, âges, ethnies)
- **Métriques fairness :** Écart précision entre sous-groupes < 3%
- **Transparence :** Explications recommandations (XAI - Explainable AI)
- **Budget anti-biais :** 50 000 € Année 1, puis 15 000 €/an

---

## 💡 Points Clés à Retenir

### ✅ Forces du Projet
1. **Business case solide :** ROI positif dès Année 1, +18M€ sur 5 ans
2. **Différenciation technologique :** IA avancée (CV + ML + essayage virtuel)
3. **Time-to-market rapide :** MVP en 8 semaines grâce à Scrum
4. **Conformité intégrée :** RGPD et éthique dès la conception
5. **Risques maîtrisés :** 15 risques identifiés avec plans de mitigation budgétés

### ⚠️ Défis Principaux
1. **Biais algorithmiques :** Nécessite audit continu et comité éthique
2. **Données sensibles :** Photos = biométrie → sécurité renforcée obligatoire
3. **Compétences rares :** Computer Vision Engineers difficiles à recruter
4. **Maintenance IA :** Réentraînement mensuel essentiel (model drift)

---

## 📧 Contact

**Auteur :** [Ton Nom]  
**Email :** [ton.email@example.com]  
**LinkedIn :** [Lien vers ton profil]  
**Date :** Novembre 2025

---

## 📜 Licence & Mentions

Ce projet est réalisé dans un cadre académique (Master 2 Data Science).  
L'entreprise Fashion-Insta et le contexte sont **fictifs** à des fins pédagogiques.

---

## 🙏 Remerciements

- **Mentor évaluateur** pour la soutenance et les retours
- **OpenClassrooms / École** pour l'encadrement pédagogique
- **Claude AI (Anthropic)** pour l'assistance méthodologique

---

## 📚 Ressources & Références

### Documentation Technique
- [Azure Machine Learning](https://docs.microsoft.com/azure/machine-learning/)
- [Azure Computer Vision API](https://docs.microsoft.com/azure/cognitive-services/computer-vision/)
- [React Native Documentation](https://reactnative.dev/)

### Méthodologie Agile
- [Scrum Guide Officiel](https://scrumguides.org/)
- [User Stories - Mountain Goat Software](https://www.mountaingoatsoftware.com/agile/user-stories)
- [Estimation en Story Points](https://www.atlassian.com/agile/project-management/estimation)

### RGPD & Conformité
- [CNIL - Registre des traitements](https://www.cnil.fr/fr/RGDP-le-registre-des-activites-de-traitement)
- [RGPD - Texte officiel](https://www.cnil.fr/fr/reglement-europeen-protection-donnees)
- [Guide CNIL - Intelligence Artificielle](https://www.cnil.fr/fr/intelligence-artificielle)

### Éthique IA
- [EU AI Act](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)
- [Fairness in Machine Learning](https://fairmlbook.org/)
- [Spectre 7D - Gestion risques IA](https://www.actuia.com/)

---

**Dernière mise à jour :** Novembre 2025  
**Version :** 1.0 - Livrables finaux