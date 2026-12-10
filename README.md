# UPI Offline Mesh — Demo

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.5-brightgreen?logo=springboot)
![Database](https://img.shields.io/badge/DB-H2%20In--Memory-blue)
![Crypto](https://img.shields.io/badge/Crypto-RSA--OAEP%20%2B%20AES--256--GCM-purple)

A Spring Boot backend and interactive simulator demonstrating **offline UPI payments routed through a Bluetooth-style mesh network**.

You're in a basement with zero connectivity and send your friend ₹500. Your phone encrypts the payment, broadcasts it to nearby phones, and the packet hops device-to-device until *any* phone walks outside, regains 4G, and silently uploads it to this backend. The server deduplicates, decrypts, validates freshness, and settles the ledger atomically.

This repository provides the **settlement backend** plus an **in-memory mesh simulator and dark-mode dashboard** so you can run the full end-to-end flow on a single machine with no Bluetooth hardware or external database.

---

## Table of Contents

1. [What this demo proves](#what-this-demo-proves)
2. [Quick Start](#quick-start)
3. [Seeded Demo State](#seeded-demo-state)
4. [The Demo Flow (Step by Step)](#the-demo-flow-step-by-step)
5. [Architecture](#architecture)
6. [The Three Hard Problems & How They're Solved](#the-three-hard-problems--how-theyre-solved)
7. [Project Structure](#project-structure)
8. [API Reference](#api-reference)
9. [Configuration](#configuration)
10. [Tests](#tests)
11. [Production Readiness Gap](#production-readiness-gap)
12. [Honest Limitations of the Concept](#honest-limitations-of-the-concept)
13. [Troubleshooting](#troubleshooting)
14. [License](#license)

---

## What this demo proves

1. **Untrusted relays cannot read or tamper with payments:** Payloads are sealed with **RSA-2048 OAEP + AES-256-GCM** hybrid authenticated encryption before leaving the sender's device. Any bit flip causes decryption to fail.
2. **Duplicate storms settle exactly once:** Even when multiple bridge nodes upload the exact same packet concurrently, an atomic compare-and-set gate on `SHA-256(ciphertext)` admits only the first delivery and drops all duplicates before RSA decryption.
3. **Stale or replayed packets are rejected:** Signed timestamps (`signedAt`) and per-payment UUID `nonce` values inside the encrypted payload block replay attacks before the ledger is touched.

---

## Quick Start

### Prerequisites

- **JDK 17 or newer** on `PATH` (or `JAVA_HOME` configured). Verify with `java -version`.
- **Zero external infrastructure:** No database, Redis, or pre-installed Maven required — the included Maven Wrapper (`mvnw` / `mvnw.cmd`) and H2 in-memory database handle everything.

### Run the application

**Windows (PowerShell):**
```powershell
.\mvnw.cmd spring-boot:run
```

**Windows (Command Prompt):**
```cmd
mvnw.cmd spring-boot:run
```

**macOS / Linux:**
```bash
./mvnw spring-boot:run
```

> **Note:** The first run downloads Maven (~10 MB) and dependencies (~80 MB), which takes 1–3 minutes depending on your connection. Subsequent starts take a few seconds.

### Open the dashboard

Once the logs show `Started UpiMeshApplication in X.XXX seconds`, open:

**http://localhost:8080**

Press `Ctrl+C` in the terminal to stop the server.

---

## Seeded Demo State

On startup, `DemoService` and `MeshSimulatorService` seed an initial ledger and a 5-device virtual mesh:

### Demo Accounts (`DemoService`)

| VPA | Holder | Starting Balance |
|---|---|---:|
| `alice@demo` | Alice | ₹5,000.00 |
| `bob@demo` | Bob | ₹1,000.00 |
| `carol@demo` | Carol | ₹2,500.00 |
| `dave@demo` | Dave | ₹500.00 |

### Virtual Mesh Devices (`MeshSimulatorService`)

| Device ID | Connectivity | Role in Demo |
|---|---|---|
| `phone-alice` | Offline | Sender device where packets are injected |
| `phone-stranger1` | Offline | Intermediate relay node |
| `phone-stranger2` | Offline | Intermediate relay node |
| `phone-stranger3` | Offline | Intermediate relay node |
| `phone-bridge` | 4G Online (`hasInternet=true`) | Bridge node that uploads held packets to `/api/bridge/ingest` |

---

## The Demo Flow (Step by Step)

Open **http://localhost:8080** and walk through the four controls on the dashboard:

### Step 1 — Compose and inject a payment
Choose sender, receiver, amount, and PIN, then click **"📤 Inject into Mesh"**.
- `DemoService` creates a `PaymentInstruction` with a SHA-256 PIN hash, a fresh UUID `nonce`, and the current `signedAt` timestamp.
- It encrypts the payload using the server's RSA public key (via hybrid RSA-OAEP + AES-256-GCM) and wraps it in a `MeshPacket` with `ttl = 5`.
- The packet is placed on `phone-alice` (offline).

### Step 2 — Run gossip rounds
Click **"🔄 Run Gossip Round"** once or twice.
- Each round, every device shares its held packets with every other device in the simulator and decrements `ttl` by `1` per hop (packets with `ttl <= 0` are retained locally and stop propagating).
- After 1 round, `phone-bridge` and all three stranger phones hold copies of the packet.

### Step 3 — Bridge node uploads to backend
Click **"📡 Bridges Upload to Backend"**.
- Every virtual device with `hasInternet=true` (`phone-bridge` in the default seed) uploads all held packets in parallel to `BridgeIngestionService.ingest()`.
- The backend hashes the ciphertext, claims it in `IdempotencyService`, decrypts it, validates freshness, and executes a `@Transactional` debit/credit in H2.
- Watch **Account Balances** update and a `SETTLED` row appear in **Transaction Ledger**.

### Step 4 — Verify idempotency (duplicate rejection)
- **Quick dashboard check:** Click **"📡 Bridges Upload to Backend"** a second time without resetting the mesh. `phone-bridge` still holds the packet and re-submits it, and the Activity Log immediately reports `DUPLICATE_DROPPED` with balances untouched.
- **Concurrent multi-bridge race:** To test three independent bridge nodes uploading the exact same packet at the same instant, run:
  ```powershell
  .\mvnw.cmd test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
  ```
- Click **"🗑 Reset Mesh + Cache"** anytime to clear virtual device buffers and the idempotency cache.

---

## Architecture

### End-to-End Flow

```mermaid
flowchart LR
    S["Sender Phone (Offline) - Encrypts PaymentInstruction"] -->|BLE Gossip| M1["Intermediate Phones (stranger1..3) - TTL decrements"]
    M1 -->|BLE Gossip| B["Bridge Phone(s) - Regains 4G"]
    B -->|POST /api/bridge/ingest| G1["1. SHA-256(ciphertext)"]
    G1 --> G2["2. IdempotencyService.claim() - Atomic putIfAbsent"]
    G2 -->|Already claimed| DUP["Return DUPLICATE_DROPPED"]
    G2 -->|First claimer| G3["3. HybridCryptoService.decrypt() - Verify GCM tag"]
    G3 -->|Tampered / corrupt| INV1["Return INVALID (decryption_failed)"]
    G3 --> G4["4. Freshness Check - signedAt within 24h"]
    G4 -->|Expired / skewed| INV2["Return INVALID (stale_packet / future_dated)"]
    G4 --> G5["5. SettlementService.settle() - @Transactional + @Version"]
    G5 --> OK["Ledger: SETTLED or REJECTED (insufficient funds)"]
```

### Duplicate-Storm Concurrency Sequence

```mermaid
sequenceDiagram
    autonumber
    participant B1 as Bridge 1
    participant B2 as Bridge 2
    participant B3 as Bridge 3
    participant ID as IdempotencyService (ConcurrentHashMap)
    participant CR as HybridCryptoService
    participant DB as SettlementService (H2)

    par Concurrent uploads of identical ciphertext
        B1->>ID: claim(sha256(ciphertext))
        B2->>ID: claim(sha256(ciphertext))
        B3->>ID: claim(sha256(ciphertext))
    end
    ID-->>B1: true (first claimer)
    ID-->>B2: false (already present)
    ID-->>B3: false (already present)
    B2-->>B2: DUPLICATE_DROPPED (no RSA work)
    B3-->>B3: DUPLICATE_DROPPED (no RSA work)
    B1->>CR: decrypt(ciphertext)
    CR-->>B1: PaymentInstruction (GCM tag verified)
    B1->>DB: @Transactional debit + credit + insert Transaction
    DB-->>B1: SETTLED
```

---

## The Three Hard Problems & How They're Solved

### 1. Untrusted intermediates (Confidentiality + Integrity)
Random strangers' phones relay your packet. Why can't they read the amount or modify the recipient?

**Solution: Hybrid authenticated encryption (`RSA-OAEP` + `AES-256-GCM`)** in [`HybridCryptoService.java`](src/main/java/com/demo/upimesh/crypto/HybridCryptoService.java).

RSA-2048 can only encrypt ~190–245 bytes directly (depending on padding), whereas the JSON `PaymentInstruction` can exceed that. For each packet, the sender:
1. Generates a one-time 256-bit AES key and a random 12-byte GCM IV.
2. Encrypts the JSON payload with `AES/GCM/NoPadding` (128-bit authentication tag).
3. Encrypts the AES key with the server's RSA-2048 public key (`RSA/ECB/OAEPWithSHA-256AndMGF1Padding`).
4. Concatenates and Base64-encodes the wire blob:
   ```text
   [ 256 B RSA-encrypted AES key ][ 12 B GCM IV ][ AES ciphertext + 16 B GCM auth tag ]
   ```

If any intermediate modifies even a single bit of the ciphertext, AES-GCM tag verification fails on decryption and `BridgeIngestionService` returns `INVALID` (`decryption_failed`).

### 2. The duplicate storm (Idempotency under concurrency)
Three bridge nodes holding the same packet can hit `/api/bridge/ingest` within the same millisecond.

**Solution: Atomic compare-and-set on `SHA-256(ciphertext)` before decryption** in [`IdempotencyService.java`](src/main/java/com/demo/upimesh/service/IdempotencyService.java):

```java
Instant prev = seen.putIfAbsent(packetHash, now);
return prev == null; // true = first claimer, false = duplicate
```

- **Why hash `ciphertext` instead of `packetId`?** Intermediates need `packetId` for gossip deduplication, so a malicious relay could rewrite `packetId` to bypass deduplication. Hashing `ciphertext` binds the idempotency key to the authenticated encrypted payload.
- **Why does this work across bridges?** The sender encrypts the payment *once*; every mesh hop copies that exact Base64 `ciphertext` verbatim, so all bridges submit byte-identical ciphertexts and produce the exact same SHA-256 hash.
- **Why before decryption?** Deduplicating on the ciphertext hash rejects duplicates in O(1) memory before spending CPU on RSA decryption.
- **Defense in depth:** `transactions.packet_hash` has a database `UNIQUE` index (`idx_packet_hash`) in [`Transaction.java`](src/main/java/com/demo/upimesh/model/Transaction.java), and `Account` uses JPA `@Version` optimistic locking in [`Account.java`](src/main/java/com/demo/upimesh/model/Account.java).

### 3. Replay attacks (Freshness + Nonce)
An attacker who captures a valid ciphertext could try to re-submit it days later (after cache eviction) or duplicate a legitimate payment.

**Solution: Two layers inside the encrypted payload** ([`PaymentInstruction.java`](src/main/java/com/demo/upimesh/model/PaymentInstruction.java) & [`BridgeIngestionService.java`](src/main/java/com/demo/upimesh/service/BridgeIngestionService.java)):
1. **`signedAt` freshness window:** Packets older than `upi.mesh.packet-max-age-seconds` (default `86400`s / 24h) are rejected as `stale_packet`; packets more than `300`s in the future are rejected as `future_dated`. Because `signedAt` is inside the AES-GCM payload, attackers cannot alter it without invalidating the tag.
2. **Per-intent UUID `nonce`:** Two legitimate ₹100 transfers from Alice to Bob receive distinct nonces (and fresh AES keys/IVs), producing different ciphertexts and hashes so both settle. Replaying one captured packet produces the same ciphertext hash and is caught by idempotency.

---

## Project Structure

```text
UPI_Without_Internet/                         (Maven artifactId: upi-offline-mesh)
├── pom.xml                                   Spring Boot 3.3.5, Java 17, H2, Thymeleaf
├── mvnw, mvnw.cmd                            Maven wrapper (no local Maven install needed)
├── README.md
└── src/
    ├── main/
    │   ├── resources/
    │   │   ├── application.properties        Port 8080, H2 config, TTL/freshness settings
    │   │   └── templates/dashboard.html      Interactive dark-mode mesh simulator UI
    │   └── java/com/demo/upimesh/
    │       ├── UpiMeshApplication.java       Spring Boot entry point
    │       ├── config/
    │       │   └── AppConfig.java            Enables @Scheduled TTL eviction
    │       ├── controller/
    │       │   ├── ApiController.java        REST endpoints (/api/*)
    │       │   └── DashboardController.java  Serves dashboard at /
    │       ├── crypto/
    │       │   ├── ServerKeyHolder.java      Generates in-memory RSA-2048 keypair at startup
    │       │   └── HybridCryptoService.java  RSA-OAEP + AES-256-GCM encrypt/decrypt + SHA-256
    │       ├── model/
    │       │   ├── Account.java              JPA entity with @Version optimistic lock
    │       │   ├── AccountRepository.java    Spring Data JPA repository
    │       │   ├── Transaction.java          Settled/rejected ledger with unique idx_packet_hash
    │       │   ├── TransactionRepository.java
    │       │   ├── MeshPacket.java           Wire envelope (packetId, ttl, createdAt, ciphertext)
    │       │   └── PaymentInstruction.java   Decrypted instruction (VPAs, amount, pinHash, nonce, signedAt)
    │       └── service/
    │           ├── DemoService.java          Seeds 4 accounts & builds simulated sender packets
    │           ├── VirtualDevice.java        Simulated phone holding MeshPackets
    │           ├── MeshSimulatorService.java Multi-device gossip & bridge upload collection
    │           ├── IdempotencyService.java   ConcurrentHashMap SETNX-style claim + 60s eviction
    │           ├── SettlementService.java    @Transactional debit/credit & ledger persistence
    │           └── BridgeIngestionService.java Core pipeline: hash → claim → decrypt → freshness → settle
    └── test/java/com/demo/upimesh/
        └── IdempotencyConcurrencyTest.java   Concurrency, tamper, and crypto round-trip tests
```

---

## API Reference

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Interactive demo dashboard |
| `GET` | `/api/server-key` | Server's Base64 RSA-2048 public key and algorithm metadata |
| `GET` | `/api/accounts` | All accounts and current balances |
| `GET` | `/api/transactions` | Most recent 20 ledger entries |
| `GET` | `/api/mesh/state` | Virtual devices, held packet counts/IDs, and idempotency cache size |
| `POST` | `/api/demo/send` | Simulate sender phone: encrypt a payment and inject into mesh |
| `POST` | `/api/mesh/gossip` | Run one round of mesh gossip across virtual devices |
| `POST` | `/api/mesh/flush` | Parallel upload from all `hasInternet=true` bridges to ingestion pipeline |
| `POST` | `/api/mesh/reset` | Clear all virtual device buffers and the idempotency cache |
| `POST` | `/api/bridge/ingest` | **Production ingestion endpoint** used by real bridge nodes |
| `GET` | `/h2-console` | H2 web console (JDBC URL: `jdbc:h2:mem:upimesh`, user: `sa`, blank password) |

### Production Endpoint: `POST /api/bridge/ingest`

**Request** (`MeshPacket` validated with `@NotBlank` on `packetId`/`ciphertext`, `@Min(0)` on `ttl`, `@NotNull` on `createdAt`):
```http
POST /api/bridge/ingest
Content-Type: application/json
X-Bridge-Node-Id: phone-bridge-42
X-Hop-Count: 3

{
  "packetId": "550e8400-e29b-41d4-a716-446655440000",
  "ttl": 2,
  "createdAt": 1730000000000,
  "ciphertext": "<base64-RSA-and-AES-GCM-blob>"
}
```

**Response (`IngestResult`):**
```json
{
  "outcome": "SETTLED",
  "packetHash": "a3f8c9...",
  "reason": null,
  "transactionId": 1
}
```

| Field | Possible Values |
|---|---|
| `outcome` | `SETTLED`, `DUPLICATE_DROPPED`, `INVALID` |
| `reason` | `null` on `SETTLED`/`DUPLICATE_DROPPED`; on `INVALID`: `decryption_failed`, `stale_packet`, `future_dated`, or `internal_error: ...` |
| `transactionId` | Database ID when a `Transaction` row is persisted (`SETTLED` or insufficient-funds `REJECTED` ledger status) |

### Driving the Simulator via `curl`

```bash
# 1. Inject a packet from alice@demo to bob@demo
curl -X POST http://localhost:8080/api/demo/send \
  -H "Content-Type: application/json" \
  -d '{"senderVpa":"alice@demo","receiverVpa":"bob@demo","amount":250,"pin":"1234"}'

# 2. Propagate across the simulated mesh
curl -X POST http://localhost:8080/api/mesh/gossip

# 3. Flush bridge nodes (call twice to observe DUPLICATE_DROPPED)
curl -X POST http://localhost:8080/api/mesh/flush

# 4. Inspect ledger
curl http://localhost:8080/api/transactions
```

---

## Configuration

Settings in [`src/main/resources/application.properties`](src/main/resources/application.properties):

| Property | Default | Purpose |
|---|---|---|
| `server.port` | `8080` | HTTP server port |
| `spring.h2.console.enabled` | `true` | Enables `/h2-console` for inspecting tables |
| `upi.mesh.idempotency-ttl-seconds` | `86400` | How long claimed packet hashes stay in `IdempotencyService` (evicted every 60s) |
| `upi.mesh.packet-max-age-seconds` | `86400` | Maximum allowed age of `PaymentInstruction.signedAt` before `stale_packet` rejection |

---

## Tests

Run the full JUnit 5 test suite:

```powershell
.\mvnw.cmd test
```

Included tests in [`IdempotencyConcurrencyTest.java`](src/test/java/com/demo/upimesh/IdempotencyConcurrencyTest.java):
- **`singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`** — Fires 3 concurrent threads via a `CountDownLatch` at `BridgeIngestionService.ingest()` with the same `MeshPacket`; asserts `1` `SETTLED`, `2` `DUPLICATE_DROPPED`, and exact single debit/credit.
- **`tamperedCiphertextIsRejected`** — Flips a character in the Base64 ciphertext and asserts `INVALID` outcome.
- **`encryptDecryptRoundTrip`** — Verifies RSA-OAEP + AES-256-GCM encryption/decryption preserves all `PaymentInstruction` fields.

---

## Production Readiness Gap

The cryptography and idempotency pipeline are production-shaped; the surrounding infrastructure is scoped for a zero-setup local demo:

| Demo Implementation | Production Equivalent |
|---|---|
| H2 in-memory DB (`create-drop`) | PostgreSQL / MySQL with read replicas and durable storage |
| `ConcurrentHashMap` idempotency cache | Distributed Redis (`SET key value NX EX <ttl>`) across service instances |
| RSA-2048 keypair regenerated per startup | Private key stored in HSM / KMS (AWS KMS, HashiCorp Vault); public key pinned/cached on client devices |
| Server-side `DemoService.createPacket()` | Android/iOS client SDK performing hybrid encryption offline |
| Software gossip (`MeshSimulatorService`) | BLE GATT / Wi-Fi Direct neighbor discovery and packet exchange |
| Local `Account` ledger + unverified `pinHash` | NPCI / bank core integration + authenticated PIN verification |
| Open `/api/bridge/ingest` & `/h2-console` | Mutual TLS / signed bridge-node attestation, rate limiting, and disabled H2 console |
| Plaintext console logs | Structured JSON telemetry & alerting on `INVALID` / replay spikes |

---

## Honest Limitations of the Concept

These are inherent architectural trade-offs of **mesh-routed deferred settlement** when *no party* has connectivity at payment time:

1. **No offline proof of funds for the receiver:** Showing "₹500 sent" offline is an encrypted IOU, not real-time finality. If the sender's balance is insufficient when a bridge eventually uploads the packet, `SettlementService` records `REJECTED` and the receiver does not get paid. *(Real-world offline UPI Lite avoids this with a pre-funded, hardware-backed on-device balance.)*
2. **Offline double-spending window:** A malicious sender with ₹500 could generate two separate payments (different nonces) to two offline merchants in different locations. Whichever reaches the backend first settles; the second is `REJECTED` on insufficient balance.
3. **Mobile BLE reliability & OS restrictions:** Background BLE advertising/scanning is heavily restricted on Android (8+) and iOS, and reliable multi-hop GATT transfers between strangers' locked phones involve non-trivial latency, battery, and UX trade-offs that this simulator abstracts away.
4. **Relay metadata & privacy:** Intermediate phones cannot read `ciphertext`, but holding and forwarding encrypted packets exposes metadata (packet existence, timing, hop counts) that requires regulatory and privacy review in production.

---

## Troubleshooting

- **`java` not found:** Install JDK 17+ (e.g., `winget install EclipseAdoptium.Temurin.17.JDK` on Windows) and ensure `JAVA_HOME` / `PATH` are set.
- **`mvnw.cmd` not recognized in PowerShell:** Prefix with `.\` (`.\mvnw.cmd spring-boot:run`).
- **First run seems stuck:** The Maven wrapper is downloading Maven (~10 MB) and dependencies (~80 MB). Wait 1–3 minutes on the first run; subsequent runs start in seconds.
- **Port `8080` already in use:** Change `server.port` in `src/main/resources/application.properties` or run with `.\mvnw.cmd spring-boot:run "-Dspring-boot.run.arguments=--server.port=8081"`.

---

## License

Demo code, no license. Free to use and adapt for learning and experimentation.
