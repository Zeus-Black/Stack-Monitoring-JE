# Stack Monitoring - Prometheus + Grafana + cAdvisor + Node Exporter

Une stack complète de monitoring pour infrastructure Docker avec exposition web via reverse proxy.

## Vue d'ensemble

Le monitoring d'infrastructure est essentiel pour maintenir des services fiables et performants. Cette stack permet de surveiller complètement votre infrastructure en temps réel avec une approche professionnelle.

### Composants de la stack

**Prometheus** : Base de données time-series pour la collecte et le stockage des métriques
Prometheus fonctionne selon un modèle "pull" : il va activement chercher les métriques sur les différents endpoints toutes les 15 secondes par défaut. Il stocke ces données dans une base de données optimisée pour les séries temporelles (TSDB) et offre un langage de requête puissant (PromQL) pour interroger ces données.

**Grafana** : Interface web pour la visualisation et la création de dashboards
Grafana est l'interface utilisateur qui transforme les données brutes de Prometheus en graphiques, tableaux et alertes visuelles. Il permet de créer des dashboards personnalisés et de partager des vues d'ensemble avec différents niveaux de détail selon les besoins des équipes.

**Node Exporter** : Collecte des métriques système (CPU, mémoire, disque, réseau)
Node Exporter est un agent qui s'exécute sur le serveur et expose les métriques système du noyau Linux sous forme d'endpoints HTTP que Prometheus peut scraper. Il collecte plus de 100 métriques différentes sur l'état du système d'exploitation.

**cAdvisor** : Collecte des métriques des conteneurs Docker
cAdvisor (Container Advisor) de Google analyse automatiquement les ressources utilisées par chaque conteneur Docker. Il fournit des métriques détaillées sur l'utilisation CPU, mémoire, réseau et stockage de chaque conteneur, permettant un monitoring granulaire des applications containerisées.

## Architecture

```
┌─────────────────┐    ┌──────────────┐    ┌─────────────┐
│   Node Export   │───▶│  Prometheus  │───▶│   Grafana   │
└─────────────────┘    └──────────────┘    └─────────────┘
┌─────────────────┐           │                    │
│    cAdvisor     │───────────┘                    │
└─────────────────┘                                │
                                                   │
┌─────────────────┐                                │
│ Reverse Proxy   │◀───────────────────────────────┘
│ (Nginx)         │
└─────────────────┘
```

## Architecture

```
┌─────────────────┐    ┌──────────────┐    ┌─────────────┐
│   Node Export   │───▶│  Prometheus  │───▶│   Grafana   │
└─────────────────┘    └──────────────┘    └─────────────┘
┌─────────────────┐           │                    │
│    cAdvisor     │───────────┘                    │
└─────────────────┘                                │
                                                   │
┌─────────────────┐                                │
│ Reverse Proxy   │◀───────────────────────────────┘
│ (Nginx)         │
└─────────────────┘
```

### Flux de données détaillé

**Étape 1 : Collecte des métriques**
Node Exporter et cAdvisor fonctionnent comme des "exporters" - ils collectent des données système et les exposent sur des endpoints HTTP au format que Prometheus comprend. Node Exporter lit les fichiers /proc et /sys du système Linux pour extraire les métriques système, tandis que cAdvisor interroge l'API Docker pour obtenir les statistiques des conteneurs.

**Étape 2 : Scraping par Prometheus**
Prometheus interroge régulièrement (toutes les 15 secondes par défaut) ces endpoints pour récupérer les métriques. Il ajoute des labels automatiquement (timestamp, job name, instance) et stocke tout dans sa base de données time-series. Cette base est optimisée pour des insertions rapides et des requêtes temporelles efficaces.

**Étape 3 : Visualisation dans Grafana**
Grafana se connecte à Prometheus comme source de données et utilise PromQL pour construire des requêtes complexes. Les dashboards transforment ces requêtes en graphiques en temps réel, permettant d'analyser les tendances, détecter les anomalies et créer des alertes visuelles.

