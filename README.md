# Infrastructure Kubernetes - Démonstration PSA/PSS

## 📋 Table des matières

- [Vue d'ensemble](#vue-densemble)
- [Prérequis](#prérequis)
- [Architecture du projet](#architecture-du-projet)
- [Démarrage rapide](#démarrage-rapide)
- [Déploiements disponibles](#déploiements-disponibles)
- [Pod Security Standards (PSS)](#pod-security-standards-pss)
- [Utilisation avec Terraform](#utilisation-avec-terraform)
- [Commandes utiles](#commandes-utiles)
- [Troubleshooting](#troubleshooting)
- [Références](#références)

## 🎯 Vue d'ensemble

Ce projet démontre l'implémentation des **Pod Security Admission (PSA)** et **Pod Security Standards (PSS)** dans un cluster Kubernetes. Il contient des exemples pratiques de déploiements avec différents niveaux de sécurité (privileged, baseline, restricted) ainsi qu'une configuration Terraform pour le provisionnement automatisé.

### Objectifs du projet

- Démontrer l'application des standards de sécurité Kubernetes
- Fournir des exemples de configurations sécurisées
- Montrer les différences entre les niveaux de sécurité PSS
- Automatiser le déploiement avec Terraform

## 🔧 Prérequis

### Outils requis

- **Kubernetes cluster** (v1.25+)
  - Minikube recommandé pour les tests locaux
  - Support PSA/PSS activé
- **kubectl** (v1.25+)
- **Terraform** (v1.0+)
- **Git**

### Configuration du cluster local (Minikube)

```bash
# Démarrer Minikube avec PSA activé
minikube start --kubernetes-version=v1.25.0

# Vérifier que le cluster fonctionne
kubectl cluster-info
```

## 📁 Architecture du projet

```
infra/
├── main.tf                          # Configuration Terraform principale
├── kubeconfig.yaml                  # Configuration d'accès au cluster
├── terraform.tfstate                # État Terraform
├── README.md                        # Documentation
│
├── minikube/                        # Déploiement basique Minikube
│   ├── 01-namespace.yaml           # Namespace test-infra
│   ├── 02-deployment.yaml          # Déploiement NGINX simple
│   ├── 03-service.yaml             # Service pour exposer NGINX
│   └── deployment-restricted-rejected.yaml  # Exemple de déploiement rejeté
│
└── PSA-PSS/                         # Exemples Pod Security Admission
    ├── 01-namespaces/              # Namespaces avec labels PSA
    │   ├── ns-baseline.yaml        # Namespace niveau baseline
    │   ├── ns-privileged.yaml      # Namespace niveau privileged
    │   └── ns-restricted.yaml      # Namespace niveau restricted
    │
    ├── 02-deployments/             # Déploiements pour chaque niveau
    │   ├── deployment-baseline.yaml
    │   ├── deployment-baseline-rejected.yaml
    │   ├── deployment-privileged.yaml
    │   └── deployment-restricted.yaml
    │
    └── 03-services/                # Services associés
        ├── service-baseline.yaml
        ├── service-privileges.yaml
        └── service-restricted.yaml
```

## 🚀 Démarrage rapide

### Option 1 : Déploiement manuel avec kubectl

#### 1. Déploiement basique Minikube

```bash
# Créer le namespace
kubectl apply -f minikube/01-namespace.yaml

# Déployer l'application NGINX
kubectl apply -f minikube/02-deployment.yaml

# Exposer le service
kubectl apply -f minikube/03-service.yaml

# Vérifier le déploiement
kubectl get all -n test-infra
```

#### 2. Déploiement PSA/PSS complet

```bash
# Déployer tous les composants PSA/PSS
kubectl apply -R -f PSA-PSS

# Vérifier les namespaces créés
kubectl get namespaces --show-labels

# Vérifier les déploiements
kubectl get deployments -A
```

### Option 2 : Déploiement avec Terraform

```bash
# Initialiser Terraform
terraform init

# Planifier le déploiement
terraform plan

# Appliquer la configuration
terraform apply

# Vérifier les ressources créées
kubectl get all -n test-infra
```

## 📦 Déploiements disponibles

### Déploiement Minikube basique

- **Namespace** : `test-infra`
- **Application** : NGINX 1.25.0
- **Replicas** : 1
- **Ressources** :
  - CPU: 250m (request) / 500m (limit)
  - Mémoire: 50Mi (request) / 512Mi (limit)

### Déploiements PSA/PSS

#### Niveau Privileged
- Namespace: `privileged-namespace`
- Aucune restriction de sécurité
- Permet l'exécution de conteneurs privilégiés

#### Niveau Baseline
- Namespace: `baseline-namespace`
- Restrictions de sécurité modérées
- Bloque les privilèges les plus dangereux

#### Niveau Restricted
- Namespace: `restricted-namespace`
- Restrictions de sécurité maximales
- Conforme aux meilleures pratiques de sécurité

## 🔒 Pod Security Standards (PSS)

### Niveaux de sécurité

| Niveau | Description | Cas d'usage |
|--------|-------------|-------------|
| **Privileged** | Sans restriction | Workloads système de confiance |
| **Baseline** | Restrictions minimales | Applications traditionnelles |
| **Restricted** | Fortement restreint | Workloads critiques de sécurité |

### Labels PSA sur les namespaces

```yaml
metadata:
  labels:
    # Mode d'application (enforce/audit/warn)
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
    
    # Version du standard
    pod-security.kubernetes.io/enforce-version: v1.25
```

### Exemples de configurations de sécurité

#### Restricted (niveau maximal)

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
  seccompProfile:
    type: RuntimeDefault
```

## 🛠 Commandes utiles

### Déploiement et gestion

```bash
# Appliquer tous les manifestes PSA/PSS
kubectl apply -R -f PSA-PSS

# Déployer un namespace spécifique
kubectl apply -f PSA-PSS/01-namespaces/ns-baseline.yaml

# Mettre à jour un déploiement
kubectl apply -f PSA-PSS/02-deployments/deployment-baseline.yaml
```

### Inspection et debugging

```bash
# Vérifier le statut d'un déploiement
kubectl describe deployment baseline-deployment -n baseline-namespace

# Consulter les événements d'un namespace
kubectl get events -n baseline-namespace

# Afficher les logs d'un pod
kubectl logs -n baseline-namespace -l app=baseline-app

# Vérifier les violations PSA
kubectl get events -A | grep "Forbidden"
```

### Nettoyage

```bash
# Supprimer tous les déploiements PSA/PSS
kubectl delete -R -f PSA-PSS

# Supprimer le déploiement Minikube
kubectl delete -f minikube/

# Détruire l'infrastructure Terraform
terraform destroy
```

## 🔍 Troubleshooting

### Le pod est rejeté par PSA

**Symptôme** : Pod en statut `CreateContainerConfigError` ou événement "Forbidden"

**Solution** :
```bash
# Vérifier les événements du namespace
kubectl get events -n <namespace>

# Vérifier les labels PSA du namespace
kubectl get namespace <namespace> --show-labels

# Ajuster le securityContext du pod selon le niveau requis
```

### Le déploiement ne démarre pas

```bash
# Vérifier le statut du déploiement
kubectl describe deployment <deployment-name> -n <namespace>

# Vérifier les pods
kubectl get pods -n <namespace>

# Consulter les logs
kubectl logs -n <namespace> <pod-name>
```

### Terraform ne se connecte pas au cluster

```bash
# Vérifier la validité du kubeconfig
kubectl cluster-info

# Vérifier le chemin dans main.tf
# Doit pointer vers le bon fichier kubeconfig.yaml

# Régénérer le kubeconfig si nécessaire
minikube update-context
```