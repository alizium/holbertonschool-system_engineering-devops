# 2. Infra sécurisée, chiffrée et monitorée

![Diagram – Secured and monitored web infrastructure](./diagrams/2.png)

## Ajouts demandés
- **3 firewalls** : périphérie (edge), couche web/app, couche base de données.  
- **1 certificat SSL** : servir **www.foobar.com** en **HTTPS**.  
- **3 agents de monitoring** : collecte (Sumo Logic, Datadog, Prometheus, etc.).

## Pourquoi chaque ajout
- **Firewalls** :
  - **FW #1 (edge)** : n’autorise **que** 80/443 vers le **LB** depuis Internet.  
  - **FW #2 (web/app)** : autorise **uniquement** le trafic **LB → Nginx/App**.  
  - **FW #3 (DB)** : autorise **uniquement** **App → MySQL (3306)** ; DB non exposée.  
- **HTTPS (certificat TLS)** : **confidentialité**, **intégrité**, **authenticité** ; protège identifiants, cookies, PII.  
- **Monitoring** : **métriques**, **logs**, **traces** → tableaux de bord et **alertes** (SLO).

## À quoi servent les firewalls
Contrôler les flux réseau et **segmenter** par couches ; réduire la surface d’attaque et les mouvements latéraux.

## Pourquoi servir en HTTPS
Empêcher les attaques **MITM**, protéger les données en transit, améliorer la confiance et la conformité.

## À quoi sert le monitoring
Donner de la **visibilité** : disponibilité, latences, taux d’erreur, ressources, signaux de sécurité, **capacity planning**.

## Comment la collecte fonctionne
Des **agents** envoient (de façon sécurisée) les métriques (CPU, RAM, QPS, latence), **logs** (Nginx/HAProxy/MySQL) et traces vers la plateforme de monitoring.

## QPS du serveur web
1) Activer les **access logs** Nginx (ou `stub_status`).  
2) Configurer l’agent pour **parser/scraper** ces sources.  
3) Calculer les **requêtes/seconde** et publier une métrique (exemple : `nginx.requests_per_second`) avec des **tags** (hôte, route…).



- **TLS terminé au LB** : le trafic **LB → web/app** est en clair ; préférer le **re-chiffrement interne** si nécessaire.  
- **Un seul MySQL en écriture** : goulot d’étranglement et **SPOF** ; penser **failover**/multi-primaire (avec prudence) ou **sharding**.  
- **Nœuds “tout-en-un”** (web+app+db identiques) : surface d’attaque et pannes en cascade ; mieux vaut **séparer les couches** et appliquer le **moindre privilège**.
