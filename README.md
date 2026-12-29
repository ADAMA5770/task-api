# task-api

API REST de gestion de tâches en Java et Spring Boot, avec sa chaîne de livraison : tests, image Docker, déploiement Kubernetes et supervision.

Projet d'étude DevOps de Licence 3 Génie Logiciel (Groupe ISI, Dakar).

## Points d'entrée

| Méthode | Adresse | Rôle |
|---|---|---|
| GET | `/api/tasks` | Lister les tâches |
| POST | `/api/tasks` | Créer une tâche |
| PUT | `/api/tasks/{id}/status?status=DONE` | Changer le statut |
| GET | `/api/tasks/done/count` | Compter les tâches terminées |

L'état de l'application et ses mesures sont sous `/actuator/health` et `/actuator/prometheus`.

## Technique

- Java 17, Spring Boot 3.2, Spring Data JPA, MySQL
- Tests : JUnit et MockMvc, sur une base H2 en mémoire
- GitLab CI/CD : tests, construction, puis publication de l'image Docker
- Kubernetes : application, MySQL, sondes de disponibilité, Ingress (dossier `k8s/`)
- Supervision : Prometheus, Grafana et Loki (dossier `observability/`)

## Lancer en local

Il faut Java 17 et un serveur MySQL.

```bash
export SPRING_DATASOURCE_PASSWORD='votre-mot-de-passe'
./mvnw spring-boot:run
```

L'API répond sur http://localhost:8085.

```bash
./mvnw test     # lancer les tests, sans MySQL
```

## Déployer sur Kubernetes

Aucun mot de passe n'est dans le dépôt : le secret se crée à la main.

```bash
kubectl create namespace devops-l3gl
kubectl create secret generic mysql-secret -n devops-l3gl \
  --from-literal=MYSQL_ROOT_PASSWORD='votre-mot-de-passe'
kubectl apply -f k8s/
```

## Supervision

```bash
cd observability
GRAFANA_ADMIN_PASSWORD='votre-mot-de-passe' docker compose up -d
```
