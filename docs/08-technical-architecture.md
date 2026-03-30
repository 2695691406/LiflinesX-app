# LiflinesX — Technical Architecture

> Version 1.0 · Last updated 2026-03-30

---

## Architecture Principles

| Principle | Description |
|-----------|-------------|
| **Privacy by architecture** | End-to-end encryption by default. The server never sees plaintext user content. |
| **Data sovereignty** | Users own their data. The platform is a custodian, not an owner. |
| **Append-only integrity** | The Memory Line is a tamper-evident, append-only data structure. |
| **Apple-first** | Native iOS/iPadOS/macOS/visionOS with deep system integration. |
| **Offline-first** | Core functionality (browsing Spaces, recording Moments) works without connectivity. |
| **Minimal server footprint** | The server handles authentication, key exchange, encrypted blob storage, and synchronization — never content interpretation. |

---

## 1. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          Client Layer                               │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────┐   │
│  │  iPhone   │  │   iPad   │  │  macOS   │  │  Apple Vision Pro│   │
│  │  (SwiftUI)│  │ (SwiftUI)│  │ (SwiftUI)│  │    (RealityKit)  │   │
│  └─────┬─────┘  └─────┬────┘  └────┬─────┘  └───────┬──────────┘   │
│        └──────────┬────┴────────────┴────────────────┘              │
│                   │                                                 │
│         ┌─────────▼──────────┐                                      │
│         │   Local Encrypted  │  ← Core Data + SQLCipher             │
│         │   Storage          │                                      │
│         └─────────┬──────────┘                                      │
└───────────────────┼─────────────────────────────────────────────────┘
                    │ E2E Encrypted Sync
                    │ (gRPC over TLS 1.3)
┌───────────────────┼─────────────────────────────────────────────────┐
│                   │        API Gateway                              │
│         ┌─────────▼──────────┐                                      │
│         │   API Gateway      │  ← Authentication, rate limiting,    │
│         │   (Envoy / NGINX)  │    request routing                   │
│         └─────────┬──────────┘                                      │
│                   │                                                 │
│    ┌──────────────┼──────────────────────────┐                      │
│    │              │                          │                      │
│    ▼              ▼                          ▼                      │
│ ┌──────────┐ ┌──────────────┐ ┌──────────────────────┐             │
│ │ Auth     │ │ Sync         │ │ Notification         │             │
│ │ Service  │ │ Service      │ │ Service              │             │
│ │          │ │              │ │                      │             │
│ │ • Biom.  │ │ • CRDT-based │ │ • APNs integration   │             │
│ │   tokens │ │   merge      │ │ • Silent push        │             │
│ │ • Key    │ │ • Conflict   │ │ • Whisper delivery   │             │
│ │   mgmt   │ │   resolution │ │                      │             │
│ └──────────┘ └──────┬───────┘ └──────────────────────┘             │
│                     │                                               │
│              ┌──────▼───────┐                                       │
│              │  Encrypted   │  ← Only stores opaque encrypted       │
│              │  Blob Store  │    blobs; server has no decryption     │
│              │  (S3 / R2)   │    keys                                │
│              └──────┬───────┘                                       │
│                     │                                               │
│              ┌──────▼───────┐                                       │
│              │  Metadata    │  ← Stores Space IDs, Line graphs,     │
│              │  Database    │    timestamps, encrypted key bundles   │
│              │ (PostgreSQL) │    (NO plaintext content)              │
│              └──────────────┘                                       │
│                                                                     │
│                     Server Layer                                    │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Client Architecture

