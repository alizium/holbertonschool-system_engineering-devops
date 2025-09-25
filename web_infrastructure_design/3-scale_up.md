# 3. Scale up (HA du LB + séparation des couches)

![Diagram – Scale up](./diagrams/3.png)

## Ajouts demandés
- **1 serveur** supplémentaire.  
- **1 HAProxy** supplémentaire, **clusterisé** avec l’existant (VIP via VRRP/Keepalived).  
- **Séparation par composants** : serveurs **Web** dédiés (Nginx), **App** dédiés (stateless), **DB** dédiée.

## Pourquoi ces ajouts
- **Cluster de LB avec VIP** : supprime le **SPOF d’entrée** ; bascule automatique si un LB tombe.  
- **Séparation des couches** :
  - **Web dédiés** : TLS, statique, cache ; isolés des crashs applicatifs ; reload gracieux.  
  - **App dédiés (stateless)** : **scalabilité horizontale** ; déploiements **rolling** / **blue-green** avec peu/pas de downtime.  
  - **DB dédiée** : tuning, sauvegardes, réplication (Primaire + Réplica), sécurité renforcée.  
- **Scalabilité indépendante** : on peut ajouter des **Web**, des **App** ou des **Réplicas DB** selon le besoin.  
- **Observabilité et sécurité** améliorées : métriques et ACL **par rôle**.
