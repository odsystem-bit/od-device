# Fonctionnalités OD Device

Ce document détaille les fonctionnalités principales d'OD Device, organisées par module et par plan d'abonnement.

> **Statut** : En cours de documentation. Les placeholders seront remplacés par des spécifications détaillées.

---

## 1. Module Authentification et comptes

- Inscription par numéro de téléphone avec SMS OTP
- Connexion sécurisée
- Gestion du profil utilisateur
- Récupération de compte
- Authentification biométrique (roadmap)

## 2. Module Appareils

- Ajout d'un appareil Android protégé
- Association compte utilisateur / appareil
- Gestion multi-appareils (Famille, Pro)
- Historique des appareils
- Vérification du statut de protection

## 3. Module Localisation

- Position GPS temps réel
- Historique des positions
- Cartographie interactive
- Géofencing et alertes de sortie de zone (roadmap)
- Localisation approximative via réseau (roadmap)

## 4. Module Commandes à distance

- Verrouillage de l'appareil
- Déclenchement d'une alarme sonore
- Prise de photo furtive (Starter+)
- Effacement des données (Famille+, Pro)
- Affichage d'un message sur l'écran verrouillé

## 5. Module Détection et alertes

- Alerte en cas de changement de SIM
- Alerte en cas de tentative de déverrouillage
- Alerte de mouvement non autorisé
- Notification push et SMS

## 6. Module Abonnements

| Plan | Appareils | Fonctionnalités clés |
| :--- | :--- | :--- |
| Gratuit | 1 | Localisation 1x/h, historique 7j |
| Starter | 1 | GPS temps réel, photo, alarme, blocage |
| Famille | 3 | + iOS, 1 PC, historique 60j |
| Pro | ≤10 | + Mesh networking, export PDF, support prioritaire |

## 7. Module Dashboard

- Vue d'ensemble des appareils protégés
- Carte en temps réel
- Historique des actions et positions
- Gestion des abonnements et paiements
- Rapports et exports (Pro)

## 8. Module Paiements

- Paiement Mobile Money (MTN, Moov, Wave)
- Paiement par carte (Stripe)
- Renouvellement automatique
- Historique des factures
- Gestion des remboursements

---

## Matrice plans / fonctionnalités

| Fonctionnalité | Gratuit | Starter | Famille | Pro |
| :--- | :--- | :--- | :--- | :--- |
| Localisation | Limitée | Temps réel | Temps réel | Temps réel |
| Alarme | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Verrouillage | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Photo furtive | :x: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| Effacement données | :x: | :x: | :white_check_mark: | :white_check_mark: |
| Multi-appareils | :x: | :x: | 3 | 10 |
| Mesh networking | :x: | :x: | :x: | :white_check_mark: |

---

## Prochaines étapes

- [ ] Spécifications détaillées de chaque module
- [ ] Maquettes et parcours utilisateurs
- [ ] Dictionnaire des données
- [ ] Tests d'acceptation par module
