# LiflinesX — Memory Line System

> Version 1.0 · Last updated 2026-03-30

---

## Overview

The **Memory Line** is the core data structure that powers every Space in LiflinesX. It is an append-only, immutable chain of memory nodes — a living provenance record that captures the full history of a person, object, or relationship across time and ownership.

The Memory Line draws from the principles of blockchain and soul-bound tokens (SBTs), but applies them to emotional narratives rather than financial transactions.

---

## 1. Data Model

### 1.1 Memory Node

A **Memory Node** is the atomic unit of the Memory Line. Once created and sealed, it is permanently immutable.

```
┌──────────────────────────────────────────────────┐
│                  Memory Node                      │
├──────────────────────────────────────────────────┤
│  node_id          : UUID (globally unique)       │
│  space_id         : UUID (parent Space)          │
│  author_id        : UUID (creator's Space)       │
│  node_type        : Moment | Whisper | Milestone │
│                     | Transfer | Witness          │
│  created_at       : ISO 8601 timestamp           │
│  content_hash     : SHA-256 of encrypted payload │
│  parent_node_id   : UUID | null (prev in chain)  │
│  era_id           : UUID (ownership era)         │
│  visibility       : self | linked | selective    │
│  signature        : Ed25519 digital signature    │
│  witnesses[]      : UUID[] (confirming Spaces)   │
│  annotations[]    : Annotation[] (see §1.2)      │
│  payload          : encrypted blob               │
│                     (text, image, audio, video,   │
│                      metadata)                    │
└──────────────────────────────────────────────────┘
```

### 1.2 Annotation

An **Annotation** is a supplementary addition to an existing Memory Node. Unlike nodes themselves, annotations are attached *after* the original node is sealed — but they never modify the original content.

```
┌──────────────────────────────────────────────────┐
│                   Annotation                      │
├──────────────────────────────────────────────────┤
│  annotation_id    : UUID                         │
│  parent_node_id   : UUID (the node annotated)    │
│  author_id        : UUID (annotator's Space)     │
│  annotation_type  : retroactive_memory           │
│                     | visitor_comment             │
│                     | resonance (emotional react) │
│  created_at       : ISO 8601 timestamp           │
│  is_retroactive   : boolean                      │
│  retroactive_ref  : ISO 8601 | null (the time    │
│                     period the memory refers to)  │
│  content_hash     : SHA-256                      │
│  signature        : Ed25519 digital signature    │
│  payload          : encrypted blob               │
└──────────────────────────────────────────────────┘
```

### 1.3 Ownership Era

An **Era** represents a continuous period of ownership within an Object Space. When ownership transfers, a new Era begins. Eras are fundamental to the permission model.

```
┌──────────────────────────────────────────────────┐
│                  Ownership Era                    │
├──────────────────────────────────────────────────┤
│  era_id           : UUID                         │
│  space_id         : UUID (Object Space)          │
│  owner_id         : UUID (owner's Personal Space)│
│  started_at       : ISO 8601 timestamp           │
│  ended_at         : ISO 8601 | null (current     │
│                     owner → null)                 │
│  transfer_node_id : UUID (the Transfer node that │
│                     initiated this era)           │
│  predecessor_era  : UUID | null                  │
│  successor_era    : UUID | null                  │
└──────────────────────────────────────────────────┘
```

---

## 2. Immutability Guarantees

### 2.1 Principles

| Principle | Description |
|-----------|-------------|
| **Append-Only** | New Memory Nodes are only ever added to the end of the chain. No node is ever updated in-place or removed. |
| **Content-Addressed** | Each node's `content_hash` is derived from its payload. Any tampering would invalidate the hash. |
| **Cryptographically Signed** | Every node and annotation carries the author's Ed25519 digital signature, proving authorship. |
| **Hash-Chained** | Each node references its predecessor via `parent_node_id`, forming a tamper-evident chain. |
| **Verifiable** | Any party with read access can independently verify the integrity of the entire Memory Line by walking the hash chain. |

### 2.2 What Cannot Be Done

| Action | Allowed? | Rationale |
|--------|----------|-----------|
| Edit a sealed node's content | ❌ No | Immutability is absolute. |
| Delete a node | ❌ No | History is permanent. |
| Reorder nodes | ❌ No | Chronological order is enforced by timestamps and hash chaining. |
| Backdate a node | ❌ No | `created_at` is server-attested and signed. |
| Forge another user's signature | ❌ No | Ed25519 signatures are cryptographically bound to the author's key pair. |

