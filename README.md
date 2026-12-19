# Activité Pratique N°3 — Event Driven Architecture (Kafka + Spring Cloud Stream)

Application événementielle Spring Boot qui simule des visites de pages, publie les événements sur Apache Kafka, calcule un comptage par fenêtres de 5 secondes avec Kafka Streams et affiche les résultats en temps réel dans une page web via Server-Sent Events (SSE).

## Stack technique

- **Java 21**
- **Spring Boot 3.4.5** · **Spring Cloud 2024.0.2**
- Spring Cloud Stream (binders `kafka` et `kafka-streams`), Reactor (SSE)
- Apache Kafka 3.8.1 en mode KRaft (Docker Compose)
- Maven 3.9 (wrapper `mvnw` / `mvnw.cmd` inclus)
- Front : HTML + Smoothie.js

## Structure du projet

```text
kafka-spring-cloud-stream/
├── compose.yaml                 # Broker Kafka (KRaft, single node)
├── pom.xml                      # Dépendances et build Maven
├── mvnw / mvnw.cmd              # Wrapper Maven
└── src/main
    ├── java/com/aymen/kafka
    │   ├── KafkaSpringCloudStreamsApplication.java
    │   ├── controllers/
    │   │   ├── PageEventController.java   # GET /publish
    │   │   └── AnalyticsController.java   # GET /analytics (SSE)
    │   ├── events/PageEvent.java
    │   ├── handlers/PageEventHandler.java # Supplier + Consumer
    │   └── streams/PageVisitTopology.java # Topologie Kafka Streams
    └── resources
        ├── application.properties          # Bindings R2/R3/R4
        └── static/index.html               # Graphique temps réel
```

## Prérequis

- JDK 21 (`JAVA_HOME` configuré)
- Docker et Docker Compose (ou un broker Kafka accessible sur `localhost:9092`)
- Maven 3.9+ ou utilisation du wrapper fourni

## Installation, build et exécution

```bash
# Démarrer le broker Kafka
docker compose up -d

# Construire l'application
./mvnw clean package

# Lancer l'application (port 8080)
./mvnw spring-boot:run
```

Sous Windows, remplacer `./mvnw` par `mvnw.cmd`.

L'application est disponible sur `http://localhost:8080`.

![capture de l'interface](img.png)

## Points d'accès

| Méthode | URL | Description |
|---------|-----|-------------|
| GET | `/publish?name=P1&topic=R2` | Publie un événement de visite et le renvoie en JSON |
| GET | `/analytics` | Flux SSE des comptages de la fenêtre des 5 dernières secondes |
| GET | `/` | Page de visualisation temps réel (courbes P1/P2) |

Exemple :

```bash
curl "http://localhost:8080/publish?name=P1"
curl -N http://localhost:8080/analytics
```

## Auteur

**Riani Aymen — GLSID** (`AYMEN-RN - GLSID`)