**Étape 4 : Exposition web sécurisée**
Un reverse proxy (nginx) agit comme point d'entrée unique depuis internet. Il route les requêtes vers Grafana et Prometheus tout en ajoutant une couche de sécurité (SSL, authentification, limitation de débit). Cela évite d'exposer directement les ports des applications sur internet.

## Installation

### Prérequis

- Docker et Docker Compose installés
- Ports disponibles : 3000, 8080, 9090, 9100

### Structure des fichiers

```
monitoring-stack/
├── docker-compose.yml
├── prometheus/
│   └── prometheus.yml
└── README.md
```

### Installation détaillée

**Étape 1 : Préparation de l'environnement**
```bash
# Créer le répertoire de projet
mkdir monitoring-stack && cd monitoring-stack

# Créer la structure nécessaire
mkdir -p prometheus
```

Cette structure sépare la configuration Prometheus du reste pour faciliter la maintenance et les modifications futures.

**Étape 2 : Configuration des fichiers**
Vous devez créer deux fichiers principaux :
- `docker-compose.yml` : Définit tous les services et leurs relations
- `prometheus/prometheus.yml` : Configure quelles métriques collecter et à quelle fréquence

**Étape 3 : Vérification des prérequis**
```bash
# Vérifier que Docker fonctionne
docker --version
docker compose --version

# Vérifier que les ports sont libres
netstat -tlnp | grep -E ':(3000|8080|9090|9100)\s'
```

Si des ports sont occupés, vous devrez soit arrêter les services existants, soit modifier les ports dans le docker-compose.yml.

**Étape 4 : Démarrage et vérification**
```bash
# Démarrer en mode détaché (arrière-plan)
docker compose up -d

# Vérifier que tous les conteneurs sont démarrés
docker compose ps

# Suivre les logs en temps réel pour détecter d'éventuels problèmes
docker compose logs -f
```

La commande `docker compose ps` doit montrer tous les services avec le statut "Up". Si un service montre "Exit" ou "Restarting", consultez ses logs avec `docker compose logs <service_name>`.

## Configuration Docker Compose

### docker-compose.yml

```yaml
version: '3.9'

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"
    restart: unless-stopped
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=15d'
      - '--web.enable-lifecycle'
    networks:
      - monitoring

  node-exporter:
    image: prom/node-exporter:latest
    container_name: node-exporter
    pid: host
    restart: unless-stopped
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.rootfs=/rootfs'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)'
    networks:
      - monitoring

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: cadvisor
    privileged: true
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    ports:
      - "8080:8080"
    restart: unless-stopped
    devices:
      - /dev/kmsg:/dev/kmsg
    networks:
      - monitoring

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=your_secure_password
      - GF_USERS_ALLOW_SIGN_UP=false
      - GF_SERVER_DOMAIN=your-domain.com
    restart: unless-stopped
    networks:
      - monitoring

volumes:
  prometheus-data:
  grafana-data:

networks:
  monitoring:
    driver: bridge
```

### Explications techniques détaillées

**Node Exporter avec pid: host**
Le paramètre `pid: host` est crucial car il permet au conteneur Node Exporter d'accéder à l'espace de noms des processus (PID namespace) du système hôte plutôt qu'à son propre espace isolé. Sans cette configuration, Node Exporter ne verrait que ses propres processus containerisés et ne pourrait pas collecter les métriques des processus système réels. C'est pourquoi vous voyez aussi les volumes `/proc`, `/sys` et `/` montés - ils donnent accès aux interfaces du kernel Linux où sont exposées les statistiques système.

**cAdvisor avec privileged: true**
Le mode privileged est nécessaire car cAdvisor doit accéder aux cgroups (control groups) du kernel Linux qui contiennent les statistiques de performance des conteneurs. Les cgroups sont un mécanisme du kernel qui limite et isole l'utilisation des ressources (CPU, mémoire, I/O) des processus. Sans les privilèges élevés, cAdvisor ne peut pas lire ces informations système critiques. Le montage de `/var/lib/docker/` permet également d'accéder aux métadonnées Docker pour corréler les métriques avec les noms des conteneurs.