### 2.3 What Can Be Done

| Action | Allowed? | Mechanism |
|--------|----------|-----------|
| Add a new node to the chain | ✅ Yes | If user has Mainline Authority (see §3). |
| Annotate an existing node | ✅ Yes | Annotations are separate, appended records (see §3.3). |
| Change visibility of own nodes | ✅ Yes | Visibility is a metadata flag; content remains unchanged. |

---

## 3. Permission Model

### 3.1 Roles

| Role | Scope | Permissions |
|------|-------|-------------|
| **Current Owner** | The user holding active ownership of the Space. | Full Mainline Authority: create new nodes, manage visibility, initiate transfers, invite witnesses. |
| **Previous Owner** | A user who previously owned the Space (for Object Spaces). | Retroactive Annotation: can add annotations to nodes within their historical Era. Cannot create new Mainline nodes. |
| **Witness** | A user who co-signed a specific Memory Node. | Read access to the witnessed node; can add annotations to that specific node. |
| **Linked Viewer** | A user connected to the Space via an active Line. | Read access to nodes with `linked` or `selective` (if selected) visibility. Can add `visitor_comment` annotations to visible nodes (if enabled by owner). |
| **Platform** | LiflinesX system. | Zero read access to decrypted content. Can verify hash chain integrity. Can attest timestamps. |

### 3.2 Mainline Authority

**Mainline Authority** is the primary write permission for a Space. Only one entity holds Mainline Authority at any given time.

- For **Personal Spaces**: The user always holds Mainline Authority over their own Space.
- For **Object Spaces**: The current owner holds Mainline Authority. This transfers during ownership handover.
- For **Legacy Spaces**: The designated estate holder or heir holds Mainline Authority.

### 3.3 Retroactive Annotation (Time-Space Recall)

After ownership transfer, the previous owner retains the ability to add context to their own era:

| Rule | Detail |
|------|--------|
| **Scope** | Previous owners can only annotate nodes within their own Era boundaries (`era.started_at` to `era.ended_at`). |
| **Labeling** | All retroactive annotations carry `is_retroactive: true` and a visible "Added later" badge in the UI. |
| **Separation** | Retroactive annotations appear as visual "branches" off the main Memory Line, never inline. |
| **Non-destructive** | Retroactive annotations cannot modify, obscure, or override the original node content. |

---

## 4. Social Consensus — Witnessed Memories

### 4.1 Concept

A memory becomes richer and more trustworthy when multiple parties attest to it. LiflinesX implements a **Witness** mechanism that allows Memory Nodes to be "co-signed" by participants.

### 4.2 Flow

```
┌──────────┐     ┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│  Owner   │     │  Create     │     │  Invite      │     │  Witness     │
│  creates │ ──► │  Memory     │ ──► │  Witnesses   │ ──► │  Confirms    │
│  node    │     │  Node       │     │  (Line req)  │     │  (Biometric) │
└──────────┘     └─────────────┘     └──────────────┘     └──────┬───────┘
                                                                  │
                                                                  ▼
                                                          ┌──────────────┐
                                                          │  Node becomes│
                                                          │  "Confirmed  │
                                                          │   Memory"    │
                                                          └──────────────┘
```

### 4.3 Witness Rules

| Rule | Detail |
|------|--------|
| **Invitation required** | Only the node's author can invite Witnesses. |
| **Must be Lined** | Witnesses must have an active Line with the node's Space. |
| **Biometric confirmation** | Accepting a Witness invitation requires Face ID / Touch ID. |
| **Visual indicator** | Witnessed nodes display a special "Confirmed Memory" badge with the number of co-signers. |
| **Immutable** | Once confirmed, a Witness attestation cannot be revoked. |

### 4.4 Visitor Interaction

Beyond core Witnesses, other Linked viewers can interact with public Memory Nodes:

| Interaction | Description |
|-------------|-------------|
| **Resonance** | A silent, anonymous acknowledgment — the equivalent of a private nod, not a "like." The node glows slightly brighter. No count is displayed. |
| **Visitor Comment** | A text annotation visible to the node author and other Linked viewers. Appended as an Annotation of type `visitor_comment`. |

---

## 5. Ownership Transfer (Handover Ceremony)

### 5.1 Overview

Transferring ownership of an Object Space is one of the most significant actions in LiflinesX. It involves transferring Mainline Authority, starting a new Era, and optionally unlocking a departing message from the previous owner.

