<div align="center">
  <img src="assets/banner.svg" alt="OD Device Banner" width="100%" />
</div>

<div align="center">
  <img src="assets/logo/logo-placeholder.svg" alt="OD Device Logo" width="120" height="120" />
  <h1>OD Device</h1>
  <p><strong>Protection anti-vol et localisation intelligente pour smartphones en Afrique francophone</strong></p>
  <p>
    <img src="https://img.shields.io/badge/Status-En%20développement-2A8A1A?style=flat-square" alt="Status" />
    <img src="https://img.shields.io/badge/Version-0.1.0-1D3C6E?style=flat-square" alt="Version" />
    <img src="https://img.shields.io/badge/License-MIT-F5A800?style=flat-square" alt="License" />
    <img src="https://img.shields.io/badge/Marché-Afrique%20francophone-1D3C6E?style=flat-square" alt="Marché" />
  </p>
</div>

---

## Table des matières

- [Présentation](#présentation)
- [Le problème](#le-problème)
- [La solution](#la-solution)
- [Fonctionnalités principales](#fonctionnalités-principales)
- [Architecture générale](#architecture-générale)
- [Technologies utilisées](#technologies-utilisées)
- [Feuille de route](#feuille-de-route)
- [Captures d'écran](#captures-décran)
- [Démo](#démo)
- [Liens officiels](#liens-officiels)
- [Contact](#contact)

---

## Présentation

**OD Device** est un SaaS de protection et de localisation des smartphones destiné au marché africain francophone. Il permet aux utilisateurs de protéger leurs appareils contre le vol, de localiser leur téléphone en temps réel, de verrouiller à distance et de récupérer leurs données.

L'offre s'adresse aux particuliers, aux familles et aux entreprises souhaitant sécuriser leur parc d'appareils mobiles.

---

## Le problème

En Afrique francophone, le vol de téléphones portables est un problème récurrent et coûteux pour les utilisateurs :
- Les smartphones représentent un investissement important.
- Les solutions internationales de localisation anti-vol sont souvent inadaptées (langue, paiement, support local).
- Les utilisateurs n'ont pas accès à des outils de protection avec paiement Mobile Money.
- Les entreprises et les écoles peinent à sécuriser et inventorier leur parc mobile.
- La récupération des appareils volés est rare en l'absence de localisation fiable et d'accompagnement.

---

## La solution

OD Device propose une suite de protection mobile composée de :

- **Application Android** : détection de vol, localisation GPS, prise de photo à distance, alarme, verrouillage.
- **Dashboard web** : suivi des appareils, historique des positions, gestion des alertes, administration.
- **Backend sécurisé** : gestion des appareils, des utilisateurs, des abonnements et des paiements.
- **Paiement Mobile Money** : abonnements accessibles via FedaPay, CinetPay et autres gateways locales.
- **Plusieurs plans** : Gratuit, Starter, Famille, Pro, adaptés aux besoins des particuliers et des entreprises.

---

## Fonctionnalités principales

- **Localisation GPS temps réel** : suivi de la position de l'appareil sur une carte.
- **Verrouillage à distance** : blocage de l'appareil en cas de vol ou de perte.
- **Alarme à distance** : déclenchement d'une alarme sonore même en mode silencieux.
- **Photo furtive** : capture de photo depuis la caméra frontale en cas d'utilisation non autorisée.
- **Effacement des données** : suppression sécurisée des données à distance.
- **Gestion multi-appareils** : suivi de plusieurs smartphones depuis un seul compte.
- **Notifications et alertes** : alertes de mouvement, changement de SIM, tentative de déverrouillage.
- **Abonnements flexibles** : plans mensuels en FCFA via Mobile Money.
- **Mode famille** : protection de plusieurs appareils avec un compte parent.
- **Mode entreprise** : gestion d'un parc d'appareils avec rapports et export PDF.

---

## Architecture générale

OD Device repose sur une architecture moderne et multiplateforme :

- **Application Android** : Kotlin, Jetpack Compose, MVVM, Device Admin, WorkManager, services VPN.
- **Dashboard web** : React, TypeScript, TailwindCSS, Leaflet pour la cartographie.
- **Backend API** : Node.js, Express, Prisma, PostgreSQL, Redis.
- **Services temps réel** : WebSocket / Socket.io pour la localisation et les commandes.
- **Stockage** : AWS S3 avec URLs pré-signées pour les photos et médias.
- **Paiements** : FedaPay, CinetPay, Mobile Money, Stripe (cartes).
- **SMS OTP** : Africa's Talking pour la vérification des numéros.
- **Infrastructure** : Docker Compose pour le développement, déploiement cloud scalable.

Pour plus de détails, consulter :
- [`docs/architecture.md`](docs/architecture.md)
- [`docs/features.md`](docs/features.md)
- [`docs/business-model.md`](docs/business-model.md)
- [`docs/api.md`](docs/api.md)
- [`docs/faq.md`](docs/faq.md)

---

## Technologies utilisées

### Backend
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

### Mobile
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)

### Frontend
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

### Outils
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## Feuille de route

| Phase | Objectif | Statut |
| :--- | :--- | :--- |
| **Phase 1** | Backend API, authentification, gestion des appareils | En cours |
| **Phase 2** | Application Android (localisation, alarme, verrouillage) | À venir |
| **Phase 3** | Dashboard web et gestion des abonnements | À venir |
| **Phase 4** | Paiement Mobile Money et intégrations SMS | À venir |
| **Phase 5** | Photo furtive, effacement distant, mesh networking | À venir |
| **Phase 6** | Expansion régionale et partenariats opérateurs | À venir |

Consulter [`ROADMAP.md`](ROADMAP.md) pour le détail.

---

## Captures d'écran

> Les captures d'écran seront ajoutées progressivement dans le dossier [`assets/screenshots/`](assets/screenshots/).

<div align="center">
  <img src="assets/screenshots/placeholder.svg" alt="Dashboard OD Device placeholder" width="80%" />
  <p><em>Dashboard OD Device — placeholder</em></p>
</div>

---

## Démo

Une démo publique sera disponible prochainement dans le dossier [`demo/`](demo/).

---

## Liens officiels

- **Site web** : [À compléter](https://)
- **Documentation** : [`docs/`](docs/)
- **Portfolio** : [stanislas-nouemou](https://github.com/odsystem-bit/stanislas-nouemou)
- **GitHub** : [oddevice](https://github.com/odsystem-bit/oddevice)

---

## Contact

Pour toute question, partenariat ou opportunité d'investissement :

- **Email** : [À compléter](mailto:)
- **LinkedIn** : [À compléter](https://linkedin.com/in/)
- **GitHub** : [@odsystem-bit](https://github.com/odsystem-bit)

---

<div align="center">
  <sub>OD Device — Protégez votre téléphone, retrouvez votre tranquillité.</sub>
</div>
