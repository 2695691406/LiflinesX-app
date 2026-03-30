# LiflinesX — Information Architecture

> Version 1.0 · Last updated 2026-03-30

---

## 1. App Structure Overview

LiflinesX deliberately minimizes navigation complexity. There is no tab bar, no hamburger menu, and no search bar. The entire app is experienced as a spatial journey through the user's private universe.

```
┌──────────────────────────────────────────────────────────────┐
│                        LiflinesX App                         │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │              Onboarding (First Run Only)                │  │
│  │  Seal → Biometric Unlock → Covenant → First Lifeline   │  │
│  └───────────────────────┬────────────────────────────────┘  │
│                          ▼                                   │
│  ┌────────────────────────────────────────────────────────┐  │
│  │                 My Universe (Home)                      │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐             │  │
│  │  │ My Space │  │Object    │  │Connected │  ...         │  │
│  │  │(Personal)│  │Spaces    │  │Spaces    │              │  │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘             │  │
│  │       │             │             │                    │  │
│  │       ▼             ▼             ▼                    │  │
│  │  ┌──────────────────────────────────────┐              │  │
│  │  │         Space Detail View            │              │  │
│  │  │  Chronicle Feed · Whisper · Info     │              │  │
│  │  └──────────────────────────────────────┘              │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌──────────┐  ┌───────────────┐  ┌───────────────────────┐  │
│  │  Forge   │  │  Vault        │  │  Settings / Identity  │  │
│  │ (Create) │  │ (Private)     │  │                       │  │
│  └──────────┘  └───────────────┘  └───────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. Screen Map

### 2.1 Primary Screens

| # | Screen | Entry Point | Purpose |
|---|--------|-------------|---------|
| H1 | **My Universe** | App launch (authenticated) | The home view. A 3D star-field displaying the user's Personal Space at the center, surrounded by Object Spaces and connected Spaces as celestial nodes. |
| S1 | **Space Detail — Personal** | Tap on personal node in My Universe | The user's own Chronicle Feed, Whispers, and personal metadata. |
| S2 | **Space Detail — Object** | Tap on object node in My Universe | An object's Chronicle Feed, provenance history, and transfer log. |
| S3 | **Space Detail — Connected** | Tap on a connected person's node | Read-only view of shared Chronicle entries from a connected Line. |
| S4 | **Space Detail — Legacy** | Tap on a legacy node | Memorial Space with sealed Lifeline. |

### 2.2 Creation & Interaction Screens

| # | Screen | Entry Point | Purpose |
|---|--------|-------------|---------|
| C1 | **Forge — New Moment** | Long-press anywhere in My Universe | Create a new Chronicle entry (photo, text, video). |
| C2 | **Forge — New Whisper** | Swipe up from bottom in any Space | Record an ambient audio Whisper with optional text. |
| C3 | **Forge — New Object Space** | "+" gesture in My Universe | Create a new Object Space — scan NFC or manual entry. |
| C4 | **Forge — Digital Artifact** | From Line management or Space menu | Craft a 3D connection artifact to send remotely. |

### 2.3 Connection Screens

| # | Screen | Entry Point | Purpose |
|---|--------|-------------|---------|
| L1 | **Physical Resonance** | Two devices brought close together (UWB detection) | Face-to-face Line establishment with visual halo, haptic crescendo, and light-beam animation. |
| L2 | **Artifact Forge** | Settings → Invite or Space menu → Connect | Forge a unique 3D Digital Artifact to send via iMessage, email, etc. |
| L3 | **Artifact Landing** | Opened from a received Digital Artifact deep link | The incoming artifact "meteor" animation and biometric confirmation to accept the Line. |
| L4 | **Transfer Ceremony** | Object Space → Transfer Ownership | Initiate ownership transfer of an Object Space (NFC or online). |

### 2.4 System Screens

| # | Screen | Entry Point | Purpose |
|---|--------|-------------|---------|
| V1 | **Vault** | Gesture (e.g., two-finger swipe down) in My Universe | Access to private, self-only Chronicle entries. A hidden journal. |
| I1 | **Identity & Settings** | Long-press on personal seal in My Universe | Manage biometric settings, encryption keys, export, and account. |
| I2 | **Line Management** | From Identity & Settings | View, archive, or sever existing Lines. |
| I3 | **Notification Center** | Edge swipe or subtle indicator dot | Minimalist list of pending Artifacts, Whisper deliveries, and Transfer requests. No badge counts. |

---

## 3. Navigation Model

### 3.1 Spatial Navigation (Primary)

The primary navigation is **spatial, not hierarchical**. Users move through their universe by:

1. **Pan & Zoom** — Pinch to zoom in/out of the star-field to see more or fewer Spaces.
2. **Tap to Enter** — Tap a celestial node to fly into that Space's detail view.
3. **Swipe to Return** — Swipe from the left edge or pinch out to fly back to the universe view.

### 3.2 Gesture Map

| Gesture | Context | Action |
|---------|---------|--------|
| **Tap** | Universe view | Enter a Space |
| **Long Press** | Universe view | Open Forge (create new entry) |
| **Pinch In/Out** | Universe view | Zoom into/out of the star-field |
| **Swipe Up** | Any Space detail | Open Whisper recorder |
| **Swipe Left Edge** | Any detail view | Return to parent view (fly-back) |
| **Two-Finger Swipe Down** | Universe view | Open Vault |
| **Long Press on Seal** | Universe view | Open Identity & Settings |
| **Bring Phone Close** | Anywhere (UWB detected) | Trigger Physical Resonance |

### 3.3 No Tab Bar

LiflinesX intentionally omits a persistent bottom tab bar. The universe view serves as the singular home. All destinations are reachable through spatial interaction and gestures. This reinforces the feeling of a living space rather than an app with compartments.

---

## 4. User Flows

### 4.1 Daily Use — Record a Moment

```
My Universe → Long Press → Forge: New Moment
→ Capture photo / Write text → Select visibility (Self / Linked / Selective)
→ Confirm → Entry sealed into Chronicle → Return to Universe
```

### 4.2 Daily Use — Listen to a Whisper

```
My Universe → Tap Connected Space (glowing node indicates new Whisper)
→ Space Detail → Whisper Thread → Play audio (haptic feedback synced)
→ Optional: Swipe Up → Record Echo → Delivered to their universe
→ Return
```

### 4.3 New Connection — Face to Face

```
Both users open LiflinesX → Bring phones close
→ UWB detects proximity → Screen: halos appear, haptic crescendo
→ Phones touch → Light beam animation → Line established
→ New node appears in both Universes
```

### 4.4 New Connection — Remote

```
My Universe → Identity → Invite → Forge Artifact
→ Swipe to sculpt 3D geometry → Set expiration (max 24h)
→ Share via iMessage / Email → Wait for acceptance
→ Recipient opens Artifact → Biometric confirm → Line established
→ New node appears in both Universes
```

### 4.5 Object Onboarding — NFC

```
My Universe → "+" gesture → Forge: New Object Space
→ Prompt: "Touch the object's seal" → Tap NFC chip
→ Object Space created / linked → Add first memory (photo, audio, note)
→ Object node appears in Universe
```

### 4.6 Ownership Transfer

```
Object Space → Menu → Transfer Ownership
→ Select method: NFC (face-to-face) or Online
→ NFC: New owner taps chip → Confirm biometric → Transfer animation (flowing Line)
→ Online: Send transfer request → Recipient confirms
→ Ownership updated → Mainline authority transfers
→ Previous owner retains retroactive annotation rights for their era
```

---

## 5. Screen Hierarchy Diagram

```
                        ┌────────────┐
                        │  App Launch │
                        └─────┬──────┘
                              │
                    ┌─────────┴──────────┐
                    │                    │
              First Run?            Returning?
                    │                    │
                    ▼                    ▼
           ┌──────────────┐     ┌──────────────┐
           │  Onboarding  │     │  Biometric    │
           │  Flow        │     │  Unlock       │
           └──────┬───────┘     └──────┬────────┘
                  │                    │
                  └────────┬───────────┘
                           ▼
                  ┌──────────────────┐
                  │   My Universe    │ ← Home
                  │   (Star-field)   │
                  └────────┬─────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
   ┌─────────────┐ ┌─────────────┐ ┌──────────────┐
   │ Personal    │ │ Object      │ │ Connected    │
   │ Space       │ │ Space       │ │ Space        │
   │ Detail      │ │ Detail      │ │ Detail       │
   └─────┬───────┘ └─────┬───────┘ └──────────────┘
         │               │
    Chronicle        Chronicle
      Feed             Feed
         │               │
   ┌─────┴────┐    ┌─────┴────┐
   │ Forge    │    │ Transfer │
   │ Moment   │    │ Ceremony │
   │ Whisper  │    └──────────┘
   └──────────┘
```

---

*Previous: [01 — Core Concepts](./01-core-concepts.md) · Next: [03 — Connection System](./03-connection-system.md)*
