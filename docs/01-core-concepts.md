# LiflinesX — Core Concepts

> Version 1.0 · Last updated 2026-03-30

---

## Overview

LiflinesX is built on four foundational primitives. Every feature, screen, and interaction in the product derives from these concepts.

```
┌─────────────────────────────────────────────────────────┐
│                    The Private Universe                  │
│                                                         │
│   ┌─────────┐   ┌─────────┐   ┌─────────┐              │
│   │ Space A │───│ Space B │───│ Space C │  ...          │
│   │ (Person)│   │ (Object)│   │ (Person)│              │
│   └────┬────┘   └────┬────┘   └────┬────┘              │
│        │             │             │                    │
│   Chronicle     Chronicle     Chronicle                │
│    Feed          Feed          Feed                     │
│        │             │             │                    │
│   Whisper &     Whisper &     Whisper &                 │
│    Echo          Echo          Echo                     │
│                                                         │
│   ════════════ Lines (Connections) ════════════          │
└─────────────────────────────────────────────────────────┘
```

---

## 1. The Space — Private Universe

### Definition

A **Space** is the fundamental unit of identity in LiflinesX. Every entity — whether a person, an object, an estate, or even a pet — has exactly one Space. A Space is a self-contained, visually immersive "universe" that houses all memories, connections, and metadata associated with that entity.

### Types of Spaces

| Type | Description | Example |
|------|-------------|---------|
| **Personal Space** | The user's own private universe. Created during onboarding. | John's Space |
| **Object Space** | A dedicated universe for a physical possession. | "Patek Philippe Ref. 5711 — Serial #4839201" |
| **Estate Space** | A collective Space representing a property or estate. | "Villa Medici, Lake Como" |
| **Legacy Space** | A memorial Space for a person who has passed, maintained by heirs. | "In Memory of Eleanor R." |

### Visual Representation

- The initial view of any Space is a **calm, 3D star-field or nebula** — not a flat profile page.
- Each connected entity (person or object) appears as a **glowing celestial node** within the Space.
- The visual density and luminosity of the Space evolve over time as more Lifelines are recorded.

### Key Properties

| Property | Description |
|----------|-------------|
| `space_id` | Globally unique, cryptographically generated identifier. |
| `type` | `personal` · `object` · `estate` · `legacy` |
| `owner_id` | The user who currently holds primary authority over this Space. |
| `created_at` | Immutable creation timestamp. |
| `seal` | The user's unique digital seal (generated during onboarding). |
| `visibility` | `private` (default) · `linked` (visible only to connected Lines). |

---

## 2. The Line — Exclusive Connection

### Definition

A **Line** is an intentional, encrypted, bilateral connection between two Spaces. Lines replace the concepts of "following," "friending," or "subscribing." They are designed to be rare, deliberate, and ritualistic.

### Principles

1. **Bilateral by default** — A Line requires explicit consent from both parties.
2. **Ceremony over convenience** — Establishing a Line is a meaningful event, not a casual tap.
3. **Finite and precious** — Users are gently encouraged (not hard-limited) to maintain a small number of Lines, reinforcing quality over quantity.
4. **Encrypted end-to-end** — All data flowing through a Line is encrypted; even LiflinesX servers cannot decrypt it.

### Line Types

| Type | Participants | Establishment Method |
|------|-------------|---------------------|
| **Human Line** | Person ↔ Person | Physical Resonance or Digital Artifact (see [Connection System](./03-connection-system.md)). |
| **Object Line** | Person ↔ Object | NFC tap on object's embedded chip, or in-app binding. |
| **Legacy Line** | Person ↔ Legacy Space | Granted by the estate holder or through a time-locked inheritance trigger. |
| **Witness Line** | Person ↔ Memory Node | A "co-signature" confirming presence at a specific event (see [Memory Line](./04-memory-line-system.md)). |

### Line States

```
[ Dormant ] → [ Initiated ] → [ Pending Acceptance ] → [ Active ] → [ Archived ]
                                                                  ↘ [ Severed ]
```

| State | Description |
|-------|-------------|
| **Dormant** | A pre-Line state — the Digital Artifact has been forged but not yet sent. |
| **Initiated** | One party has sent a connection request (Physical Resonance detected or Artifact sent). |
| **Pending** | The other party has received the request but not yet confirmed. |
| **Active** | Both parties confirmed. The Line is live; Chronicle entries flow between Spaces. |
| **Archived** | The Line is preserved in history but no longer active. Both parties retain their view of shared memories. |
| **Severed** | One party has permanently broken the Line. Shared memories remain but are sealed. |

