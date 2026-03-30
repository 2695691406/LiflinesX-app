# LiflinesX — Glossary

> Version 1.0 · Last updated 2026-03-30

---

A unified reference of all terms, concepts, and nomenclature used throughout the LiflinesX product design documentation.

---

| Term | Definition | Document Reference |
|------|------------|--------------------|
| **Annotation** | A supplementary record attached to an existing Memory Node after it has been sealed. Annotations cannot modify the original node. Types include retroactive memories, visitor comments, and resonance. | [04 — Memory Line](./04-memory-line-system.md) |
| **Artifact** | See *Digital Artifact*. | — |
| **Archivist** | The entry-level membership tier. Also used poetically to refer to any LiflinesX user ("archivist of time"). | [07 — Market Strategy](./07-market-strategy.md) |
| **Capsule** | The visual metaphor for a sealed piece of content — a translucent 3D object containing a memory (audio or image). Used prominently during onboarding when the user's first Lifeline is sealed. | [05 — Onboarding](./05-onboarding-experience.md) |
| **Chronicle Feed** | The strictly chronological stream of Memory Nodes within a Space. No algorithmic ranking, no vanity metrics. | [01 — Core Concepts](./01-core-concepts.md) |
| **Confirmed Memory** | A Memory Node that has been co-signed (witnessed) by one or more additional parties, upgrading its trust and emotional weight. | [04 — Memory Line](./04-memory-line-system.md) |
| **Covenant** | The emotional pact presented to the user during onboarding — a poetic statement of LiflinesX's principles. Replaces a traditional terms-of-service acceptance. | [05 — Onboarding](./05-onboarding-experience.md) |
| **Curator** | The mid-tier membership level for serious collectors and families. | [07 — Market Strategy](./07-market-strategy.md) |
| **Custodian** | The premium membership tier designed for family offices and estates. | [07 — Market Strategy](./07-market-strategy.md) |
| **Digital Artifact** | A unique, time-limited, cryptographically signed 3D object used to establish a Line remotely. Forged by the inviter, sent via any messaging channel, and accepted by the recipient through biometric confirmation. Expires in 24 hours and is single-use. | [03 — Connection System](./03-connection-system.md) |
| **Digital Seal** | The user's unique visual identity mark, procedurally generated from their freehand gesture during onboarding. Functions as a personal sigil within LiflinesX. | [05 — Onboarding](./05-onboarding-experience.md) |
| **Echo** | A response to a Whisper — an ambient audio recording sent back to the Whisper's author. Echoes form Whisper Threads. One Echo per Whisper per person. | [01 — Core Concepts](./01-core-concepts.md) |
| **Era** | See *Ownership Era*. | — |
| **Estate Space** | A collective Space representing a physical property or estate. | [01 — Core Concepts](./01-core-concepts.md) |
| **Forge** | (noun) The creation interface for Moments, Whispers, Object Spaces, and Digital Artifacts. (verb) To create a Digital Artifact. | [02 — IA](./02-information-architecture.md) |
| **Founding Circle** | The initial cohort of 100–200 hand-curated members who launch LiflinesX. Receive lifetime access and a physical Welcome Kit. | [07 — Market Strategy](./07-market-strategy.md) |
| **Human Line** | A Line connecting two Personal Spaces (person ↔ person). | [03 — Connection System](./03-connection-system.md) |
| **Legacy Contact** | A designated person who receives access to specified Spaces after a verified inactivity period (e.g., death of the account holder). | [08 — Technical Architecture](./08-technical-architecture.md) |
| **Legacy Space** | A memorial Space for a person who has passed, maintained by heirs or designated Legacy Contacts. | [01 — Core Concepts](./01-core-concepts.md) |
| **Lifeline** | The complete, continuous Memory Line of a Space — the full chronological record of all memories, events, and ownership eras. | [04 — Memory Line](./04-memory-line-system.md) |
| **Line** | An encrypted, bilateral connection between two Spaces. The fundamental relationship primitive in LiflinesX. Replaces "follow," "friend," or "subscribe." | [01 — Core Concepts](./01-core-concepts.md) |
| **Line Key** | A symmetric encryption key (AES-256) derived from an X25519 Diffie-Hellman key exchange between two Lined parties. Used to encrypt content shared between them. | [08 — Technical Architecture](./08-technical-architecture.md) |
| **Mainline Authority** | The primary write permission for a Space. Only the current owner holds Mainline Authority, granting the right to create new Memory Nodes. | [04 — Memory Line](./04-memory-line-system.md) |
| **Master Key** | The root cryptographic key stored in the device's Secure Enclave. Never leaves the hardware. All other keys are derived from or wrapped by this key. | [08 — Technical Architecture](./08-technical-architecture.md) |
| **Memory Line** | The append-only, hash-chained sequence of Memory Nodes that constitutes the full history of a Space. | [04 — Memory Line](./04-memory-line-system.md) |
| **Memory Node** | The atomic unit of the Memory Line — a single, immutable record (Moment, Whisper, Milestone, Transfer, or Witness). | [04 — Memory Line](./04-memory-line-system.md) |
| **Milestone** | A Chronicle entry type marking a significant event (acquisition, restoration, exhibition, life event). | [01 — Core Concepts](./01-core-concepts.md) |
| **Moment** | The primary Chronicle entry type — a photo, video, or text snapshot. | [01 — Core Concepts](./01-core-concepts.md) |
| **My Universe** | The home screen of LiflinesX — a 3D star-field visualization showing the user's Personal Space at the center, surrounded by Object Spaces and connected Spaces. | [02 — IA](./02-information-architecture.md) |
| **NFC Seal** | A physical NFC chip or plaque embedded in or attached to a high-value object. Contains the encrypted `space_id` and enables Object Space binding and ownership transfer. | [03 — Connection System](./03-connection-system.md) |
| **Object Line** | A Line connecting a Personal Space to an Object Space (person ↔ object). | [03 — Connection System](./03-connection-system.md) |
| **Object Space** | A dedicated Space for a physical possession (artwork, watch, car, estate). Houses the object's provenance and emotional history. | [01 — Core Concepts](./01-core-concepts.md) |
| **Ownership Era** | A continuous period of ownership within an Object Space. Each transfer creates a new Era. Eras define permission boundaries for retroactive annotation. | [04 — Memory Line](./04-memory-line-system.md) |
| **Parting Whisper** | An optional audio message recorded by the previous owner before transferring an Object Space. Unlocked for the new owner upon transfer completion. | [04 — Memory Line](./04-memory-line-system.md) |
| **Personal Space** | The user's own private universe — their primary Space, created during onboarding. | [01 — Core Concepts](./01-core-concepts.md) |
| **Physical Resonance** | The face-to-face Line establishment method using UWB spatial awareness and haptic feedback. Two phones are brought close together to form a connection. | [03 — Connection System](./03-connection-system.md) |
| **Recovery Phrase** | A BIP-39 mnemonic (24 words) generated during setup that allows the user to recover their Master Key if all devices are lost. | [08 — Technical Architecture](./08-technical-architecture.md) |
| **Resonance** | A silent, anonymous acknowledgment of a Memory Node by a Linked viewer — the equivalent of a private nod. No count is displayed. | [04 — Memory Line](./04-memory-line-system.md) |
| **Retroactive Annotation** | An annotation added by a previous owner to Memory Nodes within their historical Era, after ownership has transferred. Clearly labeled "Added later." | [04 — Memory Line](./04-memory-line-system.md) |
| **Seal** | (1) The onboarding sigil — the animated geometric form displayed before the user authenticates. (2) See *Digital Seal* for the user's personal identity mark. (3) See *NFC Seal* for the physical hardware chip. | Various |
| **Space** | The fundamental unit of identity in LiflinesX. Every entity (person, object, estate, legacy) has exactly one Space. | [01 — Core Concepts](./01-core-concepts.md) |
| **Space Key** | A symmetric encryption key (AES-256) specific to a Space. Used to encrypt all content within that Space. Wrapped by the Master Key. | [08 — Technical Architecture](./08-technical-architecture.md) |
| **Transfer** | A Chronicle entry type recording the change of ownership of an Object Space. Creates a new Era. | [04 — Memory Line](./04-memory-line-system.md) |
| **Vault** | A hidden section within the app for purely private, self-only Chronicle entries — the user's secret journal. | [02 — IA](./02-information-architecture.md) |
| **Whisper** | An ambient audio content format (5–30 seconds) with optional text overlay. Captures fleeting emotions and environmental sounds as first-class Chronicle entries. | [01 — Core Concepts](./01-core-concepts.md) |
| **Whisper Thread** | A Whisper and its associated Echo(es), visually and logically linked as a conversation. | [01 — Core Concepts](./01-core-concepts.md) |
| **Witness** | A person who co-signs a Memory Node, confirming their presence or participation. The act upgrades the node to a Confirmed Memory. | [04 — Memory Line](./04-memory-line-system.md) |
| **Witness Line** | A Line connecting a person to a specific Memory Node they have co-signed. | [01 — Core Concepts](./01-core-concepts.md) |

---

*Previous: [08 — Technical Architecture](./08-technical-architecture.md) · Back to [README](../README.md)*
