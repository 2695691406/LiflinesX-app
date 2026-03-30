# LiflinesX — Visual Design System

> Version 1.0 · Last updated 2026-03-30

---

## Design Philosophy

LiflinesX's visual identity is rooted in **modern digital luxury**: the intersection of Apple's spatial design language, high-fashion editorial restraint, and the physics of the natural world. Every pixel serves a purpose; every animation tells a story.

### Guiding Principles

| Principle | Manifestation |
|-----------|---------------|
| **Restraint is luxury** | Fewer elements, more whitespace, no visual noise. |
| **Material over flat** | Translucent glass, depth, light, and shadow — never flat color blocks. |
| **Physics, not transitions** | Every motion obeys physical laws — momentum, damping, gravity, elasticity. |
| **Environment as interface** | Time, light, and ambient context shape the experience. |
| **Content is the hero** | UI chrome disappears; memories and objects take center stage. |

---

## 1. Color System

### 1.1 Ambient Palette

LiflinesX does not use a fixed color theme. Instead, it employs an **ambient color system** that shifts based on the user's local time and environment.

| Time of Day | Background | Accent | Mood |
|-------------|------------|--------|------|
| **Dawn** (5:00–7:59) | Deep amber → warm charcoal gradient | Soft gold | Warm awakening |
| **Morning** (8:00–11:59) | Neutral warm gray | Warm white | Clear, focused |
| **Midday** (12:00–14:59) | Cool light gray | Silver-white | Bright, present |
| **Afternoon** (15:00–17:59) | Warm gray → amber undertone | Pale copper | Golden hour |
| **Evening** (18:00–20:59) | Deep indigo | Cool lavender | Settling calm |
| **Night** (21:00–4:59) | Near-black with faint blue | Soft ice-blue | Deep quiet |

### 1.2 Semantic Colors

| Role | Light Appearance | Dark Appearance | Usage |
|------|-----------------|-----------------|-------|
| **Primary Text** | `#1A1A1A` | `#F5F5F5` | Headings, body text |
| **Secondary Text** | `#6B6B6B` | `#A0A0A0` | Timestamps, metadata, captions |
| **Muted Text** | `#B0B0B0` | `#505050` | Hints, placeholder text |
| **Glass Surface** | `rgba(255,255,255,0.15)` | `rgba(255,255,255,0.08)` | Card backgrounds, overlays |
| **Glass Border** | `rgba(255,255,255,0.25)` | `rgba(255,255,255,0.12)` | Card borders, dividers |
| **Line Active** | `#C9A96E` | `#D4B87C` | Active Line connections (warm gold) |
| **Line Archived** | `#7A7A7A` | `#4A4A4A` | Archived / dimmed connections |
| **Confirmed Memory** | `#8BA7C7` | `#6B8FB5` | Witnessed / co-signed badges |
| **Alert / Transfer** | `#C47D5A` | `#D4916B` | Transfer ceremonies, important actions |

### 1.3 Color Usage Rules

- **Never use saturated primary colors** (no bright red, blue, green as UI elements).
- **Background gradients** should be nearly imperceptible — shift over minutes, not seconds.
- **Accent colors** appear sparingly: in Line connections, confirmed badges, and interactive highlights.
- **Images and content** always display in their original colors, unfiltered.

---

## 2. Typography

### 2.1 Type Scale