---

## 3. Chronicle Feed — Timeline of Moments

### Definition

The **Chronicle Feed** is the strictly chronological stream of memory entries within a Space. It is the anti-feed: no algorithm, no ranking, no engagement optimization.

### Principles

| Principle | Detail |
|-----------|--------|
| **Chronological only** | Entries are sorted by creation timestamp, newest first. No "Top Stories." |
| **No vanity metrics** | No like counts, no share buttons, no comment counts visible publicly. |
| **Delivered, not read** | The only status indicator is "Delivered to their universe" — never "Seen" or "Read." |
| **Append-only** | Once published, a Chronicle entry cannot be edited or deleted — only annotated (see [Memory Line](./04-memory-line-system.md)). |

### Entry Types

| Type | Icon | Description |
|------|------|-------------|
| **Moment** | ◉ | A photo, video, or text snapshot — the primary Chronicle unit. |
| **Whisper** | 〰 | An ambient audio clip (≤ 30 seconds) with optional text overlay. See §4 below. |
| **Milestone** | ✦ | A significant life event or object event (acquisition, restoration, exhibition). |
| **Transfer** | ⇌ | Ownership change of an Object Space (see [Memory Line — Transfer](./04-memory-line-system.md#transfer)). |
| **Witness** | ⊕ | A co-signed memory node confirmed by multiple parties. |

### Visibility Scopes

| Scope | Who Can See |
|-------|-------------|
| **Self** | Only the Space owner. A purely private journal entry. |
| **Linked** | Visible to all active Lines connected to this Space. |
| **Selective** | Visible only to specific Lines chosen by the owner. |

---

## 4. Whisper & Echo — Ambient Expression

### Definition

**Whisper** is a unique content format that prioritizes ambient, non-structured emotional expression over polished media. A Whisper captures a fleeting feeling — the sound of rain, a murmured thought, the ticking of a grandfather clock — and preserves it as a first-class Chronicle entry.

**Echo** is the response: when a connected Line receives a Whisper, they can reply with their own ambient moment, creating a gentle, asynchronous conversation that feels more like two people sitting in adjacent rooms than texting.

### Whisper Specifications

| Attribute | Specification |
|-----------|---------------|
| **Audio Duration** | 5–30 seconds |
| **Audio Format** | Spatial Audio (when captured on supported devices) |
| **Text Overlay** | Optional; max 140 characters; displayed as a translucent caption over the waveform visualization. |
| **Visual** | Animated waveform rendered in the user's Space color palette; no image required. |
| **Haptic Signature** | On playback, a subtle Taptic Engine pattern synchronized with the audio amplitude. |

### Echo Specifications

| Attribute | Specification |
|-----------|---------------|
| **Trigger** | Only available after receiving a Whisper from a connected Line. |
| **Format** | Same as Whisper (audio + optional text). |
| **Threading** | An Echo is visually and logically linked to its parent Whisper, forming a Whisper Thread. |
| **Limit** | One Echo per Whisper per person — reinforcing thoughtfulness. |

### Interaction Sound Design

Whispers and Echoes do not use conventional notification sounds. Instead:
- **Incoming Whisper:** A faint, organic sound — water droplet, distant wind chime, paper turning.
- **Outgoing Whisper:** A soft exhale-like audio cue confirming "delivered to their universe."
- **Echo Received:** A gentle harmonic resonance layered over the original Whisper's tone.

---

## Concept Relationships

```
┌──────────────┐
│    Space      │  ← The container for identity & memory
│  (Universe)   │
└──────┬───────┘
       │ contains
       ▼
┌──────────────┐
│  Chronicle    │  ← The chronological stream of entries
│   Feed        │
└──────┬───────┘
       │ entries include
       ▼
┌──────────────┐     ┌──────────────┐
│   Moment     │     │   Whisper    │  ← Content types within the Chronicle
│  Milestone   │     │    Echo      │
│  Transfer    │     │              │
└──────────────┘     └──────┬───────┘
                            │ threaded
                            ▼
                     ┌──────────────┐
                     │   Echo       │
                     │  (Response)  │
                     └──────────────┘

┌──────────────┐
│    Line       │  ← The encrypted connection between Spaces
│ (Connection)  │
└──────────────┘
```

---

*Previous: [00 — Product Overview](./00-product-overview.md) · Next: [02 — Information Architecture](./02-information-architecture.md)*
