# TP3.5 : CI/CD Docker sur AWS

**Étudiant :** Houssem Eddine Chaouch
**Environnement :** AWS Academy Learner Lab, région `us-east-1`

## Résumé

Les deux composants ont été construits, scannés, publiés sur Amazon ECR et déployés sur Amazon ECS. L'automatisation avec CodeBuild et CodePipeline n'a pas pu être mise en place à cause des droits du Learner Lab.

## Restrictions rencontrées

| Service                             | Erreur                                                        | Solution retenue                      |
| ----------------------------------- | ------------------------------------------------------------- | ------------------------------------- |
| CodeConnections                     | `AccessDeniedException` sur `codeconnections:ListConnections` | Dépôt CodeCommit `tp35-mern`          |
| CodeBuild                           | `codebuild:CreateProject` refusé (explicit deny, `Pvoclabs2`) | Construction manuelle dans CloudShell |
| CodePipeline, détection automatique | `iam:CreateRole` refusé                                       | Détection désactivée                  |
| CodePipeline, rôle de service       | CodePipeline ne peut pas assumer `LabRole`                    | Pipeline non créé                     |

## Réalisation

- **Source :** dépôt CodeCommit `tp35-mern`, branche `main`
- **Fichier de build :** `buildspec.yml` rédigé mais non exécuté par CodeBuild
- **Images :** dépôts ECR `tp35-server` et `tp35-client`, tag = 12 premiers caractères du commit
- **Cluster :** `tp35-cluster` (Fargate)

| Service       | Port | Ressources        | Remarque                                             |
| ------------- | ---- | ----------------- | ---------------------------------------------------- |
| `tp35-server` | 9000 | 0,5 vCPU, 1 Go    | MongoDB dans la même tâche, données non persistantes |
| `tp35-client` | 3000 | 0,25 vCPU, 0,5 Go | URL de l'API fournie au build                        |

La base MongoDB n'est pas exposée sur Internet.

## Deux modifications séparées

| Commit         | Changement              | Composant reconstruit | Révision ECS    |
| -------------- | ----------------------- | --------------------- | --------------- |
| `e2e18c721168` | Message du serveur (v2) | `server` seulement    | `tp35-server:2` |
| `05d525fb99d7` | Titre de la page (v2)   | `client` seulement    | `tp35-client:2` |

La sélection du composant a été faite manuellement.

Pour le client v2, l'espace disque de CloudShell était insuffisant. L'image a été publiée puis scannée directement depuis ECR (`--image-src remote --scanners vuln`).

## Vulnérabilités (Trivy, HIGH et CRITICAL)

| Image  | CRITICAL | HIGH | Total |
| ------ | -------- | ---- | ----- |
| server | 2        | 26   | 28    |
| client | 5        | 157  | 162   |

**Corrections proposées (non appliquées) :**

1. Ajouter `RUN apk upgrade --no-cache` dans `client/Dockerfile` pour les paquets Alpine.
2. Mettre à jour les dépendances Node signalées dans les rapports.
3. Utiliser un build multi-étapes pour ne garder que les fichiers statiques dans l'image du client.

## Rolling ECS et Blue/Green CodeDeploy

Le Blue/Green (extension) n'a pas été réalisé. La comparaison est théorique.

| Critère            | Rolling ECS                                             | Blue/Green CodeDeploy                                               |
| ------------------ | ------------------------------------------------------- | ------------------------------------------------------------------- |
| Cible              | Les tâches d'un service sont remplacées progressivement | Un second ensemble de tâches est créé, puis le trafic bascule       |
| Rollback           | Redéployer la révision précédente (ou circuit breaker)  | Rebasculer le trafic vers l'ancien ensemble                         |
| Ressources en plus | Aucune obligatoire                                      | Load balancer, deux target groups, application et groupe CodeDeploy |

## Captures

| Fichier                          | Contenu                                  |
| -------------------------------- | ---------------------------------------- |
| `01-codecommit`                  | Dépôt CodeCommit                         |
| `03-server-running`              | Serveur en ligne                         |
| `04-client-running`              | Client avec un enregistrement            |
| `05-ecr-server`, `05-ecr-client` | Images dans ECR (première version)       |
| `06-ecs-services`                | Services ECS                             |
| `07-server-logs`                 | Logs du serveur                          |
| `08-server-v2`                   | Serveur après modification               |
| `09-client-v2`                   | Client après modification                |
| `12-pipeline-createrole-denied`  | Refus `iam:CreateRole` dans CodePipeline |
| `13-codeconnections-denied`      | Refus CodeConnections                    |
