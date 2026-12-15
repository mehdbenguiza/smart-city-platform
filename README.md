# Smart City Platform

Plateforme de ville intelligente en microservices. Elle réunit trois styles d'API dans une seule application : **REST** pour les transports, **GraphQL** pour les parkings et **SOAP** pour la qualité de l'air. Projet universitaire d'informatique orientée services (ENICarthage, 2025-2026).

> **In English:** a microservices demo that combines REST, GraphQL and SOAP services behind one React interface, with JWT authentication, MongoDB and Docker Compose.

## Fonctionnalités

- Création de compte et connexion
- Tableau de bord : lignes de transport, indice de qualité de l'air, places de parking
- Réservation d'un transport ou d'un parking, avec un ticket à QR code
- Carte interactive : emplacement des parkings et trajets
- Comptes, réservations et places enregistrés dans MongoDB

Les lignes, les parkings et les indices de qualité de l'air sont des données de démonstration.

## Architecture

```mermaid
flowchart LR
    F[Interface React<br/>Vite, Leaflet]
    F -->|REST| M[mobility-rest<br/>:3001]
    F -->|SOAP| A[airquality-soap-node<br/>:3002]
    F -->|GraphQL| P[parking-graphql<br/>:3004]
    F -->|REST + JWT| U[user-auth<br/>:3006]
    M & P & U --> DB[(MongoDB)]
```

| Service | Style | Rôle |
|---|---|---|
| `mobility-rest` | REST | lignes de transport et trafic |
| `airquality-soap-node` | SOAP | indice de qualité de l'air par zone |
| `parking-graphql` | GraphQL | liste des parkings et réservation d'une place |
| `user-auth` | REST, JWT | comptes et réservations |
| `kong` | passerelle d'API | routes déclarées dans `kong-config/kong.yml` |

Aujourd'hui, l'interface appelle les services directement, sans passer par la passerelle Kong.

## Technologies

Node.js, Express, Apollo Server, SOAP, MongoDB, React, Vite, Leaflet, Kong, Docker Compose

## Lancer le projet

Il faut Docker et Node.js 20.19 ou plus récent.

```bash
git clone https://github.com/mehdbenguiza/smart-city-platform.git
cd smart-city-platform

# Services et base de données
docker compose up -d --build

# Interface
cd frontend
npm install
npm run dev
```

L'interface est ensuite disponible sur http://localhost:5173.

Les identifiants de `docker-compose.yml` servent uniquement à la démonstration locale. Changez-les avant tout autre usage.

## Auteur

Mehdi Benguiza · [GitHub](https://github.com/mehdbenguiza)