### 5.2 Transfer Methods

| Method | Scenario | Mechanism |
|--------|----------|-----------|
| **NFC Handover** | Face-to-face (auction, gift, inheritance ceremony) | New owner taps the object's NFC Seal; both parties confirm via biometric. |
| **Online Transfer** | Remote (cross-border sale, estate distribution) | Current owner initiates transfer request in-app; new owner accepts with biometric confirmation. |

### 5.3 NFC Handover Flow

| Step | Action | System |
|------|--------|--------|
| 1 | Current owner initiates transfer from Object Space menu. | Object Space enters "Transfer Mode" — visual: the Space's border begins to slowly pulse. |
| 2 | New owner taps the object's NFC Seal with their phone. | NFC reads `space_id`; system verifies transfer mode is active and the new owner's identity. |
| 3 | Both parties confirm via Face ID. | Dual biometric verification completes the cryptographic key rotation. |
| 4 | — | **Transfer Animation:** A flowing line of light (the Line) visibly migrates from the previous owner's universe to the new owner's. The previous owner's node for this object fades to a softer glow (archived, not deleted). |
| 5 | Optional: Previous owner's "Parting Whisper" is unlocked. | If the previous owner recorded a farewell message, it plays with spatial audio as the object settles into the new owner's universe. |
| 6 | — | A `Transfer` node is sealed into the Memory Line, marking the era transition. New Era begins. |

### 5.4 Online Transfer Flow

| Step | Action | System |
|------|--------|--------|
| 1 | Current owner selects "Transfer Ownership" → "Online Transfer." | A transfer request is created, containing the `space_id` and proposed new owner. |
| 2 | Current owner selects the recipient from their Lines (or enters a Digital Artifact if unconnected). | Transfer request is encrypted and sent. |
| 3 | Recipient receives a notification: "An object wishes to join your universe." | The object appears as a gently orbiting entity at the edge of the recipient's Universe. |
| 4 | Recipient confirms with biometric. | Key rotation, era transition, and Transfer node creation — same as NFC flow. |
| 5 | Transfer animation plays on both devices (if both are online simultaneously). | Otherwise, each party sees the animation the next time they open the app. |

### 5.5 Post-Transfer State

| Aspect | Previous Owner | New Owner |
|--------|---------------|-----------|
| **Mainline Authority** | Revoked | Granted |
| **Read Access** | Retains read access to all nodes from their Era(s) | Full read access to entire Memory Line history |
| **Write Access** | Retroactive Annotation only (within their Era) | Full Mainline Authority |
| **Object Node in Universe** | Fades to archived appearance | Appears as active, bright node |
| **NFC Seal** | No longer responds to their device for this Space | Paired to new owner's account |

---

## 6. Memory Line Visualization

### 6.1 Timeline View

The Memory Line is visually represented as a flowing, vertical timeline within a Space Detail view:

```
Present ─────────────────────────────────────── Past
   │                                              │
   ●─── New Moment (Today)                        │
   │                                              │
   ●─── Whisper (3 days ago)                      │
   │         └── Echo from Alice                  │
   │                                              │
   ◆─── Milestone: Annual Service (1 month ago)   │
   │                                              │
   ⇌─── Transfer: From James to You (6 months)    │
   │         └── James's Parting Whisper           │
   │                                              │
   ├─── ERA BOUNDARY ─────────────────────────────┤
   │    (James's Era)                              │
   │                                              │
   ●─── Moment: First day in my collection        │
   │         └── [Added later] James's reflection  │
   │                                              │
   ⊕─── Confirmed Memory: Acquisition at          │
   │    Christie's — Witnessed by 2 parties        │
   │                                              │
   ├─── ERA BOUNDARY ─────────────────────────────┤
   │    (Original Era)                             │
   │                                              │
   ◆─── Milestone: Created / Manufactured          │
   │                                              │
```

### 6.2 Era Visualization

Each ownership era has a distinct visual treatment:
- **Current Era:** Full brightness, full color palette.
- **Previous Eras:** Slightly muted, with a subtle sepia or cool-toned wash — evoking the feeling of looking at history.
- **Era Boundaries:** A thin, luminous horizontal divider with the transfer date and the names of the parties involved.

---

*Previous: [03 — Connection System](./03-connection-system.md) · Next: [05 — Onboarding Experience](./05-onboarding-experience.md)*
