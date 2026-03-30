# LiflinesX — Onboarding Experience

> Version 1.0 · Last updated 2026-03-30

---

## Design Philosophy

The onboarding of LiflinesX is not a "registration flow." It is a **private ceremony** — the opening of a sealed letter, the crossing of a threshold into a personal universe.

### Principles

| Principle | Implementation |
|-----------|----------------|
| **No rush** | No progress bars, no "Step 3 of 5" indicators. Time has no pressure here. |
| **No interrogation** | No mandatory profile photo, no "tell us about yourself" forms. |
| **Biometric over passwords** | Face ID / Touch ID is the only key. No passwords, no PINs. |
| **Emotional, not transactional** | Every screen should evoke a feeling, not request compliance. |
| **Apple-native** | All animations, transitions, and haptics leverage native Apple frameworks (SwiftUI, Core Animation, Core Haptics, AVFoundation). |

---

## Onboarding Flow

### Overview

```
┌───────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│   The     │   │   The    │   │   The    │   │   The    │   │    My    │
│   Seal    │──►│  Unlock  │──►│ Covenant │──►│  First   │──►│ Universe │
│           │   │          │   │          │   │ Lifeline │   │  (Home)  │
└───────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
```

---

### Phase 1: The Seal — Silent Awakening

**Duration:** ~5 seconds of stillness before any interaction is possible.

#### Visual

- App launches to a **deep, dark background** — not pure black, but a subtly gradient dark navy or charcoal that shifts imperceptibly based on the user's local time:
  - Dawn/Morning: warm dark amber undertone
  - Midday: neutral charcoal
  - Evening: deep indigo
  - Night: near-black with faint star dust

- After 2 seconds of stillness, a **semi-transparent, frosted-glass geometric sigil** (The Seal) fades in at the center of the screen. It is slowly "breathing" — a gentle scale oscillation (0.98x → 1.02x) over 3 seconds.

- The Seal's geometry is organic yet precise — think crystalline, symmetrical, with internal facets that catch simulated light. It is rendered with `MeshGradient` and glass material shaders.

#### Haptic

- As the Seal appears, the Taptic Engine delivers an ultra-subtle, deep, slow vibration — mimicking the physical sensation of holding a heavy, sealed envelope. Three slow pulses, spaced 1 second apart.

#### Typography

- Below the Seal, a single line fades in with a 1-second delay:

  > **"To the archivist of time."**

  - Font: Custom ultra-light sans-serif (or SF Pro Display Ultralight), tracked wide.
  - Color: 60% opacity warm white.
  - Appears with a gentle upward float animation (translateY: +8pt → 0pt).

#### Interaction

- The only affordance is the Seal itself. No buttons, no "Continue" text. The user intuits that they should touch the Seal.
- Tapping the Seal triggers Phase 2.

---

### Phase 2: The Unlock — Biometric as Ritual

**Duration:** ~3 seconds.

#### Trigger

User taps the Seal.

#### Visual

1. The Seal responds with a **brief, bright pulse** (scale to 1.05x, opacity flash to 100%).
2. Immediately, the system presents **Face ID** (or Touch ID).
3. Upon successful authentication:
   - The Seal begins to **dissolve** — not shatter, not fade, but *melt*. Its edges liquefy and flow outward in all directions like ripples on still water, leaving trails of luminous particles.
   - The dissolution reveals the dark space beneath — a vast, empty expanse. This is the nascent universe.

#### Haptic

- On Face ID success: A single, crisp, decisive tap — the sensation of a wax seal breaking.

#### Audio

- A barely audible, low-frequency resonance — like the hum of a large, empty hall. Fades in over 2 seconds and persists as ambient background.

#### Failure Handling

- If biometric fails: The Seal gently "refuses" — it pulses once and the text beneath changes to:
  > *"Only you can open this."*
- After 3 failures: Option to use device passcode as fallback (iOS standard).

---

### Phase 3: The Covenant — Digital Social Contract

**Duration:** User-paced; typically 15–30 seconds.

#### Visual

- After the Seal dissolves, the dark expanse is briefly empty — 2 seconds of pure stillness and space.
- Then, a **frosted glass card** materializes at the center, floating with subtle depth (parallax responding to device gyroscope). The card has rounded corners, a thin luminous border, and a very slight transparency showing the dark universe behind it.

#### Content

The card displays the LiflinesX Covenant — not a legal document, but an emotional pact:

```
────────────────────────────────────────

          There are no spectators here.
         No algorithms. No applause.

     This is your private universe,
       where all things leave traces.

   Your data is sealed — visible only to you
    and the lives you choose to connect.

────────────────────────────────────────
```

- Font: SF Pro Display Light, centered, generous line spacing (1.8x).
- Each line fades in sequentially with 0.5-second intervals, creating a reading rhythm.

#### The Digital Seal (Signature)

- Below the Covenant text, a translucent signing area appears with the prompt:

  > *"Draw your mark."*

- The user draws a freeform signature, symbol, or glyph with their finger on screen.
- As they draw, the stroke is rendered in **luminous, flowing particles** — not a flat ink line but a trail of light.
- Upon lifting the finger:
  - The drawn mark **crystallizes** into a compact 3D geometric form — the user's unique **Digital Seal** (数字族徽).
  - This seal is procedurally generated from the gesture data (stroke velocity, pressure, shape) and becomes the user's persistent visual identity within LiflinesX.
  - A subtle "solidifying" haptic pattern plays (rapid micro-taps decelerating to stillness).

