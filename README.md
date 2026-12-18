# Kubernetes Containers Project

## Présentation

Projet pratique de conteneurisation et de déploiement d'une application Node.js sur Kubernetes, réalisé dans le cadre d'un laboratoire IBM Skills Network.

L'objectif est de comprendre comment construire une image Docker, la publier dans un registre et déployer une application sur un cluster Kubernetes.

## Technologies utilisées

- Docker : création de l'image de l'application.
- Kubernetes : orchestration des conteneurs.
- Node.js : développement de l'application.
- IBM Container Registry : stockage de l'image Docker.
- YAML : définition des ressources Kubernetes.
- kubectl : gestion et inspection du cluster.

## Ressources Kubernetes

| Ressource | Fonction |
|---|---|
| Deployment | Gérer les réplicas de l'application. |
| DaemonSet | Déployer un Pod sur chaque nœud éligible. |
| Service | Exposer l'application sur le réseau. |
| ConfigMap | Gérer les paramètres de configuration. |
| Secret | Stocker des données sensibles. |
| PersistentVolume | Représenter un espace de stockage persistant. |
| PersistentVolumeClaim | Demander un espace de stockage. |

## Image Docker

L'application a été construite et publiée dans IBM Container Registry.

Image utilisée :

`us.icr.io/sn-labs-ousmajalloh4/myapp:v1`

## Résultats du déploiement

- Deployment : 1 Pod disponible sur 1.
- DaemonSet : 6 Pods disponibles sur 6.
- Service : actif, de type NodePort.
- Port du Service : 80.
- NodePort : 31379.
- Port cible de l'application : 3000.

## Commandes de vérification

```bash
kubectl get deployments
kubectl get pods
kubectl get daemonsets
kubectl get services
kubectl get configmaps
kubectl get secrets
```

## Limitation rencontrée : stockage persistant

La création du PersistentVolume et du PersistentVolumeClaim a été bloquée par les permissions Kubernetes et les quotas de stockage de l'environnement IBM Skills Network.

Cette limitation est liée aux restrictions de l'environnement de laboratoire.

## Sécurité

Les identifiants de démonstration ont été créés directement dans Kubernetes. Aucun mot de passe réel ne doit être publié dans ce dépôt.

## Améliorations possibles

- Ajouter des sondes de santé (readiness et liveness probes).
- Définir les demandes et limites de ressources CPU et mémoire.
- Moderniser l'image Node.js.
- Mettre en place une pipeline CI/CD.
- Configurer un stockage persistant avec une classe autorisée.

## Origine

Projet pratique réalisé dans le cadre d'un laboratoire IBM Skills Network, à partir du dépôt IBM Developer Skills Network.
