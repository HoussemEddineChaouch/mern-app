# MERN APP

## Vue d'Ensemble
Ce projet est une application full-stack qui consiste en un client React et un serveur Node.js utilisant MongoDB comme base de données. Docker est utilisé pour la conteneurisation, et Docker Compose est utilisé pour orchestrer les services.

## Table des Matières
- [Technologies Utilisées](#technologies-utilisées)
- [Variables d'Environnement](#variables-denvironnement)
- [Configuration de Docker](#configuration-de-docker)
- [Images Docker](#images-docker)
- [Docker Compose](#docker-compose)
- [Comment Exécuter le Projet](#comment-exécuter-le-projet)
- [TP3 : CI Docker avec Jenkins](#tp3--ci-docker-avec-jenkins)

## Technologies Utilisées
- **Frontend** : React
- **Backend** : Node.js, Express
- **Base de Données** : MongoDB
- **Conteneurisation** : Docker, Docker Compose

## Variables d'Environnement
Les variables d'environnement suivantes sont utilisées dans l'application :

- **REACT_APP_API_URL** : Cette variable contient l'URL de base pour le serveur API. Elle est utilisée dans le client React pour faire des requêtes au serveur.
- **MONGO_URI** : L'URI de connexion à MongoDB utilisée par le serveur pour se connecter à l'instance MongoDB.

## Configuration de Docker
Ce projet comprend des Dockerfiles pour le client et le serveur, qui facilitent la construction et l'exécution des services dans des conteneurs isolés. Les configurations incluent :

- **Client** : Un environnement Node.js pour construire l'application React. Les dépendances sont installées et l'application est construite pour une utilisation en production. Un serveur HTTP simple peut être utilisé pour servir l'application construite.
  
- **Serveur** : Un environnement Node.js qui installe les dépendances nécessaires et configure l'application pour écouter sur un port spécifique.

## Images Docker
Les images Docker créées pour ce projet sont les suivantes :

- **Image du Client** : `node:lts-alpine`
- **Image du Serveur** : `node:lts-alpine`
- **Image de la Base de Données** : `mongo:latest`

Ces images sont spécifiées dans les Dockerfiles respectifs et sont utilisées lors de la construction et du déploiement des services.

## Docker Compose
Docker Compose est utilisé pour gérer les différents services de l'application, y compris le client, le serveur et MongoDB. Les services sont interconnectés, ce qui permet une communication fluide entre le client et le serveur. Le fichier de configuration spécifie les images, les ports exposés, ainsi que les variables d'environnement nécessaires pour chaque service.

## Comment Exécuter le Projet
1. Assurez-vous d'avoir Docker et Docker Compose installés sur votre machine.
2. Clonez ce dépôt sur votre machine locale.
3. Accédez au répertoire du projet dans votre terminal.
4. Construisez et démarrez l'application en utilisant Docker Compose :

   ```bash
   docker-compose up --build
   ```

5. Accédez au client à [http://localhost:3000](http://localhost:3000).

---

## TP3 : CI Docker avec Jenkins

**Étudiant :** Houssem Eddine Chaouch

Cette partie couvre Jenkins uniquement, selon la consigne du professeur.

### Objectif

Construire les images `server` et `client`, les scanner avec Trivy, les publier sur Docker Hub et ne reconstruire que le composant modifié.

- Pipeline : [`Jenkinsfile`](Jenkinsfile)
- Images : [`mern-server`](https://hub.docker.com/r/houssemeddchaouch/mern-server) et [`mern-client`](https://hub.docker.com/r/houssemeddchaouch/mern-client)

### Configuration

- Jenkins : image `salahgo/jenkins:dind`
- Dépôt : GitHub (à la place de GitLab), accès par clé SSH en lecture seule
- Credentials : `gitlab_ssh` (clé SSH GitHub) et `dockerhub` (token)
- Sous Docker Desktop, `docker.sock` appartient à `root:root`. L'utilisateur `jenkins` a été ajouté au groupe `root` pour le TP. Ce réglage donne un contrôle complet sur Docker et doit être retiré ensuite.

### Exécutions

| Build | Résultat | Ce qu'il montre |
|---|---|---|
| #1 | Succès | Construction, scan et publication des deux images |
| #2 | Succès | Seul `server` est reconstruit, `client` est ignoré |
| #3 | Échec voulu | `--severity HIGH,CRITICAL --exit-code 1` bloque le push |
| #4 | Succès | Retour à la configuration normale |

### Vulnérabilités

| Image | CRITICAL | HIGH | MEDIUM | LOW | Total |
|---|---|---|---|---|---|
| server (avant) | 2 | 29 | 21 | 5 | 57 |
| server (après) | 2 | 26 | 15 | 2 | 45 |
| client | 5 | 157 | 135 | 23 | 320 |

**Correction appliquée :** ajout de `RUN apk upgrade --no-cache` dans `server/Dockerfile`, qui met à jour les paquets Alpine. Les vulnérabilités restantes du `server` n'ont pas été traitées.

Rapports : [server](livrables/trivy_server.txt), [client](livrables/trivy_client.txt), [server après correction](livrables/apres/trivy_server.txt).

### Captures

#### Build #1
![Build 1](livrables/captures/01-jenkins-build1.png)

#### Docker Hub
![Tags server](livrables/captures/02-dockerhub-server.png)
![Tags client](livrables/captures/02-dockerhub-client.png)

#### Scan Trivy
![Trivy](livrables/captures/03-trivy.png)

#### Build sélectif
![Build 2](livrables/captures/04-build2-server-only.jpg)

#### Push bloqué
![Build 3](livrables/captures/05-push-bloque.jpg)

#### Retour au succès
![Build 4](livrables/captures/06-build4-success.jpg)