**Volumes persistants**
Les volumes `prometheus-data` et `grafana-data` utilisent le driver local de Docker qui stocke les données sur le système de fichiers de l'hôte. Cela garantit que :
- Les métriques historiques de Prometheus survivent aux redémarrages
- Les dashboards et configurations Grafana sont conservés
- Les données ne sont pas perdues lors des mises à jour d'images

**Configuration réseau**
Le réseau `monitoring` isole tous les services de monitoring du réseau Docker par défaut. Cela améliore la sécurité en empêchant d'autres conteneurs d'accéder directement aux services de monitoring. Les services peuvent se référencer par leur nom (ex: `prometheus:9090`) grâce à la résolution DNS automatique de Docker.

**Retention et performance Prometheus**
Le paramètre `--storage.tsdb.retention.time=15d` limite la rétention des données pour contrôler l'utilisation disque. Prometheus stocke les données dans des blocs compressés, et cette rétention affecte directement l'espace disque requis. Le paramètre `--web.enable-lifecycle` permet de recharger la configuration sans redémarrer le conteneur via l'API REST.

## Configuration Prometheus

### prometheus/prometheus.yml

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    monitor: 'production'

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus:9090']
    scrape_interval: 5s
    metrics_path: /metrics

  - job_name: 'node-exporter'
    static_configs:
      - targets: ['node-exporter:9100']
    scrape_interval: 15s
    metrics_path: /metrics

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
    scrape_interval: 15s
    metrics_path: /metrics
```

### Comprendre la configuration Prometheus en détail

**scrape_interval et evaluation_interval**
Le `scrape_interval` de 15 secondes définit la fréquence de collecte des métriques. C'est un équilibre entre précision du monitoring et charge système :
- Plus court (5s) : Détection plus rapide des problèmes mais plus de charge CPU/réseau
- Plus long (30s) : Moins de charge mais détection plus lente des incidents

L'`evaluation_interval` détermine la fréquence d'évaluation des règles d'alerte. Il est généralement identique au scrape_interval pour éviter les décalages temporels.

**external_labels**
Ces labels sont ajoutés à toutes les métriques pour identifier l'environnement ou le cluster. Ils sont particulièrement utiles dans des architectures multi-clusters ou lors de fédération Prometheus.

**jobs et targets**
Chaque `job_name` représente un type de service à monitorer :

**Job 'prometheus'** : Prometheus se monitore lui-même pour détecter ses propres problèmes de performance. Le scrape_interval plus court (5s) permet une détection rapide des problèmes internes.

**Job 'node-exporter'** : Collecte les métriques système de base. L'endpoint `/metrics` expose plus de 100 métriques différentes incluant CPU, mémoire, disque, réseau, et statistiques kernel.

**Job 'cadvisor'** : Spécialisé dans le monitoring des conteneurs Docker. Il expose des métriques par conteneur avec des labels permettant de filtrer par nom, image, ou autres métadonnées Docker.

**Résolution des noms**
L'utilisation de noms de conteneurs (`prometheus:9090`) plutôt que d'adresses IP fonctionne grâce au système DNS intégré de Docker. Chaque service dans le réseau `monitoring` peut résoudre les autres services par leur nom.

### Types de métriques et leur utilisation

**Métriques Node Exporter expliquées**

`node_cpu_seconds_total` : Compteur qui s'incrémente constamment
- Mode "user" : Temps passé à exécuter du code utilisateur
- Mode "system" : Temps passé dans les appels système kernel  
- Mode "idle" : Temps d'inactivité du CPU
- Mode "iowait" : Temps passé à attendre les I/O disque

Pour calculer l'utilisation CPU, on utilise la fonction `rate()` qui calcule le taux de croissance par seconde sur une période donnée.

`node_memory_*_bytes` : Métriques mémoire du système
- `MemTotal` : Mémoire physique totale
- `MemAvailable` : Mémoire réellement disponible (inclut cache libérable)
- `MemFree` : Mémoire complètement libre (peut être faible même sur système sain)

`node_filesystem_*_bytes` : Métriques de stockage par point de montage
- Permet de surveiller l'espace disque par partition
- Inclut les systèmes de fichiers temporaires qu'il faut souvent exclure

**Métriques cAdvisor expliquées**

`container_cpu_usage_seconds_total` : Temps CPU total utilisé par chaque conteneur
- Similaire aux métriques node mais par conteneur
- Permet d'identifier les conteneurs gourmands en CPU

`container_memory_usage_bytes` : Utilisation mémoire instantanée par conteneur
- N'inclut pas le cache disque partagé
- Important pour détecter les fuites mémoire dans les applications

`container_network_*_bytes_total` : Trafic réseau par conteneur et par interface
- Permet de tracer les flux réseau des applications
- Utile pour détecter les anomalies de communication

Ces métriques incluent des labels riches (`name`, `image`, `id`) permettant des requêtes très granulaires dans Grafana.

## Configuration Grafana

### Accès initial

```
URL : http://localhost:3000
Utilisateur : admin
Mot de passe : your_secure_password (défini dans docker-compose.yml)
```

### Ajouter Prometheus comme source de données

La configuration de la source de données est une étape critique qui établit la communication entre Grafana et Prometheus.

**Processus détaillé :**

1. **Accès à l'interface** : Aller dans **Settings** → **Data Sources**
2. **Ajouter une source** : Cliquer sur **Add data source**
3. **Sélection du type** : Choisir **Prometheus** dans la liste des sources disponibles
4. **Configuration réseau** :
   - **Name** : `Prometheus` (ce nom apparaîtra dans les dashboards)
   - **URL** : `http://prometheus:9090` (crucial : utiliser le nom du service Docker)
   - **Access** : `Server (default)` (Grafana fait les requêtes depuis son conteneur)
