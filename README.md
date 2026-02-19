# TP06 - Kubernetes : Exposition des services avec Ingress

[cite_start]Ce dépôt contient les fichiers de configuration d'un TP Kubernetes visant à orchestrer et exposer des conteneurs sur internet[cite: 1, 2, 3]. 

## 🎯 Objectifs du TP
* [cite_start]Exposer des services internes vers l'extérieur[cite: 7].
* [cite_start]Utiliser et comprendre les règles `Ingress`[cite: 8].
* [cite_start]Mettre en place un routage par sous-chemin (Fanout)[cite: 132].
* [cite_start]Mettre en place un routage par hôte virtuel (Vhosts) avec le domaine `nip.io`[cite: 132, 134].

## 🛠️ Technologies Utilisées
* **Vagrant & VirtualBox** : Pour provisionner une VM Ubuntu 22.04 avec les prérequis.
* **Minikube** : Pour faire tourner un cluster Kubernetes local.
* **Docker** : Comme driver pour Minikube.
* **Kubernetes (kubectl)** : Pour le déploiement des manifestes.
* [cite_start]**NGINX Ingress Controller** : Le contrôleur Ingress utilisé pour configurer le proxy inverse[cite: 15, 22].

## 📂 Architecture des fichiers
* `Vagrantfile` : Script de création de la VM (installe Docker, Minikube et kubectl automatiquement).
* `nstp.yaml` : Création du Namespace dédié au TP.
* [cite_start]`app1.yaml` / `app2.yaml` : Déploiements (2 réplicas) et Services (ClusterIP) pour deux applications basées sur Nginx[cite: 32, 39, 68].
* [cite_start]`app-ingress-path.yaml` : Règle Ingress pour le routage basé sur les chemins (`/app1` et `/app2`)[cite: 121, 122].
* [cite_start]`app-ingress-vhost.yaml` : Règle Ingress pour le routage basé sur les noms de domaine virtuels[cite: 147].

## 🚀 Comment lancer le projet

**1. Démarrer l'environnement :**
\`\`\`bash
vagrant up
vagrant ssh
\`\`\`

**2. Lancer le cluster et le contrôleur Ingress :**
\`\`\`bash
minikube start -p kubelabs --driver=docker
minikube -p kubelabs addons enable ingress
\`\`\`

**3. Déployer l'infrastructure :**
\`\`\`bash
kubectl apply -f nstp.yaml
kubectl apply -f app1.yaml -n nstp
kubectl apply -f app2.yaml -n nstp
\`\`\`

**4. Appliquer les règles d'exposition (au choix) :**
* Pour le routage par chemin : `kubectl apply -f app-ingress-path.yaml -n nstp`
* Pour le routage par domaine : Éditez d'abord `app-ingress-vhost.yaml` avec l'IP de Minikube (`minikube -p kubelabs ip`), puis lancez `kubectl apply -f app-ingress-vhost.yaml -n nstp`.

**5. Nettoyer le cluster :**
\`\`\`bash
kubectl delete namespace nstp
\`\`\`