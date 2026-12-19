# Smart House Simulation

A **Java EE 8** smart home automation system with modular microservice-style architecture. Built as a **WAR** deployment for **GlassFish/Payara** server, featuring JMS-based asynchronous communication between independent modules (Alarm, Music Player, Planner) and a central REST API gateway.

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        GlassFish Server                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    server33.war                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌────────┐  │   │
│  │  │ AlarmApi │  │ MusicApi │  │ Planner  │  │ UserApi│  │   │
│  │  │  (REST)  │  │  (REST)  │  │  (REST)  │  │ (REST) │  │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬────┘  │   │
│  └───────┼─────────────┼─────────────┼─────────────┼────────┘   │
│          │             │             │             │            │
│          ▼             ▼             ▼             ▼            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    JMS Topics (Message Broker)          │   │
│  │  ┌─────────┐  ┌────────────┐  ┌─────────┐  ┌────────┐  │   │
│  │  │ Alarm   │  │ MusicPlayer│  │ Planner │  │ User   │  │   │
│  │  │ Topic   │  │ Topic      │  │ Topic   │  │ Topic  │  │   │
│  │  └─────────┘  └────────────┘  └─────────┘  └────────┘  │   │
│  └─────────────────────────────────────────────────────────┘   │
│          │             │             │             │            │
│          ▼             ▼             ▼             ▼            │
│  ┌──────────────┐ ┌─────────────┐ ┌───────────┐ ┌──────────┐  │
│  │   Alarm      │ │ MusicPlayer │ │ Planner   │ │  User    │  │
│  │  (Module)    │ │  (Module)   │ │ (Module)  │ │(Database)│  │
│  └──────────────┘ └─────────────┘ └───────────┘ └──────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

## 🧩 Modules

| Module | Responsibility | Technology |
|--------|----------------|------------|
| **server33** | Central REST API gateway, JMS routing, JAX-RS resources | Java EE 8, JAX-RS, EJB, JMS, JPA |
| **Alarm** | Alarm scheduling, recurring events, song triggers | EJB, JMS Consumer, JPA |
| **MusicPlayer** | Song playback, history tracking, user playlists | EJB, JMS Consumer, JPA |
| **Planner** | Calendar events, home address, travel time estimates | EJB, JMS Consumer, JPA |
| **server33/entities** | Shared JPA entities (User, Alarm, Event, MusicPlayed) | JPA 2.2, Bean Validation |

## 🚀 Features

| Feature | Description |
|---------|-------------|
| **Alarm System** | Create one-time/recurring alarms with custom songs |
| **Music Player** | Play songs, track history per user |
| **Daily Planner** | Schedule events with duration, destination, optional alarm |
| **Home Address** | Set default home for travel calculations |
| **User Auth** | HTTP Basic Auth (Base64) with JPA-backed users |
| **Async Messaging** | JMS Topics for loose coupling between modules |
| **Persistence** | JPA/EclipseLink with named queries |

## 📡 REST API Endpoints

### Alarm (`/alarm`)
| Method | Path | Parameters | Description |
|--------|------|------------|-------------|
| `POST` | `/alarm` | `Date`, `Time`, `Period` (opt), `Occurence` (opt) | Create alarm |
| `POST` | `/alarm/song` | `song` | Set alarm song |

### Music (`/music`)
| Method | Path | Parameters | Description |
|--------|------|------------|-------------|
| `GET` | `/music/history` | `user` | Get play history (XML) |
| `GET` | `/music/play` | `song` | Play song (auth required) |

### Planner (`/planner`)
| Method | Path | Parameters | Description |
|--------|------|------------|-------------|
| `GET` | `/planner` | — | List events (auth) |
| `POST` | `/planner/event` | `date`, `time`, `duration`, `destination` (opt), `alarm` (opt) | Create event |
| `POST` | `/planner/event/update` | `id`, `date`, `time`, `duration`, `destination` (opt), `alarm` (opt) | Update event |
| `DELETE` | `/planner/event` | `id` | Delete event |
| `POST` | `/planner/home` | `address` | Set home address |

