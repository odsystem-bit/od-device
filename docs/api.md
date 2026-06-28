# API OD Device

Ce document décrit l'API publique d'OD Device. Il est en cours de rédaction et sera enrichi au fur et à mesure du développement.

> **Statut** : Version préliminaire. Les endpoints, formats et authentification sont susceptibles d'évoluer.

---

## Introduction

L'API OD Device permet aux applications mobiles, aux dashboards et aux partenaires d'interagir avec la plateforme. Elle repose sur une architecture RESTful et WebSocket avec authentification JWT.

---

## Authentification

> **À compléter** : méthode d'authentification détaillée.

```http
Authorization: Bearer {token}
```

---

## En-têtes communs

```http
Content-Type: application/json
Accept: application/json
Authorization: Bearer {token}
```

---

## Endpoints

### Authentification

| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| POST | `/api/v1/auth/register` | Créer un compte |
| POST | `/api/v1/auth/login` | Se connecter |
| POST | `/api/v1/auth/logout` | Se déconnecter |
| GET | `/api/v1/auth/me` | Profil connecté |

### Appareils

| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/v1/devices` | Lister les appareils |
| POST | `/api/v1/devices` | Ajouter un appareil |
| GET | `/api/v1/devices/{id}` | Détails d'un appareil |
| PUT | `/api/v1/devices/{id}` | Mettre à jour un appareil |
| DELETE | `/api/v1/devices/{id}` | Supprimer un appareil |

### Commandes à distance

| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| POST | `/api/v1/devices/{id}/lock` | Verrouiller l'appareil |
| POST | `/api/v1/devices/{id}/alarm` | Déclencher l'alarme |
| POST | `/api/v1/devices/{id}/locate` | Obtenir la position |
| POST | `/api/v1/devices/{id}/wipe` | Effacer les données |
| POST | `/api/v1/devices/{id}/photo` | Prendre une photo |

### Abonnements

| Méthode | Endpoint | Description |
| :--- | :--- | :--- |
| GET | `/api/v1/subscriptions` | Lister les abonnements |
| POST | `/api/v1/subscriptions` | Souscrire à un plan |
| GET | `/api/v1/subscriptions/current` | Abonnement actuel |

---

## Codes de réponse

| Code | Signification |
| :--- | :--- |
| 200 | Succès |
| 201 | Ressource créée |
| 400 | Requête invalide |
| 401 | Non authentifié |
| 403 | Non autorisé |
| 404 | Ressource non trouvée |
| 422 | Erreur de validation |
| 500 | Erreur serveur |

---

## Prochaines étapes

- [ ] Définir les schémas complets de requête et réponse
- [ ] Rédiger les spécifications d'authentification
- [ ] Documenter les WebSocket et notifications push
- [ ] Publier une collection Postman
