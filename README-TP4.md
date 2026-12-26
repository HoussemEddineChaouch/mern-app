# TP4 : Déploiement d'applications avec Kubernetes

**Étudiant :** Houssem Eddine Chaouch
**Cluster :** Docker Desktop, Kubernetes v1.34.1 (kubeadm, 1 noeud)

## Étapes suivies

1. Activation de Kubernetes et vérification du contexte `docker-desktop` (noeud `Ready`).
2. Construction et publication sur Docker Hub de `houssemeddchaouch/mern-server:latest` et `houssemeddchaouch/mern-client:latest`.
3. Création du ConfigMap, puis du Deployment et du Service MongoDB (`ClusterIP`).
4. Deployment du serveur (3 réplicas) et Service `NodePort` 30001.
5. Deployment du client (3 réplicas) et Service `NodePort` 30002.
6. Passage du serveur à 5 réplicas.
7. Publication de `mern-client:v2` et mise à jour du Deployment client.

Les fichiers YAML sont dans le dossier `k8s/`.

## Observations

- L'image `mongo:latest` (environ 397 Mo) a mis 3 min 43 s à être téléchargée. Le Pod est resté en `ContainerCreating` pendant ce temps.
- Les Pods du serveur ont affiché `Successfully connected to MongoDB` et écoutent sur le port 5000 fourni par le ConfigMap.
- Un enregistrement créé depuis le navigateur a été affiché par le client.
- Scaling de 3 à 5 : deux nouveaux Pods étaient `Running` après 17 secondes, les trois autres n'ont pas été recréés.
- Après la mise à jour, la page affiche `Record List v2` et l'enregistrement est toujours présent.
- Par défaut, un Deployment utilise la stratégie `RollingUpdate` : les anciens Pods sont remplacés progressivement.

## Écarts par rapport à l'énoncé

- Le dépôt utilisé est le fork GitHub des TP précédents, et non GitLab.
- Le code du client lit `REACT_APP_API_URL` (et non `REACT_APP_SERVER_URL`). La valeur `http://localhost:30001` est donnée au build.
- Le client est compilé : la variable fournie par le ConfigMap au démarrage ne modifie pas l'application.
- Le serveur utilise la base `employees` définie dans le code, quel que soit le nom indiqué dans `MONGO_URI`.
- MongoDB n'a ni stockage persistant ni authentification (configuration de TP).

## Captures

| Fichier | Contenu |
|---|---|
| `01-pods-services` | Pods et Services |
| `02-server` | Réponse du serveur |
| `03-client` | Client avec un enregistrement |
| `04-scaling` | Serveur à 5 réplicas |
| `05-rollout` | Mise à jour du client |
| `06-client-v2` | Client après mise à jour |