### User (`/user`)
| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/user` | User info (via JavaEE8Resource) |

## 🔐 Authentication

**HTTP Basic Auth** on all protected endpoints:

```
Authorization: Basic base64(username:password)
```

- Decoded server-side in `getUserId(HttpHeaders)`
- User lookup via `User.findByUsername` named query
- Password stored in plaintext (⚠️ demo only)

## 🗄 Data Model

```
User (1) ──────< (N) Event
User (1) ──────< (N) MusicPlayed
Alarm (1) ────< (N) Event
```

| Entity | Table | Key Fields |
|--------|-------|------------|
| `User` | `user` | `idUser`, `username`, `password`, `home`, `privilege` |
| `Alarm` | `alarm` | `idAlarm`, `time`, `period`, `occurence`, `type` |
| `Event` | `event` | `idDogadjaj`, `start`, `end`, `destinacija`, `alarmId`, `userId` |
| `MusicPlayed` | `music_played` | `idMusicPlayed`, `songName`, `userId` |

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **Runtime** | Java 8, GlassFish 5 / Payara 5 |
| **Build** | Maven 3.x (WAR packaging) |
| **API** | JAX-RS 2.1 (Jersey), EJB 3.2 (Stateless) |
| **Messaging** | JMS 2.0 (Topics, ConnectionFactory) |
| **Persistence** | JPA 2.2 (EclipseLink), Bean Validation 2.0 |
| **Serialization** | JAXB (`@XmlRootElement`) for XML responses |
| **Dependencies** | `javax:javaee-api:8.0` (provided) |

## 📁 Project Structure

```
Smart-house-simulation/
├── server33/                    # Main WAR module (REST gateway)
│   ├── src/main/java/
│   │   ├── com/mycompany/server33/
│   │   │   ├── resources/       # JAX-RS endpoints
│   │   │   │   ├── AlarmApi.java
│   │   │   │   ├── MusicApi.java
│   │   │   │   ├── Planner.java
│   │   │   │   ├── UserApi.java
│   │   │   │   └── JavaEE8Resource.java
│   │   │   ├── JAXRSConfiguration.java  # Application path
│   │   │   └── filters/
│   │   │       └── BasicAuthFilter.java
│   │   ├── entities/            # JPA entities (shared)
│   │   │   ├── User.java
│   │   │   ├── Alarm.java
│   │   │   ├── Event.java
│   │   │   └── MusicPlayed.java
│   │   └── iot/requests/        # JMS request/response DTOs
│   │       ├── AlarmRequest.java
│   │       ├── EventRequest.java
│   │       ├── EventDeleteRequest.java
│   │       ├── EventListRequest.java
│   │       ├── HistoryRequest.java
│   │       ├── HistoryResponse.java
│   │       ├── HomeSetRequest.java
│   │       ├── IOTRequest.java
│   │       └── MusicRequest.java
│   ├── src/main/webapp/WEB-INF/
│   │   ├── glassfish-resources.xml  # JMS resources, JDBC pool
│   │   └── sun-ejb-jar.xml          # EJB config
│   └── pom.xml
│
├── Alarm/                       # Alarm processing module
│   ├── src/java/
│   │   ├── entities/            # (duplicated for standalone build)
│   │   ├── iot/alarm/AlarmService.java
│   │   └── iot/requests/
│   └── (NetBeans project)
│
├── MusicPlayer/                 # Music playback module
│   └── (similar structure)
│
├── Planner/                     # Calendar/events module
│   └── (similar structure)
│
└── README.md
```

## 📦 Build & Deploy

### Prerequisites
- **Java 8** (JDK 1.8)
- **Maven 3.6+**
- **GlassFish 5.x** or **Payara 5.x**

### Build WAR

```bash
cd server33
mvn clean package
# Output: target/server33-1.0-SNAPSHOT.war
```

### Deploy to GlassFish

```bash
# Start domain
asadmin start-domain domain1

# Deploy
asadmin deploy target/server33-1.0-SNAPSHOT.war

# Or via admin console: http://localhost:4848
```

### Configure Resources

The `glassfish-resources.xml` defines required JMS resources:

```xml
<!-- Connection Factory -->
<connector-connection-pool name="jms/__defaultConnectionFactory" ... />
<connector-resource pool-name="jms/__defaultConnectionFactory" jndi-name="jms/__defaultConnectionFactory" />

