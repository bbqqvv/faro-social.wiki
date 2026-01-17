# 🎓 FARO - Social Media Vibe (Thesis 2026)

> [!IMPORTANT]
> **Project Status:** 🚧 Development | **Version:** 1.0.0-alpha
> **Thesis Defense:** Fall 2026 | **Tech Stack:** Spring Boot 3.4 + Next.js 16 + Gemini AI

---

## 🧭 Navigation
- [1. Giới thiệu đề tài](#1-giới-thiệu-đề-tài)
- [2. Kiến trúc hệ thống](#2-kiến-trúc-hệ-thống) (Mermaid Diagrams)
- [3. Thiết kế CSDL](#3-thiết-kế-cơ-sở-dữ-liệu)
- [4. AI/ML Engine](#4-hệ-thống-aiml-hybrid-engine)
- [5. API Reference](#5-api-reference)

---

## 1. Giới thiệu đề tài

### 1.1. Vấn đề & Giải pháp
> [!NOTE]
> Mạng xã hội hiện nay bị "rác" hóa và quá tải thông tin.

**FARO** giải quyết bằng cách tiếp cận **AI-First**:
1.  **Smart Feed:** Dùng thuật toán LightGCN để cá nhân hóa (Thay vì chỉ xếp theo thời gian).
2.  **Safety Shield:** Dùng AI kép (PhoBERT + Gemini) để chặn 99% nội dung độc hại.

---

## 2. Kiến trúc hệ thống

### 2.1. Detailed Polyglot Architecture
Sơ đồ chi tiết thể hiện rõ chiến lược **"Database-per-Service"** và luồng dữ liệu Event-Driven.

```mermaid
graph TD
    %% User Layer
    User((User Devices)) -->|HTTPS/443| Cloudflare[Cloudflare CDN]
    Cloudflare -->|SSL Handshake| Gateway["API Gateway <br/> (Spring Cloud - 8080)"]

    %% Services Layer
    subgraph "Application Core"
        Gateway -->|Route /auth| Auth["Auth Service <br/> (JWT)"]
        Gateway -->|Route /api| Main["Main Service <br/> (User/Post/Feed)"]
        Gateway -->|Route /graph| Graph["Graph Service <br/> (Friend/RecSys)"]
        Gateway -->|Route /media| Media["Media Service <br/> (Upload)"]
        Gateway -->|Route /ai| AI["AI Service <br/> (Python FastAPI)"]
    end

    %% Data Layer (Polyglot)
    subgraph "Data Persistence Layer"
        Main -->|CRUD| MySQL[("MySQL 8.0 <br/> Users, Posts")]
        Main -->|Cache| Redis[("Redis <br/> Session/Feed")]
        
        Graph -->|Query| Neo4j[("Neo4j 5.x <br/> Social Graph")]
        
        Media -->|Store| MinIO[("MinIO <br/> Images/Videos")]
        
        AI -->|Logs| Mongo[("MongoDB <br/> Interaction Logs")]
        AI -->|Vector| Qdrant[("Qdrant <br/> Vector DB")]
    end

    %% External & Async
    AI <-->|Rest API| Gemini[GOOGLE GEMINI AI]
    Main -.->|Async Event: post.created| Kafka{Apache Kafka}
    Kafka -.->|Consume| AI
    Kafka -.->|Consume| Graph

    %% Styles
    style Gateway fill:#f9f,stroke:#333
    style MySQL fill:#f96,stroke:#333
    style Neo4j fill:#69f,stroke:#333
    style Mongo fill:#6f6,stroke:#333
    style Gemini fill:#ff9,stroke:#333,stroke-dasharray: 5 5
```

### 2.2. Chiến lược Polyglot Persistence
> [!TIP]
> **Quy tắc vàng:** Dùng đúng Database cho đúng việc. Không ép MySQL làm việc của Graph.

| Database | Icon | Vai trò chính | Dữ liệu ví dụ |
|:---|:---:|:---|:---|
| **MySQL 8** | 🐬 | **Structured Data** | `Users`, `Posts`, `Billing` |
| **Neo4j 5** | 🕸️ | **Relations** | `(User)-[:FOLLOWS]->(User)` |
| **MongoDB** | 🍃 | **Unstructured** | `AuditLogs`, `AI_Training_Data` |
| **MinIO** | 🗄️ | **Blob Storage** | `avatar.jpg`, `video.mp4` |
| **Redis** | ⚡ | **Cache** | `Session`, `Trending_Top_10` |

### 2.3. Data Consistency Strategy (Event-Driven)
> [!IMPORTANT]
> **Vấn đề:** Làm sao để User vừa tạo ở MySQL (Main) cũng xuất hiện ở Neo4j (Graph) mà không bị lệch data?
> **Giải pháp:** Sử dụng **Eventual Consistency** qua Apache Kafka.

```mermaid
sequenceDiagram
    participant C as Client
    participant Main as Main Service (MySQL)
    participant Kafka as Kafka (Topic: user.created)
    participant Graph as Graph Service (Neo4j)
    
    C->>Main: 1. POST /register
    activate Main
    Main->>Main: Insert User to MySQL
    Main->>Kafka: 2. Publish Event "UserCreated"
    Main-->>C: 201 Created (Success)
    deactivate Main
    
    par Async Process
        Kafka->>Graph: 3. Consume Event
        activate Graph
        Graph->>Graph: Create Node (:User) in Neo4j
        deactivate Graph
    end
```
### 2.4. Real-Time Chat Architecture (WebSocket + Redis)
> [!NOTE]
> **Scalability Strategy:** Mặc dù Demo chỉ chạy **1 Server**, kiến trúc này được thiết kế để sẵn sàng mở rộng lên **N Server** (Horizontal Scaling) trong tương lai mà không cần sửa code, nhờ cơ chế **Redis Pub/Sub**.

```mermaid
sequenceDiagram
    participant UA as User A
    participant S1 as Server Instance 1
    participant Redis as Redis (Pub/Sub)
    participant S2 as Server Instance 2
    participant DB as MySQL (Chat History)
    participant UB as User B
    
    UA->>S1: 1. WebSocket: "Hello" (to User B)
    
    par Real-Time Delivery (Fast)
        S1->>Redis: 2. Publish (Channel: user_B, Msg: "Hello")
        Redis->>S2: 3. Subscribe Trigger
        S2->>UB: 4. WebSocket Push: "Hello"
    and Persistence (Async)
        S1->>DB: 5. Save Message (State: SENT)
    end
    
    UB-->>S2: 6. Ack (Đã nhận)
    S2->>DB: 7. Update Status (State: DELIVERED)
```

---

## 3. Thiết kế Cơ sở dữ liệu

### 3.1. Entity-Relationship Diagram (MySQL)
Mô hình thực thể kết hợp cho dữ liệu có cấu trúc.

```mermaid
erDiagram
    USERS ||--o{ POSTS : writes
    USERS ||--o{ COMMENTS : writes
    POSTS ||--o{ COMMENTS : has
    USERS {
        uuid id PK
        string username
        string password_hash
        enum role
    }
    POSTS {
        uuid id PK
        uuid user_id FK
        text content
        enum status
    }
    COMMENTS {
        uuid id PK
        uuid post_id FK
        text content
    }
```

### 3.2. Social Graph Model (Neo4j)
Mô hình đồ thị tối ưu cho truy vấn quan hệ xã hội (Friend of Friend).

```mermaid
graph LR
    U1((User: Nam)) -->|FOLLOWS| U2((User: Lan))
    U2 -->|FOLLOWS| U1
    U1 -->|POSTED| P1[Post: Chào ngày mới]
    P1 -->|HAS_TAG| T1{#Morning}
    U2 -->|LIKED| P1
    
    style U1 fill:#69f
    style U2 fill:#69f
    style P1 fill:#f96
    style T1 fill:#9f6,shape:hexagon
```

---

## 4. Hệ thống AI/ML (Hybrid Engine)

### 4.1. Quy trình Kiểm duyệt "Kép" (Dual-Layer)
Sử dụng chiến thuật **"Rẻ trước - Đắt sau"** để tối ưu chi phí API.

```mermaid
sequenceDiagram
    participant U as User
    participant Main as Main Service
    participant Local as Local AI (PhoBERT)
    participant Cloud as Cloud AI (Gemini)
    
    U->>Main: Đăng bài viết (Post)
    Main->>Local: 1. Check nhanh (Fast Check)
    alt Confidence > 80%
        Local-->>Main: Kết quả (Safe/Toxic)
    else Confidence < 80% (Nghi ngờ)
        Local-->>Main: Yêu cầu check kỹ hơn
        Main->>Cloud: 2. Deep Check (Contextual)
        Cloud-->>Main: Kết quả + Giải thích
    end
    Main-->>U: Thông báo (Duyệt/Từ chối)
```

### 4.2. Recommendation (LightGCN)
Mô hình Gợi ý dựa trên Đồ thị (Graph Neural Network):
*   **Input:** Bipartite Graph (User-Item).
*   **Layer:** 3 lớp lan truyền (Propagation Layers).
*   **Output:** Danh sách Top-K bài viết user có khả năng thích nhất.

---
## 5. Thiết kế API & Security

### 5.1. Standard Response Format
Toàn bộ API **BẮT BUỘC** trả về theo cấu trúc chuẩn Enterprise (Wrapper Class):

```json
{
  "code": 200,
  "message": "Success",
  "data": { "userId": "uuid-1234" },
  "timestamp": "2026-01-20T10:00:00Z"
}
```

### 5.2. Authentication Flow (JWT + Refresh Token)
Cơ chế bảo mật **Stateless** tránh quá tải Session. Use Case: Hết hạn Access Token.

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gateway
    participant A as Auth Service
    
    U->>G: Request (Access Token Expired)
    G-->>U: 401 Unauthorized
    
    U->>G: POST /refresh-token
    G->>A: Verify Refresh Token
    A-->>U: New Access Token
```

### 5.3. API Reference Tables
> [!WARNING]
> Tất cả API bắt buộc phải kèm Header: `Authorization: Bearer <token>`

<details>
<summary><b>🔌 Auth APIs</b></summary>

| Method | Endpoint | Body | Mô tả |
|---|---|---|---|
| `POST` | `/api/v1/auth/login` | `{username, password}` | Đăng nhập hệ thống |
| `POST` | `/api/v1/auth/refresh` | `{refreshToken}` | Cấp lại Access Token |
</details>

<details>
<summary><b>🔌 Graph APIs (Neo4j)</b></summary>

| Method | Endpoint | Mô tả |
|---|---|---|
| `POST` | `/api/v1/graph/follow/{userId}` | Follow một người dùng |
| `GET` | `/api/v1/graph/friends` | Lấy danh sách bạn bè |
| `GET` | `/api/v1/graph/suggest` | **AI Suggestion:** Gợi ý kết bạn |
</details>
### 6.1. Docker Services
Hỗ trợ triển khai nhanh bằng `docker-compose up`:

*   `gateway:8080`, `main-service:8081`, `graph-service:8082`, `media-service:8083`, `ai-service:8000`
*   `nextjs-app:3000` (Frontend Server)
*   **Databases:** `mysql:3306`, `neo4j:7474`, `mongodb:27017`, `redis:6379`, `minio:9000`
*   **Infra:** `kafka:9092`, `zookeeper:2181`
*   **Optional:** `elasticsearch:9200`, `qdrant:6333` (Vector DB)

### 6.2. Roadmap (6 tháng - AI Accelerated)
> [!TIP]
> **Chiến lược:** Tận dụng AI Coding để rút ngắn thời gian Dev App, dành 70% thời gian cho phần "Khó" (AI Research).

1.  **Tháng 1-2 (Rapid Core Development):**
    *   Hoàn thiện 90% tính năng App (Post, Chat, Noti) nhờ AI Coding Assistant.
    *   Setup hạ tầng Microservices & DevOps.
2.  **Tháng 3-6 (Deep Tech & Research):**
    *   **The Hard Part:** Fine-tune model PhoBERT (Moderation) & Train LightGCN (RecSys).
    *   **Optimization:** Stress test với 10k users, tối ưu Redis/Kafka.
    *   **Thesis Writing:** Viết báo cáo và đo đạc chỉ số (Accuracy, Latency).

---
> *Tài liệu này là một phần của Đồ án Tốt nghiệp - Project FARO.*
