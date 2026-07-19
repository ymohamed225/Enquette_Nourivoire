# 🌿 Enquête de Satisfaction - Nourivoire

Application professionnelle d'enquête de satisfaction client pour Nourivoire, développée avec Node.js, Express et SQLite.

## 📋 Description

Cette application permet aux clients de Nourivoire de partager leur expérience sur les produits via un formulaire de satisfaction moderne et intuitif. Les données sont collectées et stockées dans une base de données SQLite, avec un tableau de bord administratif pour analyser les résultats.

## ✨ Fonctionnalités

### Pour les Clients
- **Interface utilisateur moderne** avec design professionnel
- **Système de notation par étoiles** (1-5) pour 4 critères :
  - Qualité générale des produits
  - Goût et texture
  - Fraîcheur et conditionnement
  - Service client et accueil
- **Champ de commentaires** pour les suggestions d'amélioration
- **Validation des données** avant soumission
- **Design responsive** adapté mobile et desktop

### Pour l'Administration
- **Tableau de bord** avec statistiques en temps réel
- **Affichage détaillé** de toutes les réponses
- **Statistiques par critère** (moyennes)
- **Note globale** de satisfaction
- **Gestion des réponses** (suppression)
- **Export des données** via API

## 🛠️ Technologies Utilisées

- **Backend** : Node.js + Express.js
- **Base de données** : SQLite3
- **Frontend** : HTML5, CSS3, JavaScript (ES6+)
- **Design** : CSS moderne avec gradients, animations et responsive design
- **Police** : Google Fonts (Poppins)

## 📦 Installation

### Prérequis
- Node.js (v14 ou supérieur)
- npm ou yarn

### Étapes d'installation

1. **Cloner ou naviguer vers le répertoire du projet**
   ```bash
   cd Enquette_Nourivoire
   ```

2. **Installer les dépendances**
   ```bash
   npm install
   ```

3. **Démarrer le serveur**
   ```bash
   npm start
   ```

   Pour le développement avec auto-reload :
   ```bash
   npm run dev
   ```

4. **Accéder à l'application**
   - Formulaire client : http://localhost:3000
   - Administration : http://localhost:3000/admin

## 📁 Structure du Projet

```
Enquette_Nourivoire/
├── server.js              # Serveur Express et API
├── package.json           # Dépendances du projet
├── index.html             # Page du formulaire client
├── admin.html             # Page d'administration
├── app.js                 # Logique frontend
├── style.css              # Styles CSS
├── README.md              # Documentation
└── nourivoire_survey.db   # Base de données SQLite (créée automatiquement)
```

## 🔌 API Endpoints

### POST /api/survey
Soumet une réponse à l'enquête.

**Body :**
```json
{
  "quality": 5,
  "taste": 4,
  "freshness": 5,
  "service": 4,
  "comment": "Excellent produit !"
}
```

### GET /api/surveys
Récupère toutes les réponses de l'enquête.

**Response :**
```json
[
  {
    "id": 1,
    "date": "lundi 8 juillet 2024",
    "quality": 5,
    "taste": 4,
    "freshness": 5,
    "service": 4,
    "comment": "Excellent produit !",
    "created_at": "2024-07-08 14:30:00"
  }
]
```

### GET /api/stats
Récupère les statistiques de l'enquête.

**Response :**
```json
{
  "total": 25,
  "average": "4.35",
  "byQuestion": {
    "quality": "4.50",
    "taste": "4.30",
    "freshness": "4.40",
    "service": "4.20"
  }
}
```

### DELETE /api/survey/:id
Supprime une réponse spécifique.

## 🎨 Personnalisation

### Logo
Le logo actuel est un SVG placeholder. Pour utiliser votre propre logo :
1. Remplacez le SVG dans `index.html` et `admin.html` par votre image
2. Ou modifiez le CSS dans `style.css` pour adapter le style

### Couleurs
Les couleurs de marque Nourivoire sont définies dans `style.css` :
- Couleur principale : `#2E7D32` (vert)
- Dégradé de fond : `#667eea` → `#764ba2`
- Or pour les étoiles : `#FFD700`

### Questions
Pour modifier les questions, éditez les fichiers :
- `index.html` pour le formulaire client
- `server.js` pour les noms de champs dans la base de données

## 🔒 Sécurité

- Validation des données côté client et serveur
- Protection contre les injections SQL (requêtes paramétrées)
- CORS configuré pour le développement

## 📊 Base de Données

La base de données SQLite est créée automatiquement au premier lancement. La structure de la table `survey_responses` :

```sql
CREATE TABLE survey_responses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    date TEXT NOT NULL,
    quality INTEGER NOT NULL,
    taste INTEGER NOT NULL,
    freshness INTEGER NOT NULL,
    service INTEGER NOT NULL,
    comment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

## 🚀 Déploiement

### Pour un déploiement en production :

1. **Variables d'environnement**
   ```bash
   PORT=3000
   NODE_ENV=production
   ```

2. **Process Manager** (recommandé : PM2)
   ```bash
   npm install -g pm2
   pm2 start server.js --name nourivoire-survey
   ```

3. **Reverse Proxy** (Nginx/Apache)
   Configurez un reverse proxy pour rediriger le trafic vers le port 3000



Identifiants par défaut :

Nom d'utilisateur : admin
Mot de passe : admin123
Accès :

Page client : http://localhost:3000
Page login : http://localhost:3000/login
Page admin (protégée) : http://localhost:3000/admin
Note : Pour la production, changez le mot de passe par défaut dans la base de données ou le code.

## 📝 Licence

© 2024 Nourivoire - Tous droits réservés

## 👨‍💻 Support

Pour toute question ou problème technique, contactez l'équipe technique de Nourivoire.

---

**Développé avec ❤️ pour Nourivoire**
"# Enquette_Nourivoire"  
