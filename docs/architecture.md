# Architecture OD Device

Ce document présente l'architecture générale d'OD Device. Il est destiné aux investisseurs, incubateurs et développeurs souhaitant comprendre les fondations techniques du projet.

> **Statut** : En cours de documentation. Certaines sections contiennent des placeholders qui seront complétées au fur et à mesure du développement.

---

## Vue d'ensemble

OD Device est un SaaS de protection mobile composé d'une application Android, d'un dashboard web et d'une API backend. Les commandes et les positions transitent en temps réel entre les appareils et le cloud.

```
┌─────────────────────────────────────────────────────────────┐
│                        Utilisateurs                         │
│  Particulier    Famille    Entreprise    Admin             │
└──────────────────────┬────────────────────────────────────────┘
                       │
┌──────────────────────▼────────────────────────────────────────┐
│                     Interfaces                                  │
│  App Android Kotlin    Dashboard Web React    Panel Admin     │
└──────────────────────┬────────────────────────────────────────┘
                       │ HTTPS / WebSocket
┌──────────────────────▼────────────────────────────────────────┐
│                      Backend API (Node.js + Express)          │
│  Auth · Appareils · Commandes · Paiements · Notifications     │
└──────────────────────┬────────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┬──────────────┐
        │              │              │              │
┌───────▼──────┐ ┌────▼─────┐ ┌──────▼──────┐ ┌──────▼──────┐
│  PostgreSQL  │ │  Redis   │ │    AWS S3   │ │  SMS/Push   │
│  (Prisma)    │ │ (cache)  │ │   (photos)  │ │ (gateway)   │
└──────────────┘ └──────────┘ └─────────────┘ └─────────────┘
```

---

## Couches applicatives

### 1. Application Android

- **Langage** : Kotlin
- **UI** : Jetpack Compose avec Material 3
- **Architecture** : MVVM Clean Architecture
- **Services** : localisation GPS, Device Admin, WorkManager, service VPN
- **Sécurité** : Android Keystore, encrypted DataStore, ProGuard

### 2. Dashboard Web

- **Framework** : React 18 + TypeScript
- **Styling** : TailwindCSS
- **Cartographie** : Leaflet
- **Usage** : suivi des appareils, historique, gestion des abonnements

### 3. Backend API

- **Framework** : Node.js + Express
- **Langage** : TypeScript
- **ORM** : Prisma
- **Base de données** : PostgreSQL
- **Cache** : Redis
- **Communication temps réel** : Socket.io

### 4. Paiements

- **Mobile Money** : FedaPay, CinetPay
- **Cartes** : Stripe
- **Gestion** : abonnements, renouvellements, historique

### 5. Stockage et médias

- **Photos** : AWS S3 avec URLs pré-signées
- **Données utilisateur** : PostgreSQL
- **Cache** : Redis

---

## Modèle de sécurité

- Authentification JWT avec refresh tokens
- Chiffrement des données locales sur Android
- Stockage des secrets dans Android Keystore
- HTTPS pour toutes les communications
- Protection contre les réinitialisations et le root (roadmap)
- Validation des entrées et protection CSRF/XSS

---

## Scalabilité

- Backend stateless
- Mise en cache Redis
- Files d'attente pour les notifications et traitements asynchrones
- Stockage cloud S3
- Préparation au déploiement conteneurisé (Docker)

---

## Environnements

| Environnement | Usage | Statut |
| :--- | :--- | :--- |
| Local | Développement | Actif |
| Staging | Tests et recettes | À venir |
| Production | Déploiement public | À venir |

---

## Prochaines étapes documentaires

- [ ] Schéma détaillé de la base de données
- [ ] Diagrammes de séquence des flux de commande
- [ ] Spécification des endpoints API
- [ ] Matrice des rôles et permissions
- [ ] Plan de déploiement et de monitoring