### 2.1 Technology Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **UI Framework** | SwiftUI + UIKit (selective) | SwiftUI for declarative UI; UIKit for complex gestures and custom animations. |
| **3D / Spatial** | RealityKit + Metal | Universe star-field, Artifact sculpting, spatial parallax effects. |
| **Animation** | Core Animation + SwiftUI `.spring()` | Physics-based animations with spring dynamics. |
| **Haptics** | Core Haptics (AHAP) | Custom haptic patterns for Seal, Resonance, Transfer ceremonies. |
| **Audio** | AVFoundation + Spatial Audio | Whisper recording/playback with spatial audio support. |
| **NFC** | Core NFC | Object Space binding and ownership transfer via NFC Seals. |
| **UWB** | Nearby Interaction (U1/U2) | Precise spatial awareness for Physical Resonance connections. |
| **Biometric** | LocalAuthentication (Face ID / Touch ID) | Onboarding, authentication, Artifact acceptance, Transfer confirmation. |
| **Local Storage** | Core Data + SQLCipher | Encrypted local database for offline-first operation. |
| **Networking** | gRPC + Protocol Buffers | Efficient, typed, binary protocol for sync and API calls. |
| **Encryption** | CryptoKit + libsodium | AES-256-GCM for data, X25519 for key exchange, Ed25519 for signatures. |
| **Key Storage** | Keychain + Secure Enclave | Private keys never leave the Secure Enclave. |

### 2.2 Client Data Flow

```
User Action (e.g., create Moment)
       │
       ▼
┌──────────────┐
│  Content     │  ← Text, image, audio, video
│  Creation    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Encryption  │  ← Encrypt payload with Space key (AES-256-GCM)
│  Layer       │     Sign with user's Ed25519 private key
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Local DB    │  ← Store encrypted node in Core Data / SQLCipher
│  (Offline)   │     Append to local Memory Line chain
└──────┬───────┘
       │
       ▼ (when online)
┌──────────────┐
│  Sync Engine │  ← CRDT-based sync to server
│  (gRPC)      │     Upload encrypted blob; update metadata
└──────────────┘
```

### 2.3 Offline-First Design

| Scenario | Behavior |
|----------|----------|
| **No connectivity** | User can browse all locally cached Spaces, create Moments, record Whispers. Everything is stored locally and queued for sync. |
| **Partial connectivity** | Sync engine uploads/downloads in priority order: Transfers > Lines > Moments > Whispers. |
| **Restored connectivity** | Queued operations sync automatically. CRDT merge resolves any conflicts without data loss. |

---

## 3. Server Architecture

### 3.1 Services

| Service | Responsibility | Technology |
|---------|---------------|------------|
| **Auth Service** | Device attestation, biometric token issuance, session management, key bundle distribution. | Go + Apple DeviceCheck / App Attest |
| **Sync Service** | Receives encrypted blobs, stores them, distributes to connected devices. CRDT merge logic for metadata. | Go + PostgreSQL |
| **Notification Service** | Sends silent push notifications for Whispers, Artifacts, Transfer requests. | Go + APNs |
| **Artifact Service** | Manages Digital Artifact lifecycle: creation, delivery tracking, expiration, single-use enforcement. | Go + Redis (TTL) |
| **NFC Provisioning Service** | Manages NFC Seal pairing: registers new Seals, handles ownership transfer re-pairing. | Go + PostgreSQL |

### 3.2 What the Server Knows

| Data | Stored? | Encrypted? | Can Server Read? |
|------|---------|-----------|-----------------|
| User's email/phone (optional) | Yes | AES-256 (user key) | ❌ No |
| Space IDs, Line graph | Yes | No (metadata) | ✅ Yes (structural only) |
| Memory Node content | Yes | AES-256-GCM (Space key) | ❌ No |
| Timestamps | Yes | No | ✅ Yes |
| Content hashes | Yes | No | ✅ Yes (for integrity verification) |
| Ed25519 public keys | Yes | No | ✅ Yes (for signature verification) |
| NFC Seal ↔ Space mappings | Yes | No | ✅ Yes |
| Digital Artifact payloads | Yes (temporary) | AES-256-GCM | ❌ No |

### 3.3 What the Server Cannot Do

