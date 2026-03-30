# LiflinesX — Connection System

> Version 1.0 · Last updated 2026-03-30

---

## Overview

Connections in LiflinesX are called **Lines**. A Line is the encrypted, bilateral bond between two Spaces. Unlike conventional "add friend" or "follow" mechanics, establishing a Line is a deliberate, ritualistic act — designed to feel significant, private, and beautiful.

There are two primary methods for establishing a Line:

| Method | Scenario | Technology |
|--------|----------|------------|
| **Physical Resonance** | Face-to-face meeting | UWB (Ultra-Wideband), NFC, Taptic Engine |
| **Digital Artifact** | Remote / cross-timezone | End-to-end encrypted payload, biometric confirmation |

---

## 1. Physical Resonance — Face-to-Face Connection

### 1.1 Concept

Physical Resonance simulates the sensation of two celestial bodies drawing toward each other and locking into orbit. It leverages Apple's **UWB (U1/U2 chip)** for precise spatial awareness and the **Taptic Engine** for haptic feedback that creates a visceral "magnetic pull" as devices approach.

### 1.2 Human Line — Person ↔ Person

#### Trigger

Both users have LiflinesX open (foreground or background with Bluetooth/UWB active). No explicit action is required to "start scanning."

#### Interaction Sequence

| Phase | Distance | Visual | Haptic | Audio |
|-------|----------|--------|--------|-------|
| **1. Detection** | < 3 meters | A faint, warm halo appears at the edge of the user's Universe screen, in the direction of the other device. | None | None |
| **2. Approach** | 3m → 30cm | The halo intensifies and expands. Both Universes' star-fields begin to gently distort toward the edge, as if pulled by gravity. | Slow, rhythmic pulse — like a heartbeat — gradually increasing in frequency. | Very faint, low-frequency hum, rising in pitch. |
| **3. Convergence** | < 30cm | The two halos overlap and merge into a brilliant, fluid light bridge spanning both screens. A confirmation prompt appears: *"Establish a Line with [Name]?"* | Strong, steady pulse. | Harmonic resonance tone. |
| **4. Confirmation** | Touching / < 5cm | Both users confirm (tap or Face ID). A single, decisive burst of light flows between screens. The Line materializes. | One crisp, decisive tap — like a lock clicking into place. | A deep, satisfying resonant "lock" sound. |
| **5. Completion** | Any | A new celestial node appears in both Universes, gently pulsing as it settles into orbit. A translucent card shows the Line's creation timestamp. | Gentle fade-out vibration. | Soft ambient tone fading to silence. |

#### Technical Requirements

| Requirement | Detail |
|-------------|--------|
| **UWB (U1/U2 chip)** | Precise distance and direction measurement for directional halo rendering. |
| **Bluetooth LE** | Fallback for initial device discovery if UWB is unavailable. |
| **Taptic Engine** | Custom haptic patterns for heartbeat, crescendo, and lock effects. |
| **Peer-to-peer encryption** | Key exchange occurs during the convergence phase using a Diffie-Hellman key agreement over a secure UWB channel. |
| **Mutual consent** | Both devices must independently confirm; unilateral connection is impossible. |

#### Privacy Safeguards

- UWB scanning does **not** broadcast user identity. Only an anonymous, rotating beacon is emitted.
- No connection metadata is logged until both parties confirm.
- If either user declines or walks away, the interaction is discarded with zero trace.

---

### 1.3 Object Line — Person ↔ Object

#### Concept

Every high-value physical object can be fitted with a **LiflinesX NFC Seal** — a beautifully designed, discreet NFC chip or micro-plaque. Touching the object's Seal with a phone "awakens" its digital Space.

#### Interaction Sequence

| Phase | Action | Visual | Haptic |
|-------|--------|--------|--------|
| **1. Approach** | User brings phone near the object's NFC Seal. | Screen dims slightly, preparing for the reveal. | Faint anticipatory pulse. |
| **2. Contact** | Phone touches the Seal (NFC read). | A water-ripple animation radiates from the contact point, dissolving the current view and revealing the Object Space beneath. | A single, solid "thud" — the feeling of touching something real. |
| **3. Space Revealed** | — | The Object Space fades in with spatial depth: the object's name, a hero image, and the beginning of its Chronicle Feed float on frosted glass layers. | Gentle settling vibration. |
| **4. Action** | User can record a new memory, update provenance, or simply browse. | Standard Space Detail interactions. | Standard interaction haptics. |

#### NFC Seal Hardware

| Attribute | Specification |
|-----------|---------------|
| **Form Factor** | Thin adhesive disc (15mm Ø), engraved metal plaque, or embedded chip (for watches, frames, etc.). |
| **Material** | Surgical-grade stainless steel (plaque) or medical-grade adhesive (disc). |
| **NFC Standard** | NFC Forum Type 4 Tag (ISO 14443-4). |
| **Storage** | Contains only the encrypted `space_id` reference — no sensitive data on-chip. |
| **Security** | AES-128 encrypted payload; paired exclusively to the owning account. |
| **Branding** | Minimalist LiflinesX sigil etched or embossed. |

---

## 2. Digital Artifact — Remote Connection

### 2.1 Concept

