# Cupcake Factory - Projet DevOps

Cupcake Factory est une application web de gestion (CRUD) en PHP et MariaDB, déployée sur un cluster Kubernetes haute disponibilité que j'ai construit et automatisé de A à Z. Toute l'infrastructure est décrite en code (Terraform et Ansible) et se reconstruit automatiquement avec un pipeline GitLab CI : le projet est entièrement reproductible.

## Contexte

Projet réalisé seule dans le cadre de ma formation DevOps (RNCP, niveau 6). Il m'a servi de fil rouge pour le mémoire et la soutenance.

## Objectif

Démontrer que je sais concevoir, déployer, superviser et exploiter une infrastructure complète : cluster kubeadm avec 3 masters et 2 workers sur Proxmox, infrastructure décrite en code avec Terraform et Ansible, déploiement continu avec GitLab CI et Argo CD, supervision avec Prometheus et Grafana, sauvegardes avec Garage et Velero.

Le code source est hébergé sur GitLab et n'est pas public. Je le présente volontiers en entretien.

## Stack technique

| Domaine | Outils et versions |
|---|---|
| Cluster | Kubernetes 1.35 installé avec kubeadm, containerd, Calico 3.32 (opérateur Tigera) |
| Haute disponibilité | 3 masters, HAProxy et Keepalived (adresse virtuelle), 2 workers |
| Entrée du trafic et TLS | Traefik (chart 40.3, NodePort), cert-manager 1.21 (Let's Encrypt, validation DNS-01 via Cloudflare) |
| GitOps | Argo CD 3.4 (ApplicationSets, synchronisation automatique), Sealed Secrets |
| Infrastructure as Code | Terraform (provider bpg/proxmox 0.111), Ansible (15 rôles) |
| CI/CD | GitLab CI, GitLab Runner sur une VM dédiée |
| Supervision | kube-prometheus-stack (chart 86.2), Grafana, rétention des métriques de 15 jours |
| Sauvegarde | Velero (chart 12.1) et Garage 2.3 (stockage compatible S3) |
| Application | PHP-FPM, nginx, MariaDB 12.3 |

## Architecture

![Architecture du cluster](1-architecture-cluster.png)

Cluster Kubernetes haute disponibilité installé avec kubeadm sur Proxmox : 3 masters et 2 workers.

- **Plan de contrôle** : le cluster est initialisé avec un `control-plane-endpoint` qui pointe vers une adresse virtuelle. Keepalived (protocole VRRP) la fait flotter entre les 3 masters, et HAProxy (mode TCP, algorithme leastconn, avec contrôle de santé) répartit les requêtes vers les API servers des masters. Le cluster reste administrable si l'un d'eux tombe.
- **Workers** : sur le premier tournent l'application (PHP et nginx) et la supervision (Prometheus et Grafana) ; sur le second, la base MariaDB avec son stockage persistant.
- **Machines dédiées** : le GitLab Runner et la VM de sauvegarde (Garage) tournent hors du cluster.

## Flux d'accès

![Flux d'accès](2-flux-acces.png)

Le visiteur passe par Cloudflare (DNS). Les ports 80 et 443 de l'hôte Proxmox sont redirigés (iptables) vers les ports NodePort de Traefik sur un worker. Traefik applique un middleware de limitation de débit (10 requêtes par seconde en moyenne, rafale de 20), puis envoie les requêtes à nginx, qui les transmet en FastCGI à PHP-FPM, lequel interroge MariaDB. Les certificats TLS sont émis et renouvelés automatiquement par cert-manager. Les interfaces d'administration (Argo CD et Grafana) sont protégées par une authentification basique.

## Pipeline d'infrastructure

![Pipeline d'infrastructure](3-pipeline-infra.png)

Pipeline GitLab CI qui construit toute l'infrastructure, en 8 étapes : validate (terraform fmt et validate), security (gitleaks pour détecter les secrets), lint (ansible-lint), plan, apply, configure, puis les étapes de destruction. Terraform crée les VM par clonage d'un template (firmware UEFI, machine q35, cloud-init, agent QEMU) ; Ansible installe et configure tout le reste grâce à 15 rôles : système, kubeadm, haute disponibilité, Calico, Traefik, cert-manager, Argo CD, supervision, sauvegarde et runner. Les étapes apply, configure et destruction sont déclenchées manuellement. Le résultat en bas montre les 5 nœuds en état Ready.

## Pipeline de l'application

![Pipeline de l'application](4-pipeline-app.png)

Pipeline GitLab CI propre à l'application, en 9 étapes. Les vérifications : gitleaks (détection de secrets), psalm_sast (failles de sécurité du code PHP), lint_php (norme PSR-12), lint_yaml, lint_helm (validité des trois charts Helm : mariadb, nginx, php) et les tests unitaires PHP avec PHPUnit. Ensuite, build construit les images Docker php et nginx. Run démarre les trois conteneurs sur un réseau temporaire avec des mots de passe aléatoires, attend que MariaDB soit prête grâce à son healthcheck et vérifie que l'application répond sans erreur. Push envoie les images dans le registre GitLab, étiquetées avec le hash court du commit, pour qu'une version soit toujours identifiable. Le déploiement est automatique en dev, et lancé manuellement en staging puis en production.

## Déploiement continu avec Argo CD

![Argo CD](5-argocd.png)

Le déploiement suit le principe GitOps : le pipeline ne touche jamais au cluster. Il modifie le tag de l'image dans l'ApplicationSet du dépôt Git, puis pousse le changement avec le message `[skip ci]` pour ne pas relancer le pipeline. Argo CD détecte le changement et synchronise l'environnement concerné.

- **Trois environnements** (dev, staging, production) générés par un seul ApplicationSet avec un générateur en liste.
- **Synchronisation automatique** avec `prune` (suppression des ressources retirées de Git) et `selfHeal` (retour à l'état décrit dans Git si quelqu'un modifie le cluster à la main).
- **Secrets** : les mots de passe sont chiffrés avec Sealed Secrets. Seule la version chiffrée est enregistrée dans Git, et seul le contrôleur du cluster peut la déchiffrer.

Toutes les applications (PHP, nginx, MariaDB en dev, staging et prod, plus les composants du cluster) sont en état Healthy et Synced.

## Résilience de l'application

- **Autoscaling** : PHP et nginx ont chacun un HorizontalPodAutoscaler (de 1 à 3 réplicas, seuil de 50 % de CPU).
- **Ressources** : chaque conteneur a des requests et des limits (par exemple 100m de CPU et 128 Mi de mémoire en requests pour PHP), pour éviter qu'un pod ne monopolise un nœud.
- **Sondes** : readiness et liveness probes sur PHP et MariaDB, et startup probe sur MariaDB, pour que Kubernetes n'envoie du trafic qu'à des pods prêts et redémarre ceux qui sont bloqués.
- **Base de données** : MariaDB est un StatefulSet avec un volume persistant de 6 Gio.

## Supervision

![Grafana](6-grafana.png)

Tableau de bord Grafana alimenté par Prometheus (kube-prometheus-stack) : nombre de pods par namespace, mémoire par environnement, espace disque par nœud, santé des nœuds, requêtes HTTP et erreurs 4xx et 5xx vues par Traefik, grâce à un ServiceMonitor. Prometheus conserve les métriques 15 jours, avec une limite de 6 Go.

Le tableau de bord est reproductible : il est décrit dans un fichier JSON versionné dans Git et déployé automatiquement par Ansible (ConfigMap chargée par Grafana). Si le cluster est détruit puis reconstruit, le même dashboard réapparaît sans aucune configuration manuelle.

## Sauvegarde et reprise après sinistre

Velero sauvegarde chaque jour les objets Kubernetes et le dump de la base MariaDB vers un bucket Garage (stockage compatible S3), hébergé sur une VM dédiée, en dehors du cluster.

- **RPO (perte de données maximale acceptée) : 1 jour.** Une sauvegarde est faite chaque jour, donc au pire je perds les données d'une journée.
- **RTO (temps pour remettre le service en route) : environ 1 h 30.**

En cas de sinistre, je reconstruis le cluster avec le pipeline, puis je restaure les données depuis la sauvegarde.

## Limites et améliorations

Le projet est fonctionnel de bout en bout, mais je connais ses limites et voici comment je les ferais évoluer.

| Limite actuelle | Amélioration envisagée |
|---|---|
| La base MariaDB tourne sur un seul worker (nodeSelector). Je compense par des sauvegardes quotidiennes (RPO de 1 jour, RTO d'environ 1 h 30). | Répliquer la base ou utiliser un stockage répliqué, avec des workers supplémentaires. |
| Tout le cluster, et la VM de sauvegarde, tournent sur un seul hôte Proxmox : une panne de l'hôte arrête tout. | Répartir les nœuds sur plusieurs hôtes, et placer les sauvegardes sur une machine distincte. |
| Seuls les pods PHP et nginx s'adaptent à la charge (HPA). Le nombre de nœuds est fixe. | Ajouter un autoscaling des nœuds. |
| Traefik, cert-manager, la supervision et Velero sont installés par Ansible, pas par Argo CD : ils ne bénéficient pas de sa correction automatique (selfHeal). | Les placer sous Argo CD. |
| Le master principal est défini dans la configuration (`k8s_primary_master`). | Le choisir automatiquement. |
| Les scans de vulnérabilités Grype sont écrits dans le pipeline mais désactivés. | Les réactiver, avec un échec en cas de faille de niveau High. |
| Aucune NetworkPolicy : tous les pods peuvent communiquer entre eux dans le cluster. | Cloisonner le réseau, par exemple pour que seul PHP puisse joindre MariaDB. |

## L'application

![Application Cupcake Factory](7-application.png)

Cupcake Factory : liste des ingrédients d'une pâtisserie avec recherche, tri, ajout, modification et suppression.
