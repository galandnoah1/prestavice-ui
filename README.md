# Prestavice (frontend)

Application qui met en relation les citoyens avec les artisans de leur ville et de leur région.

## Fonctionnalités

- Recherche d’artisans par ville et service, ou par géolocalisation (rayon de 20 km)
- Publication de missions (titre, service, ville, description)
- Consultation et acceptation des missions par les artisans, contact via WhatsApp
- Profil artisan, notation par les clients, tableaux de bord

## Technologies

React, Vite, React Router, Axios, Lucide React, Nginx, Docker

## Développement

Prérequis : Node.js 24 et le backend lancé.

Créez un fichier `.env` :

```
VITE_API_URL=http://localhost:8082/api/v1
```

```bash
npm ci
npm run dev       # http://localhost:5173
npm run build     # génère dist/
npm run preview   # teste le build
```

## Déploiement avec Docker

Créez `.env.production` avec l’URL publique de l’API (aucun secret) :

```
VITE_API_URL=http://IP_DU_SERVEUR:8082/api/v1
```

Le `.dockerignore` doit contenir `!.env.production` après `.env*`.

```bash
docker build -t prestavicefront .
docker run -d --restart unless-stopped -p 81:80 --name presta prestavicefront
```

L’URL est figée au build : reconstruisez l’image après tout changement.

> La géolocalisation du navigateur exige HTTPS (ou `localhost`).