| Action | Possible? |
|--------|-----------|
| Read a user's Moments, Whispers, or any content | ❌ |
| Identify who a user is connected to by name | ❌ (only anonymous Space IDs) |
| Decrypt Artifact payloads | ❌ |
| Modify the Memory Line (tamper with history) | ❌ (hash chain + client-side verification) |
| Recover a user's data without their device key | ❌ |

---

## 4. Encryption Architecture

### 4.1 Key Hierarchy

```
┌───────────────────────────────────────┐
│        Master Key (Secure Enclave)    │  ← Never leaves the device
│        Generated during onboarding    │
└──────────────┬────────────────────────┘
               │ derives
               ▼
┌───────────────────────────────────────┐
│        Identity Key Pair              │  ← Ed25519 (signing)
│        + X25519 (key exchange)        │     + X25519 (Diffie-Hellman)
└──────────────┬────────────────────────┘
               │ derives per-Space
               ▼
┌───────────────────────────────────────┐
│        Space Key (AES-256)            │  ← One per Space; encrypts all
│        Wrapped by Master Key          │     content in that Space
└──────────────┬────────────────────────┘
               │ shared with Lines
               ▼
┌───────────────────────────────────────┐
│        Line Key (AES-256)             │  ← Derived via X25519 DH between
│        Per-Line shared secret         │     two parties; encrypts shared
│                                       │     content in transit
└───────────────────────────────────────┘
```

### 4.2 Key Exchange for Lines

When a Line is established (via Physical Resonance or Digital Artifact):

1. Both parties perform an **X25519 Diffie-Hellman key agreement**.
2. The shared secret is used to derive a **Line Key**.
3. Space Keys for shared-visibility content are encrypted with the Line Key and exchanged.
4. Each party stores the other's public key and the Line Key in their local Keychain.

### 4.3 Key Recovery

