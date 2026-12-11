
# URL Shortener System

A scalable, highly available, and low-latency URL Shortener System designed to generate unique short URLs and redirect users to their original destinations efficiently.

The system is designed primarily for read-intensive workloads, where URL redirections significantly outnumber URL creation requests.

---

## 1. System Requirements

### 1.1 Functional Requirements

The system should support the following functionalities:

1. **URL Shortening:** Convert long URLs into short, unique URLs.
2. **URL Redirection:** Redirect users from a shortened URL to the corresponding original URL.
3. **URL Expiration:** Support configurable expiration dates for shortened URLs.
4. **URL Management:** Allow users to manage and delete their shortened URLs.

### 1.2 Non-Functional Requirements

1. **High Availability:** The system should remain available even if individual components fail.
2. **Low Latency:** URL redirections should happen with minimal response time.
3. **Non-Predictable URLs:** Generated short URLs should be difficult to guess or enumerate.
4. **Scalability:** The architecture should support increasing traffic and URL storage requirements.
5. **Security:** Protect APIs and prevent unauthorized access to URL management operations.

### 1.3 Out-of-Scope Requirements

The following functionalities are not part of the initial system design:

- User authentication and authorization.
- Advanced analytics and click tracking.
- Custom short URL aliases.
- URL editing and modification.

---

## 2. System Capacity Estimation

The system is expected to handle a significantly higher number of read requests than write requests.

### 2.1 Read-to-Write Ratio

The expected workload distribution is:

- Read operations (URL redirections): 100
- Write operations (URL creation): 1

**Read-to-Write Ratio = 100:1**

This makes the application a read-intensive system.

### 2.2 Monthly Traffic Estimation

| Metric | Estimated Volume |
|---|---:|
| New URLs generated per month | 1 Million |
| URL redirections per month | 100 Million |
| Read-to-write ratio | 100:1 |
| Average URL creation per second | ~0.39 |
| Average redirections per second | ~38.58 |

### 2.3 Queries Per Second (QPS)

Assuming 30 days in a month:

**Average Read QPS:**

```text
100,000,000 / (30 × 24 × 60 × 60)

= 38.58 requests/second

≈ 39 QPS
```

For capacity planning, we can provision approximately **50 read requests per second** under average load.

### 2.4 Total URL Storage Estimation

Assuming 1 million new URLs are generated every month:

```text
Monthly URLs = 1,000,000

Yearly URLs = 1,000,000 × 12

10-Year URLs = 1,000,000 × 12 × 10

             = 120,000,000 URLs
```

**Estimated URL records over 10 years: 120 Million.**

### 2.5 Queries Per Day (QPD)

Assuming 50 requests per second:

```text
QPD = 50 × 24 × 60 × 60

    = 4,320,000 requests/day

    ≈ 4.32 Million QPD
```

### 2.6 Caching Strategy

Redis will be used as the caching layer to reduce database reads and improve redirection latency.

Proposed caching configuration:

- **Cache:** Redis
- **TTL:** 1 hour (initial configuration; configurable based on traffic patterns).
- **Cache Hit Target:** 25% of frequently accessed URLs.
- **Cache Eviction:** Use an appropriate eviction policy such as LRU.

The cache hit ratio should be monitored and optimized based on actual access patterns.

### 2.7 Main System Objectives

The primary objectives are:

1. Read-intensive architecture.
2. High availability.
3. Low-latency URL redirection.
4. Secure and unpredictable short URL generation.
5. Efficient caching and database utilization.

---

## 3. High-Level System Design

The system consists of three major components:

1. API Layer
2. Database Layer (MongoDB)
3. Caching Layer (Redis)

### 3.1 API Layer

The API layer handles client requests and communicates with the database and caching systems.

Proposed APIs:

| API | Description |
|---|---|
| `ShortenURL` | Generates a shortened URL for a given original URL. |
| `RedirectURL` | Redirects users to the original URL. |
| `Login` | Authenticates registered users. |
| `Signup` | Registers new users. |
| `DeleteURL` | Deletes a previously generated shortened URL. |
| `Logout` | Ends the user session. |

**Security Consideration:**

Each user or application should have a separate API key to authorize URL creation and management requests.

API keys should be securely stored and validated by the backend. They should not be exposed in public URLs.

### 3.2 Database Layer – MongoDB

MongoDB will be used as the primary database to store URL mappings and user information.

#### Collection 1: URLs

| Field | Data Type | Description |
|---|---|---|
| `original_url` | String | Original long URL. |
| `short_code` | String | Unique generated short identifier. |
| `user_id` | ObjectId | Reference to the user who created the URL. |
| `expire_date` | Date | Expiration date of the shortened URL. |
| `created_date` | Date | URL creation timestamp. |

**Example Document:**

```json
{
  "original_url": "https://example.com/products/electronics/mobile",
  "short_code": "aB91xZ",
  "user_id": "USER_OBJECT_ID",
  "expire_date": "2027-12-31T23:59:59Z",
  "created_date": "2026-12-11T10:30:00Z"
}
```

#### Collection 2: Users