#### Technical Notes

- The Digital Seal is generated using a deterministic algorithm seeded by the gesture's normalized path data. This means the same gesture always produces the same seal.
- The seal is stored as both a parametric definition (for re-rendering at any resolution) and a rasterized thumbnail.

---

### Phase 4: The First Lifeline — Planting the Seed

**Duration:** User-paced; typically 10–20 seconds.

#### Visual

- The Covenant card elegantly recedes (scale down + opacity fade) and the Digital Seal floats to the top center of the screen, settling into its permanent position as the user's identity marker.
- The universe is now visible — dark, vast, empty, with only the faintest distant particles drifting.
- At the center, a single **luminous point** gently pulses — this is the seed of the user's Personal Space, waiting to be activated.

#### Prompt

A single line of text appears below the pulsing point:

> *"Capture this moment — a sound, a sight — as the origin of your universe."*

- Font: SF Pro Text Light, 60% opacity, gentle float-in.

#### Options (Presented as Subtle Icons)

The user is offered two capture modes, presented as two small, elegant icons flanking the pulsing point:

| Icon | Mode | Description |
|------|------|-------------|
| 🎙 (waveform) | **Sound** | Record 5 seconds of ambient audio. |
| 📷 (aperture) | **Sight** | Take a single photograph. |

#### Capture Flow — Sound

1. User taps the waveform icon.
2. Screen simplifies to just the pulsing point and a circular waveform visualizer.
3. Recording begins automatically for 5 seconds. The waveform dances with the ambient sound.
4. At 5 seconds, recording stops. The captured audio is visualized as a softly glowing "capsule" — a small, rounded, translucent 3D object with the waveform pattern etched on its surface.

#### Capture Flow — Sight

1. User taps the aperture icon.
2. Camera activates with a minimal, borderless viewfinder — no flash toggle, no filters, no clutter.
3. User taps to capture. The image is taken silently (no shutter sound).
4. The captured photo shrinks and morphs into the same glowing "capsule" form.

#### Sealing the First Lifeline

- The capsule (audio or image) drifts toward the pulsing point and is absorbed.
- The point brightens and expands into the user's **Personal Space node** — the first star in their universe.
- A gentle cascade of particles emanates outward, forming the faint beginnings of a star-field.
- The universe is born.

#### Haptic & Audio

- Capsule absorption: a warm, resonant pulse — the feeling of a heartbeat.
- Universe expansion: a soft, swelling ambient tone and a spreading haptic wave.

---

### Phase 5: Transition to My Universe (Home)

**Duration:** ~3 seconds.

#### Visual

- The newly formed Personal Space node settles at the center.
- The star-field continues to gently populate (ambient particles, distant nebula effects).
- A brief, translucent text overlay:

  > *"Your universe awaits."*

  Fades out after 2 seconds.

#### State

- The user is now on the **My Universe** home screen.
- Their Personal Space is the sole node, glowing warmly.
- All creation gestures (long-press to forge, swipe-up for Whisper) are now available.
- The onboarding is complete.

---

## Returning User — Authentication

### Flow

| Step | Duration | Detail |
|------|----------|--------|
| 1 | Instant | App launches to the dark background with the user's Digital Seal displayed at center (not the generic Seal from onboarding). |
| 2 | ~1 second | Face ID / Touch ID activates automatically. |
| 3 | ~1 second | On success: the Seal dissolves gently (same ripple animation as onboarding but faster), revealing the user's saved My Universe state. |

### Failed Authentication

- Same behavior as onboarding: gentle refusal, "Only you can open this," passcode fallback after 3 attempts.

---

## Onboarding for Artifact Recipients (New User from Invitation)

### Scenario

A user who has never used LiflinesX receives a Digital Artifact (connection invitation) and opens it.

### Modified Flow

| Step | Description |
|------|-------------|
| 1 | LiflinesX opens to Phase 1 (The Seal), but the Seal incorporates a subtle visual element from the Artifact (e.g., a faint glow matching the Artifact's color). |
| 2–4 | Standard onboarding (Unlock → Covenant → First Lifeline). |
| 5 | After the universe is born, the received Artifact immediately "arrives" as a meteor, landing at the edge of the user's new universe. |
| 6 | The user can accept the Artifact immediately, establishing their very first Line and populating their universe with a second node. |

---

## Data Collected During Onboarding

| Data Point | Required? | Stored As |
|------------|-----------|-----------|
| Biometric template | Yes | iOS Keychain (never leaves device) |
| Digital Seal gesture path | Yes | Parametric definition (encrypted, on-device + cloud backup) |
| First Lifeline content | Yes | Encrypted Memory Node in Personal Space |
| Device time / timezone | Yes | Used for ambient background color; not linked to identity |
| Email / Phone / Name | ❌ No | Not collected during onboarding. Optional later in Settings. |

---

*Previous: [04 — Memory Line System](./04-memory-line-system.md) · Next: [06 — Visual Design System](./06-visual-design-system.md)*
