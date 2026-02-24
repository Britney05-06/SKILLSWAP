# SkillSwap 🔄

**Une plateforme sociale pour échanger des compétences entre passionnés**

SkillSwap est une application web qui permet aux utilisateurs de partager leurs savoirs et d'apprendre auprès de leur communauté à travers des échanges de compétences peer-to-peer.

---

## 🎯 Aperçu du projet

Ce projet a été réalisé dans le cadre d'un exercice de conception produit complet, de la recherche utilisateur au développement d'un MVP fonctionnel.

**Objectif :** Démontrer une méthodologie professionnelle de product design en créant une application sociale répondant à un besoin utilisateur clairement identifié.

---

## 🔍 Le problème

D'après nos recherches utilisateurs (3 interviews structurées + analyse benchmark), nous avons identifié que :

- Les personnes souhaitant apprendre de nouvelles compétences se heurtent aux coûts élevés des formations
- Les plateformes d'apprentissage existantes manquent d'interaction humaine et de personnalisation
- De nombreuses personnes possèdent des compétences qu'elles aimeraient partager mais ne trouvent pas de canal approprié
- Le troc de compétences existe de manière informelle mais manque de structure et de visibilité

**Problem Statement :** Comment faciliter l'échange de compétences entre particuliers de manière simple, accessible et valorisante ?

---

## ✨ Notre solution

SkillSwap permet aux utilisateurs de :

1. **Publier des offres de compétences** qu'ils peuvent enseigner
2. **Rechercher des compétences** qu'ils souhaitent apprendre
3. **Proposer des échanges** avec d'autres membres
4. **Organiser des sessions** d'apprentissage mutuelles

### Scope du MVP

**✅ Fonctionnalités incluses :**
- Création de profil utilisateur avec compétences
- Publication d'offres de compétences
- Navigation du flux de compétences disponibles
- Système de demande d'échange simple
- Interface responsive

**❌ Explicitement exclu du MVP :**
- Système de messagerie intégré
- Calendrier de réservation
- Système de notation/avis
- Paiements ou monétisation
- Géolocalisation avancée

---

## 🚀 Installation

### Prérequis

- Node.js (version 18+)
- npm ou yarn
- [Autres dépendances selon ta stack]

### Étapes

```bash
# Cloner le repository
git clone https://github.com/[ton-username]/skillswap.git
cd skillswap

# Installer les dépendances
cd mvp
npm install

# Configurer les variables d'environnement
cp .env.example .env
# Éditer .env avec vos configurations

# Lancer le serveur de développement
npm run dev
```

L'application sera accessible sur `http://localhost:3000`

---

## 💻 Utilisation

### Pour tester le MVP :

1. **Créer un compte**
2. **Compléter son profil** avec ses compétences
3. **Publier une offre** de compétence à partager
4. **Explorer le flux** pour découvrir d'autres compétences
5. **S'essayer aux échanges**

### Parcours utilisateur principal

Le MVP démontre le flux suivant :
```
Inscription → Création profil → Publication offre → Consultation flux → Demande d'échange
```
---

## 🛠 Choix techniques

### Stack technique

**Frontend :**
- **HTML** : Structure sémantique et accessible
- **CSS** : Styling
- **JavaScript (Vanilla)** : Logique applicative sans dépendances externes

**Outils & Services :**
- **Git & GitHub** : Versioning et collaboration
- **[Service d'hébergement]** : Déploiement et CI/CD
- **Figma** : Design et prototypage
---

Chaque dossier dans `/docs/` contient un README.md expliquant son contenu et les décisions prises.

---

## 🎨 Prototype et Design

### Accéder au prototype

🔗 **https://www.figma.com/proto/UbYFHswHJvN0s3Qg5JG2W8/SkillSwap---Wireframes---Mockups?node-id=154-52&starting-point-node-id=154%3A52&t=YFnGXD9khNhDqCPU-1**

Le prototype permet de tester :
- Le flux d'inscription et création de profil
- La publication d'une offre de compétence
- La navigation dans le flux de compétences
- La demande d'échange

### Process de design

Notre approche s'est déroulée en 5 étapes :

1. **Recherche** : 3 interviews + benchmark de 5 plateformes similaires
2. **Idéation** : 2 personas, 1 user journey principal
3. **Wireframing** : 8 écrans en basse fidélité
4. **Mockups** : 5 écrans haute-fidélité avec système de design
5. **Tests** : 3 testeurs, itérations basées sur les retours

**Insights clés des tests utilisateurs :**
- 80% des testeurs ont trouvé le flux d'échange intuitif
- Demande forte pour un système de filtrage par catégorie (ajouté au MVP)
- Confusion initiale sur le concept de "crédit"
  
---

## 👥 Équipe

**Britney WANKPO-SONON** - Product Design & Enquêtes
**Alicia ANDRIANARIVELO** - Product Design
**Adrien BAYLE** - Developer
**Adem LOUKILI** - Developer

---

## 🙏 Remerciements

Merci aux 8 personnes qui ont participé aux interviews et tests utilisateurs, ainsi qu'à Epitech pour l'encadrement du projet.

---

**Version :** 1.0.0  
**Dernière mise à jour :** Février 2025