| Field | Data Type | Description |
|---|---|---|
| `user_id` | ObjectId | Unique user identifier. |
| `api_key_hash` | String | Securely stored API key hash. |
| `name` | String | User's full name. |
| `email` | String | User's registered email address. |
| `created_at` | Date | Account creation timestamp. |

**Example Document:**

```json
{
  "user_id": "USER_OBJECT_ID",
  "api_key_hash": "HASHED_API_KEY",
  "name": "John Doe",
  "email": "john@example.com",
  "created_at": "2026-12-11T10:30:00Z"
}
```

### 3.3 Caching Layer – Redis

Redis will be used to cache frequently accessed URL mappings.

**Key-Value Structure:**

```text
Key:   short_code
Value: original_url
TTL:   Configurable expiration
```

The redirection service will first check Redis. If the mapping is available, it will redirect the user without querying MongoDB.

If the mapping is unavailable in Redis, the system will query MongoDB and populate the cache.

---

## 4. URL Shortening Logic

### 4.1 Short Code Generation

The system will use **Base62 encoding** to generate compact short codes.

Base62 uses the following characters:

```text
0-9
a-z
A-Z
```

Total characters = 62.

Base62 is preferred over MD5 hashing because:

- It produces compact identifiers.
- It is suitable for encoding numeric unique IDs.
- It avoids the long output associated with MD5 hexadecimal hashes.
- It supports efficient URL representation.

**Important:** Base62 encoding alone does not guarantee unpredictability or uniqueness. A unique ID generation strategy and appropriate collision protection are required.

### 4.2 URL Creation Workflow

1. The client sends the original URL to the `ShortenURL` API.
2. The API validates the URL and user credentials.
3. The system checks whether an existing mapping can be reused.
4. If an existing mapping is found and reuse is permitted, return its short URL.
5. Otherwise, generate a new unique short code.
6. Store the original URL and short code in MongoDB.
7. Return the generated short URL to the client.

### 4.3 URL Redirection Workflow

1. A user accesses the shortened URL.
2. The redirection API extracts the short code.
3. The system checks Redis for the corresponding original URL.
4. If found, redirect the user immediately.
5. If not found, query MongoDB.
6. If a valid mapping exists, populate Redis and redirect the user.
7. If the URL does not exist or has expired, return an appropriate error response.

---

## 5. Redis High Availability Strategy

Redis can become a Single Point of Failure (SPOF) if the application depends on a single Redis instance.

To reduce this risk, the initial design proposes maintaining two Redis servers.

**Proposed approach:**

- Redis Primary: Handles cache operations.
- Redis Replica: Maintains a replicated copy of cached data.
- Automatic or managed failover: Promotes the replica when the primary becomes unavailable.

For production deployments, Redis Sentinel or Redis Cluster can be considered depending on availability and scaling requirements.

---

## 6. Important Database Optimizations

To support high-volume URL redirections, the following indexes are recommended:

### URLs Collection

```javascript
db.urls.createIndex(
  { short_code: 1 },
  { unique: true }
);

db.urls.createIndex(
  { expire_date: 1 },
  { expireAfterSeconds: 0 }
);
```

The unique index prevents duplicate short codes.

The TTL index allows MongoDB to automatically remove expired records. TTL deletion is asynchronous, so the application must also validate expiration during redirection.

---

## 7. Future Scalability Improvements

Potential improvements for future versions:

1. **Load Balancing:** Distribute API requests across multiple application servers.
2. **Database Replication:** Use MongoDB replica sets for high availability.
3. **Database Sharding:** Distribute URL records across multiple database nodes.
4. **Redis Cluster:** Scale caching horizontally.
5. **Rate Limiting:** Prevent API abuse and excessive URL creation.
6. **Monitoring:** Track QPS, cache hit ratio, response latency, and system availability.
7. **CDN Integration:** Improve global redirection performance where appropriate.

---

## 8. Final Architecture Goals

| Parameter | Design Goal |
|---|---|
| Workload | Read-intensive |
| Read-to-Write Ratio | 100:1 |
| Database | MongoDB |
| Cache | Redis |
| Encoding | Base62 |
| Average Read QPS | ~39 |
| Planned Read QPS | 50 |
| Daily Queries at 50 QPS | 4.32 Million |
| 10-Year URL Records | 120 Million |
| Cache Hit Target | 25% |
| Initial Cache TTL | 1 Hour |
| Availability | High |
| Redirection Latency | Low |

---

## 9. Conclusion

The proposed URL Shortener System uses MongoDB for persistent URL storage, Redis for caching, and Base62 encoding for compact short identifiers.

The architecture prioritizes high availability, low-latency redirections, scalability, and security.

Since URL redirections are expected to significantly exceed URL creation requests, the system is optimized around efficient read operations, caching, and database indexing.

The architecture can be extended in the future to support millions of users and larger traffic volumes through horizontal scaling, replication, and distributed caching.

---

**Project:** URL Shortener System  
**Architecture Type:** Read-Optimized Distributed System  
**Database:** MongoDB  
**Caching:** Redis  
**Short Code Encoding:** Base62
