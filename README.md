# 🛡️ Tower Defense: High-Performance Game Backend API

![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Clean Architecture](https://img.shields.io/badge/Architecture-Clean%20Arch-orange?style=for-the-badge)

> **Enterprise-grade API developed to power a real-time Tower Defense game.**  
> Focused on scalability, security, and low-latency responses using modern .NET 8 features.

---

## 🤝 Collaboration Context

This project is the server-side core of a collaborative game development initiative.  
While I was responsible for the entire **Backend Engineering, API Design, and Infrastructure**, the game client (Frontend) was developed by **João Igor**.

- 🎮 **Game Client (Frontend):** [View João Igor's Repository](https://github.com/Joaoigor789/Tower-Defense)
- ⚙️ **Backend API (My Contribution):** This Repository

---

## 🏗️ Architectural Overview

I designed this solution following strict **Clean Architecture (Onion Architecture)** principles to ensure separation of concerns, testability, and maintainability. The core business logic is completely isolated from external frameworks and databases.

### 🧩 The Layers

1. **Domain (Core):** Contains the Enterprise Business Rules, Entities (`Player`, `TowerMetadata`), and Repository Interfaces. *Zero dependencies.*
2. **Application:** Orchestrates the use cases (e.g., `AuthenticateUser`, `UpdateScore`) and defines DTOs.
3. **Infrastructure:** Implements the interfaces. Handles EF Core (PostgreSQL), JWT generation, and external adapters.
4. **API (Presentation):** The entry point. Handles HTTP Requests, Rate Limiting, and **SignalR Hubs** for real-time events.

```
┌─────────────────────────────────────────┐
│           API Layer (HTTP)              │
│  Controllers, SignalR Hubs, Middleware  │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│      Application Layer (Use Cases)      │
│    Services, DTOs, Business Logic       │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│       Domain Layer (Core Logic)         │
│   Entities, Interfaces, Domain Rules    │
└─────────────────────────────────────────┘
                  ▲
┌─────────────────┴───────────────────────┐
│   Infrastructure (External Concerns)    │
│  EF Core, Repositories, JWT, PostgreSQL │
└─────────────────────────────────────────┘
```

---

## 🚀 Tech Stack & Key Features

### Core Technologies

- **Runtime:** .NET 8 (C# 12)
- **Database:** PostgreSQL (via Entity Framework Core)
- **Real-Time:** SignalR (for Multiplayer and Live Leaderboards)
- **Testing:** xUnit, NSubstitute, FluentAssertions, Stryker.NET (Mutation Testing)
- **Containerization:** Docker & Docker Compose

### Implemented Modules

- **🔐 Auth & Security:**
  - Robust **JWT (JSON Web Token)** authentication/authorization
  - **DevSecOps Pipeline:** Integration with **TruffleHog** (Secret Scanning), **Snyk** (SCA), and **Trivy** (Container Security)
  - Implementation of Defensive Programming (Guard Clauses) in the Domain layer
  - BCrypt password hashing

- **🏆 Leaderboard System:**
  - Optimized queries to fetch Top 10 rankings
  - High-performance caching strategy for frequent reads

- **💾 Player Progression:**
  - Persistence of HighScore and LastLogin
  - Score validation with defensive programming

- **📦 Assets Metadata API:**
  - JSON-based delivery of game asset configurations (Sprite URLs, Sound paths, Damage stats)
  - Decoupling the client from static data

- **🎮 Real-Time Multiplayer:**
  - SignalR Hubs for room-based gameplay
  - Game state synchronization

---

## 🧪 Quality Assurance & Testing

I adopted a "Shift-Left" testing mentality for this project:

- **Unit Tests:** Validating Domain Logic (e.g., ensuring negative scores are rejected)
- **Integration Tests:** Using `WebApplicationFactory` with In-Memory Database to test the API pipeline end-to-end
- **Mutation Testing:** Applied **Stryker.NET** to ensure the tests actually catch bugs (and not just cover lines)
- **Observability:** Implemented Health Checks (`/health`) for Database and API status

---

## 🛠️ How to Run (Local Development)

### Prerequisites

- .NET 8 SDK
- Docker Desktop (for the Database)

### Steps

1. **Clone the repo:**
   ```bash
   git clone https://github.com/engpamelams-creator/TowerDefense_BackendAPI.git
   cd TowerDefense_BackendAPI
   ```

2. **Spin up the Infrastructure:**
   ```bash
   docker-compose up -d
   ```

3. **Run the Migrations (EF Core):**
   ```bash
   dotnet ef database update --project TowerDefense.Infrastructure --startup-project TowerDefense.API
   ```

4. **Start the API:**
   ```bash
   dotnet run --project TowerDefense.API
   ```
   *API will be available at `http://localhost:5000` (Swagger at `/swagger`).*

---

## 📡 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new player
- `POST /api/auth/login` - Authenticate and receive JWT token

### Game Assets
- `GET /api/assets/towers` - Get all tower metadata
- `GET /api/assets/towers/type/{type}` - Filter towers by type

### Player Progress
- `POST /api/score/update` - Update player score (requires auth)
- `GET /api/score/current` - Get current player score (requires auth)

### Leaderboard
- `GET /api/leaderboard/top10` - Get top 10 players
- `GET /api/leaderboard/top/{count}` - Get top N players

### Health & Monitoring
- `GET /health` - Health check endpoint

### Real-Time (SignalR)
- `ws://localhost:5000/hubs/game` - WebSocket hub for multiplayer

---

## 🔒 Security Features

- **JWT Authentication** with HMAC-SHA256 signing
- **BCrypt** password hashing with automatic salt
- **Guard Clauses** preventing invalid data at Domain level
- **CORS** configuration for trusted origins only
- **Rate Limiting** on authentication endpoints
- **Security Headers** (HSTS, X-Frame-Options, CSP)
- **Automated Security Scanning** (TruffleHog, Snyk, Trivy)

---

## 🎯 Design Decisions

### Why .NET 8 over Node.js?
- **Performance:** +300% throughput in benchmarks
- **Type Safety:** C# 12 strong typing prevents runtime errors
- **Ecosystem:** Enterprise-grade tooling and libraries

### Why PostgreSQL over MongoDB?
- **Relational Data Model:** Better fit for game progression and leaderboards
- **ACID Compliance:** Critical for score integrity
- **Superior .NET Integration:** EF Core provides excellent ORM support

### Why Clean Architecture?
- **Testability:** Business logic isolated from frameworks
- **Flexibility:** Can swap PostgreSQL for another DB without touching Domain
- **Maintainability:** Clear separation of concerns

---

## 👩‍💻 Author

**Pamela Menezes**  
*Backend Engineer | .NET Specialist | Software Architect*

Connecting high-performance backends to creative frontend experiences.

---

## 📄 License

This project is open-source and available under the MIT License.

---

**Built with 💜 and ☕ by Pamela Menezes**
