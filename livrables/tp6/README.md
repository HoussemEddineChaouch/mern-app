# TP6 : Monitoring avec Prometheus et Grafana

**Étudiant :** Houssem Eddine Chaouch
**Module :** DevOps, Dr. Salah Gontara, 2026-2027

## 1. Objectif
Superviser une application (`goprom`) déployée sur Kubernetes avec Prometheus, visualiser ses métriques dans Grafana, puis observer des stratégies de déploiement.

## 2. Environnement
- Windows 11, Docker Desktop avec Kubernetes v1.34.1 (kubeadm), Helm v4.3.3
- Chart `prometheus-community/prometheus` 31.0.2
- Chart `grafana-community/grafana` 14.8.0 (Grafana 13.4.0)
- Application : image `salahgo/goprom`, manifestes du dépôt `devops_tps/k8s-deployment-strategies`

## 3. Installation

### Prometheus
```bash
kubectl create namespace monitoring
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm install prometheus prometheus-community/prometheus -n monitoring --version=31.0.2 \
  --set server.service.type=NodePort \
  --set prometheus-node-exporter.hostRootFsMount.enabled=false
helm upgrade prometheus prometheus-community/prometheus -n monitoring --version=31.0.2 \
  --reuse-values --set scrapeConfigs.kubernetes-pods.honor_labels=false
```

### Grafana
```bash
helm repo add grafana-community https://grafana-community.github.io/helm-charts
kubectl create secret generic grafana-auth -n monitoring \
  --from-literal=admin-user=admin --from-literal=admin-password=admin
helm install grafana grafana-community/grafana -n monitoring --version=14.8.0 \
  --set admin.existingSecret=grafana-auth \
  --set service.type=NodePort --set service.nodePort=32001
helm upgrade grafana grafana-community/grafana -n monitoring --version=14.8.0 \
  --reuse-values --set image.tag=13.4.0
```
Le couple `admin/admin` est réservé à cet environnement local de TP.

## 4. Application et métriques
L'application est déployée depuis le dossier `1 - recreate` avec `app-v1.yaml`. Les annotations `prometheus.io/scrape` et `prometheus.io/port` permettent à Prometheus de la découvrir. Un trafic continu est généré pendant les observations :

```bash
while true; do curl -s http://localhost:31152 > /dev/null; sleep 0.3; done
```

![Application](captures/01-goprom.png)
![Métriques](captures/02-metrics.png)

La capture des métriques a été prise avant l'envoi des requêtes : le compteur `http_requests_total` n'y apparaît pas encore.

Requête PromQL utilisée (débit de requêtes par version, moyenné sur 5 minutes) :

```
sum(rate(http_requests_total{app="goprom"}[5m])) by (version)
```

![Prometheus](captures/03-prometheus.png)

## 5. Grafana
Source de données : `http://prometheus-server`.

![Source de données](captures/04-datasource.png)

Tableau de bord `goprom`, légende `{{version}}` :

![Panneau](captures/05-grafana-panel.png)

## 6. Stratégies de déploiement

### 6.1 Recreate (v1.0.0 vers v2.0.0)
`kubectl apply -f app-v2.yaml`

![Commandes](captures/06-recreate-commandes.png)
![Graphe](captures/07-recreate-graphe.png)

La courbe `v1.0.0` décroît puis disparaît et la courbe `v2.0.0` apparaît et monte. Recreate supprime les anciens pods avant de créer les nouveaux, ce qui implique une interruption de service. Cette interruption n'est pas visible sur le graphe et n'a pas été mesurée : la fenêtre de 5 minutes lisse les courbes. Leur croisement vient de ce lissage et ne signifie pas que les deux versions ont fonctionné en même temps.

### 6.2 RollingUpdate (v2.0.0 vers v1.0.0)
Test réalisé avec `2 - ramped/app-v1.yaml` (10 réplicas). La sortie complète abrégée est dans [08-rolling-commandes.txt](captures/08-rolling-commandes.txt).

![Graphe](captures/09-rolling-graphe.png)

La sortie de `kubectl rollout status` montre le remplacement progressif des pods : les anciens ne sont terminés qu'au fur et à mesure que les nouveaux sont prêts. Le service reste ainsi assuré pendant la mise à jour.

### Comparaison

| Critère | Recreate | RollingUpdate |
|---|---|---|
| Remplacement des pods | tous en même temps | progressif |
| Interruption | oui | non, en principe |
| Coexistence des deux versions | non | oui |
| Ressources | pas de surplus | quelques pods supplémentaires |

Les deux tests n'ont pas le même nombre de réplicas ni le même sens de changement de version : la comparaison est qualitative.

## 7. Tableau de bord communautaire 18283
![Dashboard Kubernetes](captures/10-dashboard-18283.png)

Il affiche l'usage CPU et mémoire ainsi que les pods en cours d'exécution. Certains panneaux indiquent `No data` (cause non analysée).

## 8. Difficultés rencontrées

| Problème | Solution |
|---|---|
| Accès prévu par le sujet adapté à Docker Desktop | services en NodePort sur `localhost` |
| node-exporter et le montage du système de fichiers hôte sous Docker Desktop | `hostRootFsMount.enabled=false` (ajouté préventivement) |
| Requête sans label `version` : l'application expose `version=""`, prioritaire avec `honor_labels: true` | `honor_labels=false` |
| Docker Desktop bloqué sur « Engine starting » | redémarrage du PC |
| Grafana en CrashLoopBackOff (code 139) avec l'image `13.4.0-distroless`, cause exacte non déterminée | image standard `13.4.0` |

## 9. Non réalisé
Exploration de `kube-state-metrics` avec Lens ; stratégies Blue-Green, Canary, A/B testing et Shadow.

## 10. Nettoyage
```bash
kubectl delete -f "../2 - ramped/app-v1.yaml"
helm uninstall prometheus -n monitoring
helm uninstall grafana -n monitoring
kubectl delete namespace monitoring
```