| Scenario | Recovery Method |
|----------|----------------|
| **Lost device** | iCloud Keychain backup (encrypted with user's Apple ID + Secure Enclave key from another trusted device). |
| **New device** | Restore from iCloud backup or transfer from existing device via Apple's device-to-device migration. |
| **All devices lost** | Recovery via pre-generated **Recovery Phrase** (BIP-39 mnemonic, 24 words) that the user stores offline during initial setup. |
| **Death / Inheritance** | Designated **Legacy Contact** (configured in Settings) receives access to specified Spaces after a platform-verified inactivity period. Uses Apple's Digital Legacy program where applicable. |

---

## 5. Data Storage

### 5.1 Client-Side Storage

| Store | Technology | Content |
|-------|-----------|---------|
| **Secure Enclave** | Hardware (Apple T2/M-series) | Master Key, Identity private key |
| **Keychain** | iOS Keychain Services | Space Keys, Line Keys, public keys of Lines |
| **Core Data + SQLCipher** | SQLite (AES-256 encrypted) | Memory Nodes (encrypted payloads), Space metadata, Chronicle state |
| **File System (encrypted)** | iOS Data Protection (Complete) | Large media files (photos, audio) — encrypted at rest by iOS + app-level AES-256 |

### 5.2 Server-Side Storage

| Store | Technology | Content |
|-------|-----------|---------|
| **Encrypted Blob Store** | AWS S3 / Cloudflare R2 (with SSE-C) | Encrypted media blobs. Decryption key is never stored server-side. |
| **Metadata Database** | PostgreSQL (with TDE) | Space IDs, Line graphs, timestamps, content hashes, NFC Seal mappings, public keys |
| **Artifact Cache** | Redis (with TTL) | In-flight Digital Artifacts. Auto-deleted on expiration (24h) or acceptance. |
| **Audit Log** | Immutable append-only log | All Transfer events, Line establishments, and NFC re-pairings (for integrity auditing, not content access). |

### 5.3 Data Residency

| Region | Infrastructure | Applicable Users |
|--------|---------------|-----------------|
| **EU (Frankfurt)** | AWS eu-central-1 / Hetzner | Users who select EU jurisdiction |
| **US (Virginia)** | AWS us-east-1 | Users who select US jurisdiction |
| **Default** | Determined by user's App Store region | Automatic |

---

## 6. Sync Architecture

### 6.1 CRDT-Based Synchronization

LiflinesX uses **Conflict-free Replicated Data Types (CRDTs)** for synchronizing Memory Line state across multiple devices without conflicts.

| Data Type | CRDT Strategy |
|-----------|--------------|
| **Memory Nodes** | Append-only set (G-Set). Nodes are only added, never removed. |
| **Annotations** | Append-only set, linked to parent node. |
| **Line State** | Last-Writer-Wins Register (LWW) for state transitions (with causal ordering). |
| **Space Metadata** | LWW Register for mutable fields (visibility, display name). |

### 6.2 Sync Protocol

```
Client                              Server
  │                                    │
  ├──── Sync Request (last_sync_ts) ──►│
  │                                    │
  │◄── Delta Response (new nodes,  ────┤
  │     annotations, state changes)    │
  │                                    │
  ├──── Upload Queue (local changes) ──►│
  │                                    │
  │◄── Acknowledgment ─────────────────┤
  │                                    │
```

- Sync is **event-driven** (push notification triggers) and **periodic** (background fetch every 15 minutes).
- All sync payloads are encrypted end-to-end; the server routes them without inspection.

---

## 7. Infrastructure & DevOps

### 7.1 Infrastructure

| Component | Choice | Rationale |
|-----------|--------|-----------|
| **Container Orchestration** | Kubernetes (EKS / GKE) | Scalable, proven, cloud-agnostic. |
| **CI/CD** | GitHub Actions | Native integration with codebase. |
| **Monitoring** | Prometheus + Grafana | Metrics, alerting, dashboards. |
| **Logging** | Fluentd → Elasticsearch | Structured logging. No user content in logs. |
| **CDN** | Cloudflare | Edge caching for encrypted blobs (geo-distributed). |
| **DDoS Protection** | Cloudflare + AWS Shield | Critical for high-profile user base. |

### 7.2 Security Operations

| Practice | Detail |
|----------|--------|
| **Penetration Testing** | Quarterly external pen tests by a top-tier firm. |
| **Bug Bounty** | Private bug bounty program (HackerOne, invite-only). |
| **SOC 2 Type II** | Pursue SOC 2 certification within first 18 months. |
| **Incident Response** | Documented IR plan with 1-hour response SLA for critical security events. |
| **Code Review** | All server-side code changes require 2 approvals + automated SAST scan. |

---

## 8. API Design

### 8.1 Protocol

- **Internal services:** gRPC with Protocol Buffers.
- **Client ↔ Server:** gRPC over TLS 1.3 with certificate pinning.
- **No REST API** for core functionality — gRPC provides stronger typing, streaming, and efficiency.
- **Webhook/REST** only for partner integrations (e.g., auction house provenance ingestion).

### 8.2 Key API Domains

| Domain | Endpoints (gRPC services) |
|--------|--------------------------|
| **Auth** | `Authenticate`, `RefreshToken`, `RegisterDevice`, `RevokeDevice` |
| **Spaces** | `CreateSpace`, `GetSpaceMeta`, `TransferSpace` |
| **Lines** | `InitiateLine`, `AcceptLine`, `ArchiveLine`, `SeverLine` |
| **Sync** | `PushNodes`, `PullDelta`, `ResolveConflict` |
| **Artifacts** | `ForgeArtifact`, `GetArtifactStatus`, `AcceptArtifact` |
| **NFC** | `RegisterSeal`, `PairSeal`, `TransferSeal` |
| **Notifications** | `RegisterPushToken`, `GetPendingNotifications` |

---

*Previous: [07 — Market Strategy](./07-market-strategy.md) · Next: [09 — Glossary](./09-glossary.md)*