LiflinesX uses **SF Pro** (Apple's system font) as the primary typeface, leveraging its full range of weights for hierarchy.

| Level | Font | Weight | Size (pt) | Tracking | Usage |
|-------|------|--------|-----------|----------|-------|
| **Display** | SF Pro Display | Ultralight | 34 | +0.4 | Onboarding text, Covenant, Space names |
| **Title 1** | SF Pro Display | Light | 28 | +0.2 | Section headers, Milestone titles |
| **Title 2** | SF Pro Display | Regular | 22 | 0 | Object names, Era headings |
| **Body** | SF Pro Text | Regular | 17 | 0 | Chronicle entries, descriptions |
| **Caption** | SF Pro Text | Regular | 13 | +0.1 | Timestamps, metadata, annotations |
| **Micro** | SF Pro Text | Medium | 11 | +0.3 | Badges, status indicators |
| **Whisper Overlay** | SF Pro Display | Light Italic | 20 | +0.1 | Whisper text captions |

### 2.2 Typography Rules

- **Maximum 2 weights per screen** — avoid visual clutter.
- **Generous line height** — minimum 1.5x for body text, 1.8x for display text.
- **Left-aligned** for all reading content; center-aligned only for ceremonial text (Covenant, transfer prompts).
- **No bold for emphasis** in Chronicle entries — use spatial isolation (whitespace) instead.

---

## 3. Materials & Surfaces

### 3.1 Glassmorphism

The primary surface treatment in LiflinesX is **translucent glass** — inspired by Apple's visionOS and macOS vibrancy.

| Surface Type | Blur Radius | Tint | Opacity | Border | Usage |
|-------------|-------------|------|---------|--------|-------|
| **Thick Glass** | 30pt | Background-adaptive | 0.6 | 1pt light, 0.2 opacity | Primary cards (Covenant, Space detail headers) |
| **Thin Glass** | 20pt | Background-adaptive | 0.4 | 0.5pt light, 0.15 opacity | Chronicle entry cards, annotations |
| **Ultra-Thin Glass** | 10pt | None | 0.2 | None | Floating tooltips, status indicators |
| **Frosted Panel** | 40pt | Cool or warm (time-based) | 0.7 | 1.5pt, 0.25 opacity | Full-screen overlays (Forge, Transfer) |

### 3.2 Depth & Shadows

| Element | Shadow | Z-Order | Notes |
|---------|--------|---------|-------|
| **Universe background** | None | 0 | The base layer — star-field or ambient gradient. |
| **Space nodes** | Glow (not drop shadow) | 1 | Celestial objects emit light, not cast shadows. |
| **Glass cards** | Subtle `shadow(color: .black.opacity(0.1), radius: 20, y: 10)` | 2 | Minimal, soft shadow for depth. |
| **Floating elements** | `shadow(color: .black.opacity(0.15), radius: 30, y: 15)` | 3 | Forge canvas, Artifact preview. |
| **Modal overlays** | Background dim (0.4 opacity black) + card shadow | 4 | Transfer confirmation, Covenant. |

### 3.3 Parallax & Spatial Depth

- All glass surfaces respond to **device gyroscope** with subtle parallax (±5pt offset at most).
- The star-field background parallaxes at a slower rate than foreground cards, creating a sense of physical layering.
- Space nodes in the Universe view have individual Z-depths, creating a subtle 3D star-field effect during pan/zoom.

---

## 4. Iconography

### 4.1 Style

- **Line-weight:** 1.5pt stroke, matching Apple's SF Symbols 5 style.
- **Style:** Outlined, not filled (filled only for active/selected states).
- **Corner radius:** Rounded caps and joins.
- **Custom icons** are created for LiflinesX-specific concepts (Space, Line, Seal, Artifact, Whisper) while using SF Symbols for standard actions.

### 4.2 Custom Icon Set

| Icon | Concept | Description |
|------|---------|-------------|
| ◉ | **Space** | Concentric circles — a universe. |
| ━━ | **Line** | Two points connected by a flowing curve. |
| ✦ | **Milestone** | A four-pointed star. |
| 〰 | **Whisper** | A soft waveform. |
| ⇌ | **Transfer** | Two arrows in gentle opposition. |
| ⊕ | **Witness** | A circle with a plus — confirmed node. |
| ◈ | **Seal** | A faceted gemstone — the user's identity. |
| ⬡ | **Artifact** | A hexagonal polyhedron. |

---

## 5. Animation & Motion

### 5.1 Motion Principles

| Principle | Detail |
|-----------|--------|
| **Physics-based** | All animations use spring dynamics (`UISpringTimingParameters` or SwiftUI `.spring()`), not linear or ease-in/out curves. |
| **Damped, not bouncy** | Spring animations have a damping ratio of 0.7–0.85 — responsive but not playful. |
| **Continuity** | Transitions between screens are spatial (fly-in/fly-out), not cuts or slides. |
| **Meaningful duration** | Standard interactions: 0.3–0.5s. Ceremonial animations (Seal dissolve, Transfer): 1.5–3s. |
| **Interruptible** | All animations can be interrupted by user gesture without snapping or glitching. |

### 5.2 Key Animations

| Animation | Trigger | Duration | Description |
|-----------|---------|----------|-------------|
| **Seal Breathe** | Onboarding idle | ∞ (loop) | Gentle scale oscillation 0.98x–1.02x, 3s per cycle. |
| **Seal Dissolve** | Biometric success | 1.5s | Seal edges liquefy, ripple outward, particles disperse. |
| **Space Enter** | Tap node in Universe | 0.5s | Camera "flies" into the node; background blurs and the Space Detail materializes. |
| **Space Exit** | Swipe back | 0.4s | Reverse fly-out; Space Detail shrinks into its node. |
| **Artifact Sculpt** | Finger drag in Forge | Real-time | Vertices of the polyhedron deform responsively to touch position. |
| **Artifact Meteor** | Incoming Artifact | 2s | 3D object streaks across screen with particle trail, decelerates, and hovers. |
| **Artifact Accept** | Long-press + biometric | 1.5s | Polyhedron melts into light stream that flows outward, forming a new Line. |
| **Transfer Flow** | Ownership transfer confirmed | 3s | Flowing golden light line migrates from one universe to another; object node transitions. |
| **Whisper Record** | Audio capture active | Duration of recording | Waveform circle animates in sync with audio amplitude. |
| **Capsule Absorb** | First Lifeline creation | 1s | Capsule drifts to center point, absorbed in a warm pulse. |
| **Node Settle** | New node added to Universe | 0.8s | Node appears with a gentle "drop" and settles with spring damping. |
| **Resonance Glow** | Physical Resonance approach | Continuous | Halo grows, pulses, and brightens as devices approach. |

### 5.3 Haptic Patterns

| Event | Pattern | Engine |
|-------|---------|--------|
| **Seal Appear** | 3 slow, deep pulses (1s intervals) | Core Haptics — `.hapticContinuous`, intensity 0.3, sharpness 0.1 |
| **Seal Break** | 1 crisp, sharp tap | Core Haptics — `.hapticTransient`, intensity 0.8, sharpness 0.9 |
| **Resonance Heartbeat** | Rhythmic pulses accelerating from 60 BPM to 120 BPM | Core Haptics — custom AHAP pattern |
| **Line Lock** | 1 decisive medium tap | UIImpactFeedbackGenerator — `.medium` |
| **Whisper Send** | Soft, exhale-like fade | Core Haptics — `.hapticContinuous`, intensity ramp 0.4→0.0 over 0.5s |
| **Transfer Complete** | Wave pattern — intensity rises then falls | Core Haptics — custom AHAP pattern |
| **Capsule Absorb** | Warm thud | UIImpactFeedbackGenerator — `.heavy`, intensity 0.6 |

---

## 6. Sound Design

### 6.1 Principles

- **Organic, not synthetic** — All sounds are derived from real-world recordings (water, paper, wind, resonant metals), not digital beeps.
- **Ultra-quiet** — Sounds are mixed at very low levels; they are felt as much as heard.
- **Optional** — All sounds respect the device's silent mode. Haptics still fire; audio does not.

### 6.2 Sound Palette

| Event | Sound | Duration | Description |
|-------|-------|----------|-------------|
| **Whisper Incoming** | Water droplet | 0.8s | A single drop hitting still water — pristine, clear, minimal. |
| **Whisper Sent** | Paper turn | 0.5s | The soft whisper of a page turning in a quiet room. |
| **Echo Received** | Harmonic overtone | 1.2s | A gentle layered tone that harmonizes with the original Whisper's timbre. |
| **Line Established** | Resonant bowl | 1.5s | A Tibetan singing bowl struck softly — deep, warm, sustained. |
| **Transfer Complete** | Low brass swell | 2s | A barely audible, solemn brass tone that rises and gently fades. |
| **Artifact Forge** | Crystallization | 1s | Tiny ice-crystal forming sounds — delicate, tinkling. |
| **Artifact Accept** | Dissolution** | 1s | Reverse of forge — crystal melting into warm resonance. |
| **Universe Born** | Ambient swell | 3s | A rising, enveloping ambient pad — the sound of space expanding. |

---

## 7. Layout Grid & Spacing

### 7.1 Grid

- **Base unit:** 8pt grid system.
- **Content margins:** 24pt (iPhone), 40pt (iPad), 48pt (macOS).
- **Card padding:** 20pt internal padding.
- **Card gap:** 16pt between Chronicle entry cards.

### 7.2 Spacing Scale

| Token | Value | Usage |
|-------|-------|-------|
| `space-xs` | 4pt | Inline icon-to-text gap |
| `space-sm` | 8pt | Between badge and label |
| `space-md` | 16pt | Between card sections |
| `space-lg` | 24pt | Section spacing |
| `space-xl` | 40pt | Major section breaks |
| `space-xxl` | 64pt | Ceremonial breathing room (Covenant, onboarding) |

### 7.3 Content Width

- **Maximum content width:** 640pt (even on large screens, content should not stretch to fill).
- **Image display:** Full-bleed within the content column; no borders or frames.
- **Whisper waveform:** Centered, 80% of content width.

---

## 8. Responsive Behavior

### 8.1 Device Adaptations

| Device | Adaptation |
|--------|------------|
| **iPhone** | Primary target. Full-screen immersive Universe. Gestures optimized for one-handed use. |
| **iPad** | Universe view utilizes full canvas. Space Detail views render in a centered panel (max 640pt) with the Universe visible in the background (blurred). |
| **macOS** | Window-based. Universe is a resizable canvas. Space Detail opens as a sheet or split view. Mouse/trackpad interactions replace touch gestures. |
| **Apple Vision Pro** | Full spatial experience. Spaces are true 3D volumes. The Universe is a room-scale environment. Lines are visible as light threads in space. |

### 8.2 Accessibility

| Feature | Implementation |
|---------|----------------|
| **VoiceOver** | Full VoiceOver support. All nodes, cards, and actions have semantic labels. |
| **Dynamic Type** | Text scales with the user's preferred text size (within design bounds). |
| **Reduce Motion** | All spring/physics animations replaced with simple cross-fades when "Reduce Motion" is enabled. |
| **Increase Contrast** | Glass surfaces gain additional opacity; borders become more prominent. |
| **Reduce Transparency** | Glass surfaces become opaque with solid background colors. |
| **Color Blind Support** | Semantic information is never conveyed by color alone; icons and labels always accompany color indicators. |

---

*Previous: [05 — Onboarding Experience](./05-onboarding-experience.md) · Next: [07 — Market Strategy](./07-market-strategy.md)*