5. **Test de connectivité** : Cliquer sur **Save & Test**

**Point critique sur l'URL :**
L'URL `http://prometheus:9090` utilise le nom du service Docker, pas `localhost`. C'est parce que Grafana s'exécute dans son propre conteneur avec son propre espace réseau. Dans cet espace, `localhost` fait référence au conteneur Grafana lui-même, pas au système hôte. Le nom `prometheus` est résolu par le DNS interne de Docker vers l'adresse IP du conteneur Prometheus dans le réseau `monitoring`.

**Vérification de la configuration :**
Si le test échoue, vérifiez que :
- Les deux conteneurs sont dans le même réseau Docker
- Prometheus est bien démarré et accessible
- Aucun firewall ne bloque la communication inter-conteneurs

### Dashboards recommandés avec explications détaillées

L'import de dashboards pré-configurés accélère considérablement la mise en place du monitoring. Ces dashboards sont maintenus par la communauté et régulièrement mis à jour.

#### Node Exporter Full (ID: 1860)
**Créé par** : La communauté Grafana, régulièrement mis à jour
**Niveau** : Dashboard de référence pour le monitoring système Linux

**Sections principales du dashboard :**

**Vue d'ensemble système** :
- Uptime et informations de base (OS, kernel, architecture)
- Load average sur 1, 5 et 15 minutes avec seuils d'alerte colorés
- Nombre de processus et leur répartition par état

**Monitoring CPU détaillé** :
- Graphique temporel d'utilisation CPU par core avec code couleur
- Répartition user/system/idle/iowait en pourcentages
- Détection automatique du nombre de cores disponibles
- Mode d'affichage empilé pour voir la charge globale

**Analyse mémoire avancée** :
- Distinction entre mémoire utilisée, cache, buffers et libre
- Calcul de la mémoire réellement disponible (différent de la mémoire libre)
- Utilisation swap avec alertes en cas de forte utilisation
- Graphiques en pourcentage et en valeurs absolues

**Monitoring stockage** :
- Liste de tous les points de montage avec utilisation en pourcentage
- Alerte visuelle quand l'espace libre descend sous 10%
- Exclusion automatique des systèmes de fichiers temporaires
- Prédiction de remplissage basée sur les tendances

**Surveillance réseau** :
- Trafic par interface réseau (RX/TX) en bits/seconde
- Détection automatique des interfaces actives
- Graphiques séparés pour le trafic entrant et sortant
- Possibilité de zoomer sur des périodes spécifiques