When face-to-face connection is not possible, LiflinesX enables remote Line establishment through **Digital Artifacts** — unique, time-limited, cryptographically signed 3D objects that are forged by the inviter and sent to the invitee.

A Digital Artifact is **not** a link, a QR code, or a text string. It is an immersive, interactive 3D experience that feels like receiving a physical gift.

### 2.2 Lifecycle

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│  Forged  │ ──► │  Sent    │ ──► │ Received │ ──► │ Accepted │
│          │     │          │     │          │     │          │
└──────────┘     └──────────┘     └──────────┘     └──────────┘
     │                                  │                │
     │ Expired (24h)                    │ Declined       │ Line
     ▼                                  ▼                ▼ Created
┌──────────┐                     ┌──────────┐     ┌──────────┐
│ Dissolved│                     │ Dissolved│     │ Line     │
│ (no trace)│                    │ (no trace)│    │ Active   │
└──────────┘                     └──────────┘     └──────────┘
```

### 2.3 Forging the Artifact

#### Interaction Flow

| Step | User Action | System Response |
|------|-------------|-----------------|
| **1. Initiate** | User selects "Forge an Artifact" from Identity or Space menu. | Screen transitions to a dark, empty canvas with subtle particle effects — the Artifact Forge. |
| **2. Sculpt** | User swipes and drags on screen — each gesture shapes a unique 3D polyhedron. | The Artifact takes form in real-time: a semi-transparent, slowly rotating geometric solid with dynamic internal light patterns. Each Artifact is procedurally unique based on the user's gestures. |
| **3. Imbue** | Optionally, user can record a 5-second Whisper to embed inside the Artifact (a voice message heard upon acceptance). | A glowing core appears inside the polyhedron, pulsing with the Whisper's audio amplitude. |
| **4. Seal** | User confirms with Face ID / Touch ID. | The Artifact "crystallizes" — edges sharpen, light stabilizes. A 24-hour countdown begins. |
| **5. Share** | User selects a delivery method: iMessage, email, AirDrop, or direct link. | The Artifact is packaged as a rich, interactive card (using iMessage App Extension or Universal Link). |

#### Artifact Properties

| Property | Detail |
|----------|--------|
| `artifact_id` | Unique cryptographic identifier. |
| `forger_space_id` | The Space of the user who created the Artifact. |
| `geometry_seed` | The procedural parameters derived from the user's sculpting gestures. |
| `whisper_payload` | Encrypted audio (optional, ≤ 5 seconds). |
| `expires_at` | Creation time + 24 hours. Non-extendable. |
| `status` | `forged` → `sent` → `received` → `accepted` / `dissolved` |
| `single_use` | `true` — The Artifact can only be accepted once and by one recipient. |

### 2.4 Receiving & Accepting the Artifact

#### Interaction Flow

| Step | User Action | System Response |
|------|-------------|-----------------|
| **1. Receive** | Recipient taps the rich card in iMessage / email / link. | LiflinesX opens. If the user is new, they are prompted to complete Onboarding first. |
| **2. Meteor Landing** | — | The Artifact appears as a luminous meteor streaking into the user's Universe, trailing light particles. It lands and hovers at the center of the screen, rotating slowly. |
| **3. Inspect** | User can rotate and zoom the Artifact with gestures. If a Whisper is embedded, a faint glow indicates "tap to listen." | Audio plays with spatial audio and synchronized haptics. |
| **4. Accept** | User long-presses the Artifact and authenticates with Face ID / Touch ID. | The Artifact "melts" and dissolves into a stream of light that flows outward from the center, forming the new Line. A new celestial node materializes in the user's Universe. |
| **5. Decline** | User swipes the Artifact away, or lets it expire. | The Artifact fades into transparent particles and vanishes — "as if it never existed." |

### 2.5 Security & Privacy

| Measure | Detail |
|---------|--------|
| **End-to-end encryption** | The Artifact payload is encrypted with a one-time key derived from both parties' public keys. |
| **Single-use** | An Artifact can only be accepted once. After acceptance or expiration, the cryptographic material is destroyed. |
| **No forwarding** | Artifacts cannot be forwarded, copied, or screenshotted (DRM-protected rich card). |
| **Zero metadata leakage** | If declined or expired, no record of the invitation attempt is stored on either side. |
| **Time-limited** | 24-hour hard expiration. No renewals. The inviter must forge a new Artifact if the first one expires. |

---

## 3. Connection Management

### 3.1 Line Directory

Active Lines are not presented as a flat "friends list." Instead, they are visible as celestial nodes orbiting the user's Personal Space in the Universe view. Users can access a structured Line Directory from Settings for administrative purposes.

### 3.2 Archiving a Line

Either party may choose to archive a Line. An archived Line:
- Stops all Chronicle synchronization.
- Preserves all shared memories in their historical state.
- Removes the node from active Universe view (moves to a faded "archived orbit" accessible via settings).

### 3.3 Severing a Line

Severing is the permanent, irreversible termination of a Line.
- Shared memories are retained by both parties in read-only, sealed state.
- No notification is sent to the other party (they will simply notice the node has dimmed and is no longer updating).
- Severed Lines cannot be re-established; a completely new Line must be forged.

---

*Previous: [02 — Information Architecture](./02-information-architecture.md) · Next: [04 — Memory Line System](./04-memory-line-system.md)*
