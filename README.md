# TP08 - Helm sur Kubernetes (Minikube)

## 1. Contexte
Ce dépôt contient la réalisation du TP Helm dans un cluster Kubernetes local (Minikube).  
Le travail couvre :
- l'installation et la prise en main de Helm ;
- le déploiement de WordPress via le chart Bitnami ;
- la personnalisation des valeurs (`values.yaml`) ;
- la génération des manifests via `helm template` ;
- la création et l'adaptation d'un chart Helm personnalisé pour MailHog.

## 2. Objectifs pédagogiques
- Comprendre la logique d'un chart Helm.
- Installer une application Kubernetes sans écrire tout le YAML manuellement.
- Utiliser les paramètres Helm (`--set`, `--values`).
- Déployer dans un namespace dédié et vérifier les ressources.
- Modifier un chart généré (`helm create`) pour répondre à un besoin applicatif.

## 3. Environnement technique
- OS : macOS
- Kubernetes local : Minikube
- Client Kubernetes : `kubectl`
- Gestionnaire de packages K8s : Helm
- Runtime : Docker (driver Minikube)

## 4. Étapes réalisées

### 4.1. Préparation du cluster
- Vérification / correction du contexte Minikube.
- Démarrage du cluster et vérification des nœuds.
- Manipulation des nœuds (drain, uncordon, suppression d'un worker ajouté pour le TP).

Commandes clés :
```bash
minikube start
minikube update-context
kubectl get nodes -o wide
kubectl drain <worker> --ignore-daemonsets --delete-emptydir-data
kubectl uncordon <worker>
minikube node delete <worker>
```

### 4.2. Installation de Helm
Helm a été installé et validé.

Commandes :
```bash
brew install helm
helm version
```

### 4.3. Déploiement WordPress (chart Bitnami)
1. Ajout du dépôt Helm Bitnami.
2. Recherche du chart WordPress.
3. Installation initiale (`default`) puis nettoyage.
4. Réinstallation propre dans le namespace `intranet`.
5. Mise à jour du service en `NodePort`.
6. Accès à l'application via `port-forward`.

Commandes principales :
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo wordpress

helm install wpblog bitnami/wordpress
helm uninstall wpblog

helm install wpblog bitnami/wordpress \
  --namespace intranet \
  --create-namespace \
  --set mariadb.primary.persistence.size=4Gi,persistence.size=6Gi

helm upgrade wpblog bitnami/wordpress -n intranet --set service.type=NodePort
kubectl port-forward -n intranet services/wpblog-wordpress 8081:80
```

### 4.4. Personnalisation via fichier `values.yaml`
Un fichier `values.yaml` a été utilisé pour définir notamment :
- `wordpressUsername`
- `wordpressPassword`
- `wordpressBlogName`
- `service.type`
- `mariadb.primary.persistence.size`
- `persistence.size`

Installation par fichier :
```bash
helm install wpblog bitnami/wordpress -n intranet --values values.yaml
```

### 4.5. Génération des manifests Helm
Rendu complet des ressources générées dans un fichier unique :

```bash
helm template wpblog bitnami/wordpress --values=values.yaml >> wpblog-fullresources.yaml
```

Fichier produit :
- `wpblog-fullresources.yaml`

### 4.6. Création d'un chart personnalisé MailHog
Chart généré puis adapté :

```bash
helm create mailhog
```

Modifications réalisées :
- image : `mailhog/mailhog:v1.0.0` ;
- service : ports `8025` (HTTP) et `1025` (SMTP) ;
- ajout d'un `ConfigMap` (`MH_STORAGE`, `MH_MAILDIR_PATH`) ;
- ajout d'un `PersistentVolumeClaim` conditionnel ;
- mise à jour du `Deployment` (ports, `envFrom`, `volumeMounts`, `volumes`) ;
- adaptation de `NOTES.txt`.

Validation et déploiement :
```bash
helm lint .
helm install --dry-run=client mailhog .
helm install mailhog .
kubectl get all -l "app.kubernetes.io/name=mailhog"
kubectl port-forward --address 0.0.0.0 services/mailhog 8025
```

Nettoyage :
```bash
helm uninstall mailhog
```

## 5. Résultats
- WordPress déployé et accessible, avec personnalisation des valeurs.
- Ressources Helm rendues dans un manifeste global (`wpblog-fullresources.yaml`).
- Chart MailHog créé, modifié, linté, déployé et testé avec succès.
- Nettoyage des ressources effectué en fin de manipulation.

## 6. Arborescence utile du dépôt
- `mailhog/` : chart Helm personnalisé MailHog.
- `values.yaml` : valeurs personnalisées pour WordPress.
- `wpblog-fullresources.yaml` : manifests générés par `helm template`.

## 7. Captures d'écran (à inclure dans le compte rendu)
1. `helm version`
2. `helm repo list` / `helm search repo wordpress`
3. `helm install wpblog ...` (succès)
4. `helm ls -n intranet`
5. `kubectl get all -n intranet -l "app.kubernetes.io/instance=wpblog"`
6. `helm get values wpblog -n intranet`
7. accès WordPress via navigateur
8. `helm template ... > wpblog-fullresources.yaml`
9. `helm create mailhog`
10. `helm lint .` (dans `mailhog/`)
11. `helm install mailhog .`
12. interface MailHog accessible (`http://127.0.0.1:8025`)
13. `helm uninstall mailhog`

## 8. Conclusion
Ce TP a permis de maîtriser le cycle complet Helm : installation, usage de charts existants, personnalisation par valeurs, génération de manifests, puis création et adaptation d'un chart applicatif sur mesure.