**Utilité pratique :**
Ce dashboard permet de détecter rapidement les goulots d'étranglement système et de planifier les montées en charge. Les seuils d'alerte intégrés utilisent des bonnes pratiques établies.

#### Docker Container & Host Metrics (ID: 10619)
**Spécialisé** : Monitoring Docker avec corrélation host/conteneurs

**Vue conteneurs** :
- Table de tous les conteneurs avec statut en temps réel
- Utilisation CPU et mémoire par conteneur avec barres de progression
- Compteur de redémarrages pour identifier les conteneurs instables
- Filtrage par nom de conteneur ou image

**Analyse des performances** :
- Top 10 des conteneurs consommant le plus de ressources
- Comparaison entre limites configurées et utilisation réelle
- Détection des conteneurs qui approchent leurs limites mémoire
- Historique des pics de performance

**Monitoring réseau par conteneur** :
- Trafic entrant/sortant par conteneur
- Identification des conteneurs générant le plus de trafic réseau
- Détection d'anomalies dans les communications

**Utilité :** Essentiel pour optimiser l'allocation des ressources Docker et identifier les applications problématiques dans un environnement multi-conteneurs.

#### cAdvisor exporter (ID: 14282)
**Focus** : Métriques Docker très granulaires via cAdvisor

**Métriques filesystem avancées** :
- I/O disque par conteneur (lectures/écritures par seconde)
- Utilisation de l'espace disque par conteneur
- Performance des volumes Docker montés

**Analyse réseau détaillée** :
- Paquets transmis/reçus par conteneur
- Erreurs réseau et paquets perdus
- Utilisation de la bande passante par protocole

**Métriques système par conteneur** :
- Utilisation détaillée du CPU par conteneur avec breakdown par mode
- Cache et buffers utilisés par chaque conteneur
- Métriques de throttling CPU

**Utilité :** Pour un debugging avancé des performances des conteneurs et l'optimisation fine des ressources allouées.

#### Prometheus 2.0 Overview (ID: 2)
**Objectif** : Monitoring de Prometheus lui-même (meta-monitoring)

**Performance de Prometheus** :
- Nombre de targets scrapées et leur statut (up/down)
- Durée moyenne des scrapes par job
- Taux d'erreur de scraping avec détail par target

**Utilisation des ressources** :
- Consommation mémoire de Prometheus avec breakdown par composant
- Taille de la base de données TSDB et croissance
- Performance des requêtes PromQL (latence, débit)

**Santé opérationnelle** :
- Uptime de Prometheus et derniers redémarrages
- Configuration reload et erreurs
- Alertes générées et leur état

**Utilité :** Assurer que Prometheus lui-même fonctionne optimalement et peut gérer la charge de monitoring. Critique pour les environnements de production.

### Processus d'import détaillé

**Méthode graphique (recommandée) :**
```bash
1. Dans Grafana, cliquer sur "+" dans le menu latéral
2. Sélectionner "Import"
3. Dans le champ "Import via grafana.com", entrer l'ID (ex: 1860)
4. Cliquer "Load"
5. Vérifier le nom du dashboard et sélectionner la datasource "Prometheus"
6. Ajuster les paramètres si nécessaire (nom, dossier, UID)
7. Cliquer "Import"
```

**Vérification post-import :**
- Vérifier que toutes les variables du dashboard sont correctement configurées
- S'assurer que les panels affichent des données (pas de "No data")
- Tester les filtres temporels et les variables de templating
- Vérifier que les seuils d'alerte sont adaptés à votre environnement

## Configuration du reverse proxy avec Nginx

### Installation et configuration Nginx

```bash
# Installation Nginx
sudo apt update
sudo apt install nginx

# Configuration pour Grafana
sudo nano /etc/nginx/sites-available/grafana
```

### Configuration Nginx pour Grafana

