# Cupcake Factory - Projet DevOps

Cupcake Factory est une application web de gestion (CRUD) en PHP et MariaDB, déployée sur un cluster Kubernetes haute disponibilité que j'ai construit et automatisé de A à Z. Toute l'infrastructure est décrite en code (Terraform et Ansible) et se reconstruit automatiquement avec un pipeline GitLab CI : le projet est entièrement reproductible.

## Contexte

Projet réalisé seule dans le cadre de ma formation DevOps (RNCP, niveau 6). Il m'a servi de fil rouge pour le mémoire et la soutenance.

## Objectif

Démontrer que je sais concevoir, déployer, superviser et exploiter une infrastructure complète : cluster kubeadm avec 3 masters et 2 workers sur Proxmox, infrastructure décrite en code avec Terraform et Ansible, déploiement continu avec GitLab CI et Argo CD, supervision avec Prometheus et Grafana, sauvegardes avec Garage et Velero.

Le code source est hébergé sur GitLab et n'est pas public. Je le présente volontiers en entretien.

## Architecture

![Architecture du cluster](1-architecture-cluster.png)

Cluster Kubernetes haute disponibilité installé avec kubeadm sur Proxmox : 3 masters et 2 workers. HAProxy et Keepalived assurent une adresse virtuelle unique vers les 3 masters, donc le cluster reste administrable si l'un d'eux tombe. Sur le premier worker tournent l'application (PHP et nginx) et la supervision (Prometheus et Grafana) ; sur le second, la base MariaDB avec son stockage persistant. Traefik, cert-manager, Argo CD et Velero complètent l'ensemble. Le GitLab Runner et la VM de sauvegarde (Garage) sont deux machines dédiées.

## Flux d'accès

![Flux d'accès](2-flux-acces.png)

Le visiteur passe par Cloudflare (DNS), puis par Traefik, qui limite le débit à 10 requêtes par seconde. Traefik envoie les requêtes à nginx, qui les transmet en FastCGI à PHP-FPM, lequel interroge MariaDB. Les interfaces d'administration (Argo CD et Grafana) sont protégées par une authentification basique.

## Pipeline d'infrastructure

![Pipeline d'infrastructure](3-pipeline-infra.png)

Pipeline GitLab CI qui construit toute l'infrastructure : vérifications (terraform fmt et validate, gitleaks pour détecter les secrets, ansible-lint), puis plan, apply et configure. Terraform crée les machines, Ansible installe et configure le cluster. Le résultat en bas montre les 5 nœuds en état Ready. Les étapes de destruction sont manuelles.

## Pipeline de l'application

![Pipeline de l'application](4-pipeline-app.png)

Pipeline GitLab CI propre à l'application. Les vérifications : gitleaks (détection de secrets), psalm_sast (failles de sécurité du code PHP), lint_php (norme PSR-12), lint_yaml, lint_helm (validité des trois charts Helm : mariadb, nginx, php) et les tests unitaires PHP avec PHPUnit. Ensuite, build construit les images Docker php et nginx. Run démarre les trois conteneurs sur un réseau temporaire avec des mots de passe aléatoires, attend que MariaDB soit prête et vérifie que l'application répond sans erreur. Push envoie les images dans le registre GitLab. Le déploiement est automatique en dev, et lancé manuellement en staging puis en production.

## Déploiement continu avec Argo CD

![Argo CD](5-argocd.png)

Argo CD déploie les applications à partir du dépôt Git (GitOps) : l'état du cluster suit ce qui est écrit dans Git. Toutes les applications (PHP, nginx, MariaDB en dev, staging et prod, plus les composants du cluster) sont en état Healthy et Synced.

## Supervision

![Grafana](6-grafana.png)

Tableau de bord Grafana alimenté par Prometheus : nombre de pods par namespace, mémoire par environnement, espace disque par nœud, santé des nœuds, requêtes HTTP et erreurs 4xx et 5xx vues par Traefik.

Le tableau de bord est reproductible : il est décrit dans un fichier JSON versionné dans Git et déployé automatiquement par Ansible (ConfigMap chargée par Grafana). Si le cluster est détruit puis reconstruit, le même dashboard réapparaît sans aucune configuration manuelle.

## Sauvegarde et reprise après sinistre

Velero sauvegarde chaque jour les objets Kubernetes et le dump de la base MariaDB vers un bucket Garage (stockage compatible S3), hébergé sur une VM dédiée, en dehors du cluster.

- **RPO (perte de données maximale acceptée) : 1 jour.** Une sauvegarde est faite chaque jour, donc au pire je perds les données d'une journée.
- **RTO (temps pour remettre le service en route) : environ 1 h 30.**

En cas de sinistre, je reconstruis le cluster avec le pipeline, puis je restaure les données depuis la sauvegarde.

Limite connue : la base MariaDB tourne sur un seul worker. Une réplication de la base serait l'évolution naturelle pour réduire encore le RPO.

## L'application

![Application Cupcake Factory](7-application.png)

Cupcake Factory : liste des ingrédients d'une pâtisserie avec recherche, tri, ajout, modification et suppression.
