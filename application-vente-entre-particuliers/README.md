# Application de vente entre particuliers

## 📌 Description

Ce projet est une application web de vente entre particuliers (type marketplace).

Elle permet à un utilisateur d’acheter et de vendre des produits entre particuliers.  
Un même utilisateur peut agir comme acheteur ou vendeur selon le contexte (mode vendeur).

L’objectif du projet est de concevoir et développer une plateforme complète comprenant :
- Une authentification sécurisée
- Une gestion d’annonces
- Un système de messagerie
- Un système de paiement
- Un système d’évaluation des vendeurs

Ce projet est réalisé dans le cadre d’un travail académique avec une première phase UML (conception) suivie d’une phase d’implémentation.

---

## 🎯 Fonctionnalités principales

### 👤 Authentification
- Inscription utilisateur
- Connexion sécurisée
- Protection des routes via JWT
- Hash des mots de passe (bcrypt)

### 🛍️ Côté Acheteur
- Consulter les annonces
- Filtrer par catégorie
- Voir des recommandations
- Contacter un vendeur
- Ajouter au panier
- Acheter directement
- Effectuer un paiement
- Noter un vendeur

### 🏪 Côté Vendeur (mode vendeur)
- Publier une annonce
- Modifier une annonce
- Supprimer une annonce
- Gérer le stock
- Recevoir et répondre aux messages

### ⭐ Système d’évaluation
- Noter un vendeur après achat
- Ajouter un commentaire

---

## 🧱 Architecture du projet

Le projet est structuré en deux parties principales :

application-vente-entre-particuliers/
│
├── frontend/   → Interface utilisateur (React / HTML / CSS / JS)
├── backend/    → API REST (Node.js + Express)
└── README.md

---

## 🛠️ Technologies utilisées

### Frontend
- HTML
- CSS
- JavaScript
- React (optionnel)
- Bootstrap ou Tailwind CSS

### Backend
- Node.js
- Express.js

### Base de données
- MySQL / MariaDB

### Sécurité
- JWT (authentification)
- bcrypt (hash des mots de passe)

### Outils de développement
- Git (gestion de version)
- GitHub (hébergement du code)
- Postman (test des APIs)
- Swagger / OpenAPI (documentation des APIs)

---

## 🔐 Authentification

Le système utilise :
- JWT pour sécuriser les sessions
- Middleware pour protéger les routes sensibles
- Hash des mots de passe avant stockage en base de données

---

## 💳 Paiement

Le système peut intégrer :
- Stripe API
- ou PayPal API

---

## ▶️ Lancer le projet en mode développement

### 1️⃣ Backend

Se placer dans le dossier backend :

```bash
cd backend