# DevOps - Gestion d'applications et de projets

## Présentation du projet

Ce projet consiste à développer et déployer une application web de gestion d'applications et de projets dans le cadre du module **DevOps à ESPRIT**.

L'application est composée de deux parties :
- **Backend :** Spring Boot (Java 17).
- **Frontend :** Angular.
- **Base de données :** MySQL 8.0.

L'objectif est de mettre en pratique les concepts DevOps à travers la conteneurisation avec Docker et le déploiement avec Kubernetes (K3s).

## Technologies utilisées

| Composant | Technologie |
|---|---|
| Backend | Spring Boot |
| Langage backend | Java 17 |
| Frontend | Angular |
| Langage frontend | TypeScript |
| Base de données | MySQL 8.0 |
| Gestion des dépendances | Maven et npm |
| Conteneurisation | Docker |
| Orchestration | Kubernetes (K3s) |
| Environnement de travail | Ubuntu avec Vagrant |

## Architecture du projet

```text
DevOps-AppGestionDesProjets/
│
├── backend/
│   ├── src/
│   └── pom.xml
│
├── frontend/
│   ├── src/
│   └── package.json
│
├── k8s/
│   ├── backend.yaml
│   ├── frontend.yaml
│   └── mysql.yaml
│
└── README.md
```

## Fonctionnalités de l'application

L'application permet de gérer :

- Les entreprises
- Les équipes
- Les projets
- Les projets détaillés

Les opérations CRUD disponibles sont :
- Ajouter
- Consulter
- Modifier
- Supprimer

## Conteneurisation avec Docker

Le backend et le frontend sont conteneurisés avec Docker.

Images Docker utilisées :

- Backend : `gestion-projets-backend:1.0`
- Frontend : `gestion-projets-frontend:1.0`

La base de données MySQL est également exécutée dans un conteneur.

## Déploiement avec Kubernetes (K3s)

Le déploiement est réalisé avec Kubernetes à travers K3s.

Les fichiers YAML présents dans le dossier `k8s/` permettent de configurer :

- Le déploiement du backend
- Le déploiement du frontend
- Le déploiement de MySQL

Les ressources Kubernetes comprennent les Deployments, Services, ainsi que le stockage persistant pour MySQL.

### Commandes principales

Afficher les nœuds :

```bash
kubectl get nodes
```

Afficher les pods :

```bash
kubectl get pods
```

Afficher les services :

```bash
kubectl get services
```

Déployer les fichiers Kubernetes :

```bash
kubectl apply -f k8s/
```

Vérifier le déploiement du backend :

```bash
kubectl rollout status deployment/backend
```

## Accès à l'application

Frontend :

```text
http://localhost:30080
```

Le frontend est accessible via le port 30080.

## Résultats obtenus

- Conteneurisation du backend et du frontend avec Docker.
- Configuration de MySQL.
- Déploiement des composants avec Kubernetes (K3s).
- Vérification de l'état des pods et des services.
- Test des fonctionnalités CRUD de l'application.
- Accès à l'interface frontend via le navigateur.

## Conclusion

Ce projet nous a permis de mettre en pratique les outils et les concepts DevOps, notamment Docker et Kubernetes (K3s), afin de conteneuriser et déployer une application web composée d'un backend Spring Boot, d'un frontend Angular et d'une base de données MySQL.

## Auteur

**ESPRIT - Module DevOps**