```nginx
server {
    listen 80;
    server_name grafana.your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket support pour Grafana Live
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### Configuration Nginx pour Prometheus

```nginx
server {
    listen 80;
    server_name prometheus.your-domain.com;

    location / {
        proxy_pass http://localhost:9090;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Activation des sites

```bash
# Activer les configurations
sudo ln -s /etc/nginx/sites-available/grafana /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/prometheus /etc/nginx/sites-enabled/

# Tester la configuration
sudo nginx -t

# Redémarrer Nginx
sudo systemctl restart nginx

# Configurer le démarrage automatique
sudo systemctl enable nginx
```

### SSL avec Let's Encrypt (optionnel)

```bash
# Installation Certbot
sudo apt install certbot python3-certbot-nginx

# Obtenir les certificats
sudo certbot --nginx -d grafana.your-domain.com
sudo certbot --nginx -d prometheus.your-domain.com

# Renouvellement automatique
sudo crontab -e
# Ajouter : 0 12 * * * /usr/bin/certbot renew --quiet
```

## Requêtes Prometheus utiles

### Métriques système

```promql
# Utilisation CPU globale
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Utilisation mémoire en pourcentage
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Utilisation disque par partition
100 - ((node_filesystem_avail_bytes * 100) / node_filesystem_size_bytes)

# Trafic réseau (bytes/sec)
rate(node_network_receive_bytes_total[5m])
rate(node_network_transmit_bytes_total[5m])
```

### Métriques Docker

```promql
# Top 5 conteneurs consommant le plus de CPU
topk(5, rate(container_cpu_usage_seconds_total{name!=""}[5m]))

# Utilisation mémoire par conteneur
container_memory_usage_bytes{name!=""}

# Trafic réseau par conteneur
rate(container_network_receive_bytes_total{name!=""}[5m])
```

### Métriques Prometheus

```promql
# Targets up/down
up

# Durée des scrapes
prometheus_target_scrape_duration_seconds

# Taille de la base de données
prometheus_tsdb_symbol_table_size_bytes
```

## Maintenance et opérations

### Gestion des conteneurs

```bash
# Démarrer la stack
docker compose up -d

# Voir les logs
docker compose logs -f

# Redémarrer un service spécifique
docker compose restart grafana

# Arrêter la stack
docker compose down

# Mise à jour des images
docker compose pull
docker compose up -d
```

### Sauvegarde des données

```bash
# Sauvegarde Grafana
docker compose exec grafana tar czf /tmp/grafana-backup.tar.gz /var/lib/grafana
docker cp grafana:/tmp/grafana-backup.tar.gz ./

# Sauvegarde Prometheus
docker compose exec prometheus tar czf /tmp/prometheus-backup.tar.gz /prometheus
docker cp prometheus:/tmp/prometheus-backup.tar.gz ./
```

### Rechargement des configurations

```bash
# Recharger la configuration Prometheus sans redémarrage
curl -X POST http://localhost:9090/-/reload

# Vérifier le statut des targets
curl http://localhost:9090/api/v1/targets
```

## Dépannage

### Prometheus ne collecte pas les métriques

**Vérifications :**

```bash
# Statut des conteneurs
docker compose ps

# Logs Prometheus
docker compose logs prometheus

# Test de connectivité
docker compose exec prometheus curl http://node-exporter:9100/metrics
docker compose exec prometheus curl http://cadvisor:8080/metrics

# Vérifier les targets dans Prometheus
# Aller sur http://localhost:9090/targets
```

**Solutions courantes :**
- Vérifier que les noms de services dans prometheus.yml correspondent aux noms dans docker-compose.yml
- S'assurer que tous les conteneurs sont sur le même réseau Docker
- Vérifier que les ports sont bien exposés

### cAdvisor ne fournit pas de métriques

**Vérifications :**

```bash
# Permissions Docker
sudo ls -la /var/lib/docker/
sudo ls -la /var/run/docker.sock

# Test direct cAdvisor
curl http://localhost:8080/metrics | grep container_

# Vérifier que Docker daemon fonctionne
sudo systemctl status docker
```

**Solutions :**
- Redémarrer le service Docker si nécessaire
- Vérifier que l'utilisateur a les permissions pour accéder à Docker
- S'assurer que les volumes sont correctement montés

### Grafana n'affiche pas de données

**Vérifications :**

```bash
# Test de la datasource
curl http://localhost:3000/api/datasources

# Test des métriques Prometheus
curl "http://localhost:9090/api/v1/query?query=up"

# Vérifier la connectivité Grafana → Prometheus
docker compose exec grafana curl http://prometheus:9090/api/v1/targets
```

**Solutions :**
- Vérifier que la datasource Prometheus est configurée avec la bonne URL
- S'assurer que les deux conteneurs sont sur le même réseau
- Vérifier la plage de temps sélectionnée dans Grafana

### Problèmes de reverse proxy

**Vérifications Nginx :**

```bash
# Statut Nginx
sudo systemctl status nginx

# Test de configuration
sudo nginx -t

# Logs Nginx
sudo tail -f /var/log/nginx/error.log

# Test de connectivité
curl -I http://grafana.your-domain.com
```

**Solutions :**
- Vérifier que les ports 3000 et 9090 sont accessibles localement
- S'assurer que les noms de domaine pointent vers le serveur
- Vérifier la configuration des headers proxy

## Extension de la stack

### Ajouter d'autres exporters

**Nginx Exporter :**

```yaml
# Ajouter dans docker-compose.yml
nginx-exporter:
  image: nginx/nginx-prometheus-exporter:latest
  ports:
    - "9113:9113"
  command:
    - '-nginx.scrape-uri=http://nginx/nginx_status'
  networks:
    - monitoring
```

**PostgreSQL Exporter :**

```yaml
postgres-exporter:
  image: prometheuscommunity/postgres-exporter:latest
  ports:
    - "9187:9187"
  environment:
    DATA_SOURCE_NAME: "postgresql://user:password@postgres:5432/database?sslmode=disable"
  networks:
    - monitoring
```

### Ajouter les nouvelles targets dans Prometheus

```yaml
# Dans prometheus.yml
scrape_configs:
  # ... configurations existantes ...
  
  - job_name: 'nginx'
    static_configs:
      - targets: ['nginx-exporter:9113']
    
  - job_name: 'postgres'
    static_configs:
      - targets: ['postgres-exporter:9187']
```

## Sécurité

### Recommendations de sécurité

**Docker :**
- Ne pas exposer Prometheus et cAdvisor directement sur internet
- Utiliser des mots de passe forts pour Grafana
- Limiter l'accès réseau avec des firewalls appropriés

**Nginx :**
- Configurer SSL/TLS avec des certificats valides
- Utiliser des headers de sécurité appropriés
- Limiter l'accès par IP si nécessaire

**Grafana :**
- Désactiver l'inscription libre (`GF_USERS_ALLOW_SIGN_UP=false`)
- Configurer l'authentification LDAP/OAuth si disponible
- Utiliser des rôles et permissions appropriés pour les utilisateurs

### Configuration SSL avancée pour Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name grafana.your-domain.com;
    
    ssl_certificate /etc/letsencrypt/live/grafana.your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/grafana.your-domain.com/privkey.pem;
    
    # Sécurité SSL
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256';
    ssl_prefer_server_ciphers off;
    
    # Headers de sécurité
    add_header Strict-Transport-Security "max-age=63072000" always;
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

## Optimisations

### Performance Prometheus

```yaml
# Dans docker-compose.yml pour Prometheus
command:
  - '--config.file=/etc/prometheus/prometheus.yml'
  - '--storage.tsdb.path=/prometheus'
  - '--storage.tsdb.retention.time=30d'
  - '--storage.tsdb.retention.size=10GB'
  - '--storage.tsdb.wal-compression'
  - '--web.enable-lifecycle'
  - '--storage.tsdb.min-block-duration=2h'
  - '--storage.tsdb.max-block-duration=2h'
```

### Optimisation mémoire Grafana

```yaml
# Variables d'environnement pour Grafana
environment:
  - GF_DATABASE_MAX_OPEN_CONN=25
  - GF_DATABASE_MAX_IDLE_CONN=25
  - GF_DATABASE_CONN_MAX_LIFETIME=14400
```

Cette stack de monitoring offre une solution complète et évolutive pour surveiller votre infrastructure. Elle peut être facilement étendue avec d'autres composants selon vos besoins spécifiques.
