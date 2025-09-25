# 0. Pile web simple (un seul serveur)

![Diagram – Simple web stack](./diagrams/0.png)

## Scénario pov utilisateur
1) L’utilisateur saisit **www.foobar.com** dans son navigateur.  
2) Le navigateur interroge le **DNS** pour résoudre le nom en **adresse IP**.  
3) Le DNS retourne un **enregistrement A** : `www.foobar.com → 8.8.8.8`.  
4) Le navigateur ouvre une connexion **TCP/IP** vers 8.8.8.8 (HTTP 80 ou HTTPS 443).  
5) **Nginx** (serveur web) reçoit la requête : sert le **statique** ou **reverse-proxy** vers l’app.  
6) Le **serveur d’application** exécute la logique métier, lit/écrit en **MySQL**, renvoie la réponse via Nginx.

## Éléments exigés
- **Nom de domaine** : `foobar.com` avec un **enregistrement A** `www → 8.8.8.8`.  
- **1 serveur (8.8.8.8)** contenant :
  - **Serveur web** : **Nginx** (HTTP/HTTPS, statique, reverse proxy).
  - **Serveur d’application** : exécute le code.
  - **Fichiers applicatifs** : code base (ex. `/var/www/app`).
  - **Base de données** : **MySQL** (port 3306).

## rôles
- **Qu’est-ce qu’un serveur ?** Machine (physique/VM) qui fournit des services via le réseau.  
- **Rôle du nom de domaine** : lisible par l’humain ; le **DNS** traduit en **IP**.  
- **Type d’enregistrement pour `www`** : **A record** (IPv4) vers `8.8.8.8`.  
- **Rôle du serveur web (Nginx)** : termine HTTP(S), sert le statique, **reverse-proxy** vers l’app.  
- **Rôle du serveur d’application** : exécute la logique métier (API, vues…).  
- **Rôle de la base de données (MySQL)** : persistance et requêtes/transactions.  
- **Communication serveur ↔ utilisateur** : **TCP/IP** (HTTP 80, **HTTPS 443/TLS**).

## Limites de cette architecture
- **SPOF** : un seul serveur → panne = site indisponible.  
- **Maintenance = downtime** : redémarrages (Nginx/app/DB) durant les déploiements.  
- **Pas de montée en charge** : limité par les ressources d’une seule machine.