<!-- Topics -->
<admin-object-resource jndi-name="Alarm" res-type="javax.jms.Topic" ... />
<admin-object-resource jndi-name="MusicPlayer" res-type="javax.jms.Topic" ... />
<admin-object-resource jndi-name="Planner" res-type="javax.jms.Topic" ... />
<admin-object-resource jndi-name="User" res-type="javax.jms.Topic" ... />

<!-- JDBC Pool (for JPA) -->
<jdbc-connection-pool name="my_pool" datasource-classname="org.apache.derby.jdbc.EmbeddedDataSource" ... />
<jdbc-resource pool-name="my_pool" jndi-name="jdbc/my_ds" />
```

> **Note**: Create these via `asadmin add-resources glassfish-resources.xml` or admin console.

## 🧪 Example API Calls

### Create Alarm
```bash
curl -X POST "http://localhost:8080/server33/webresources/alarm?Date=25.12.2024&Time=07:00&Period=1440&Occurence=1" \
  -u "user1:pass1"
```

### Play Song
```bash
curl -X GET "http://localhost:8080/server33/webresources/music/play?song=jingle_bells.mp3" \
  -u "user1:pass1"
```

### Create Event
```bash
curl -X POST "http://localhost:8080/server33/webresources/planner/event?date=25.12.2024&time=10:00&duration=60&destination=Grandma%20House&alarm=1" \
  -u "user1:pass1"
```

### List Events
```bash
curl -X GET "http://localhost:8080/server33/webresources/planner" \
  -u "user1:pass1" -H "Accept: application/json"
```

### Set Home Address
```bash
curl -X POST "http://localhost:8080/server33/webresources/planner/home?address=123%20Main%20St" \
  -u "user1:pass1"
```

## ⚙ Configuration

### Persistence Unit (`persistence.xml`)
```xml
<persistence-unit name="my_persistence_unit" transaction-type="JTA">
    <jta-data-source>jdbc/my_ds</jta-data-source>
    <class>entities.User</class>
    <class>entities.Alarm</class>
    <class>entities.Event</class>
    <class>entities.MusicPlayed</class>
    <properties>
        <property name="eclipselink.ddl-generation" value="create-tables"/>
    </properties>
</persistence-unit>
```

### JAX-RS Base Path
```java
// JAXRSConfiguration.java
@ApplicationPath("/webresources")
public class JAXRSConfiguration extends Application { }
```

All endpoints are under `/webresources/*`.

## 🐳 Docker (Optional)

```dockerfile
FROM payara/server-full:5.2021.10-jdk11
COPY server33/target/server33-1.0-SNAPSHOT.war ${DEPLOY_DIR}
COPY glassfish-resources.xml ${CONFIG_DIR}/
RUN asadmin add-resources ${CONFIG_DIR}/glassfish-resources.xml
```

## 📚 Academic Context

- **Course**: Java EE / Enterprise Applications
- **Institution**: University of Belgrade, Faculty of Electrical Engineering (ETF)
- **Student**: vd180005d
- **Server**: GlassFish / Payara

## ⚠️ Known Limitations

- **Plaintext passwords** — no hashing (BCrypt/Argon2 recommended)
- **No HTTPS** — Basic Auth credentials sent in clear
- **Derby embedded** — not production-ready; use PostgreSQL/MySQL
- **Duplicated entities** — each module copies entities (should be shared JAR)
- **No tests** — missing unit/integration tests
- **Sync receive timeout** — 5s blocking on JMS consumer

## 🔮 Future Improvements

- [ ] JWT/OAuth2 authentication
- [ ] Password hashing (BCrypt)
- [ ] Shared entity JAR module
- [ ] PostgreSQL/MySQL configuration
- [ ] OpenAPI/Swagger documentation
- [ ] Async REST (CompletionStage)
- [ ] Unit tests with Arquillian
- [ ] Docker Compose for full stack
- [ ] React/Angular frontend

## 📄 License

Academic / Educational project.

## 🙋 Author

**Dobrosav Vlašković**  
[GitHub](https://github.com/Dobrosav) • [LinkedIn](https://linkedin.com/in/dobrosav-vlaskovic-239965212)

---

*Java EE smart home backend — modular, message-driven, GlassFish-ready.*