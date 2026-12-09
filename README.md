# Virtual Tabletop & Campaign Orchestration Platform

> An AI-native virtual tabletop, persistent campaign engine, and governed narrative simulation platform.

**Virtual Tabletop & Campaign Orchestration Platform (VTCOP)** is a planned tabletop environment designed to combine virtual tabletop play, campaign management, AI-assisted storytelling, persistent world simulation, and controlled content generation within one coherent system.

The project is also being developed under the public-facing name **NarrAIator**.

VTCOP is not intended to be merely an AI dungeon master, map generator, token creator, or conventional VTT. Those are individual parts of a larger platform in which the campaign itself is computationally managed: the world has an authoritative state, actions are validated before they change that state, each participant receives only the information available to their character, and every accepted outcome becomes part of a replayable campaign history.

> **Canonical repository status (2026-12-08):** This branch currently contains documentation only. The capabilities described below are design targets, not verified executable features in this repository.

## Project status

> **Current phase: architecture and product definition**

The platform has an extensive conceptual architecture and a defined product direction, but the available project record does not yet establish a working software implementation.

The first engineering objective is a minimal deterministic campaign runtime. AI orchestration, graphical VTT features, audio, and generative content will be added only after the underlying authority, validation, event, and state systems are established.

## Why VTCOP exists

Most virtual tabletops reproduce the physical table digitally. They provide maps, tokens, dice, character sheets, lighting, and communication tools, while the human Game Master remains responsible for nearly all campaign intelligence.

The GM still has to:

- Maintain the true state of the world.
- Apply rules and resolve unusual player actions.
- Track what every character knows, believes, and can perceive.
- Prevent private or hidden information from leaking between participants.
- Portray NPCs and preserve their memories and motivations.
- Manage pacing, encounters, maps, audio, and session continuity.
- Remember the long-term consequences of earlier decisions.

VTCOP is designed to make those responsibilities explicit, structured, and computationally manageable while preserving clear authority boundaries between AI reasoning and canonical campaign state.

## Core principles

### The world has one authoritative state

The platform maintains a canonical representation of the campaign, including actors, locations, objects, relationships, inventories, conditions, objectives, memories, discoveries, unresolved situations, and prior consequences.

AI-generated narration does not silently redefine that world. Proposed outcomes must be validated and committed before they become true.

### Every action follows a controlled pipeline

The central execution model is:

```text
Actor -> Intent -> Capability -> Validation -> Resolution -> Event -> Commit -> Snapshot
```

1. A human player, AI player, NPC, Campaign Master, or system component produces an intent.
2. The platform determines what that actor is capable of doing.
3. The intent is checked against current state, rules, permissions, and knowledge boundaries.
4. A resolution is produced.
5. The accepted result becomes a formal event.
6. The event is committed to the canonical world.
7. A new state snapshot is created.
8. Each participant receives an appropriate projection of the result.

This separates creative interpretation from authoritative execution.

### Knowledge is actor-specific

The complete world state is not automatically visible to every participant. For each human or AI-controlled actor, VTCOP can govern:

- What the actor can currently see or hear.
- What the actor previously learned.
- What the actor remembers.
- What the actor suspects but does not know.
- What information remains hidden.
- What private interface, narration, or map layer the actor should receive.
- Whether the actor is permitted to make decisions using particular information.

This is essential for preventing both human-facing spoilers and AI information leakage. An AI participant should not act on knowledge its character never acquired simply because the underlying model can access the campaign database.

### Campaign history is event-based and replayable

Validated actions become durable events and snapshots rather than disappearing into a chat transcript. This is intended to support:

- Exact session reconstruction.
- Auditable rulings and state changes.
- Perspective-specific replay.
- Restoration of earlier snapshots.
- Non-destructive alternate-history branches.
- Director-mode or interactive-story experiences based on completed campaigns.

## AI Campaign Master

The AI Campaign Master is the primary intelligence responsible for interpreting and presenting the campaign experience. Its planned responsibilities include:

- Narrating scenes and consequences.
- Interpreting natural-language player actions.
- Portraying NPCs with distinct personalities, goals, and voices.
- Proposing resolutions for unusual actions.
- Managing pacing, encounters, and scene transitions.
- Recalling relevant prior events.
- Selecting or generating supporting maps, assets, audio, and narrative material.
- Presenting the campaign through individual devices, shared displays, and room audio.

The Campaign Master is deliberately not the final authority over reality. It may reason, interpret, and propose outcomes, but the platform's validation and state systems determine what becomes canonical.

## AI players and persistent actors

VTCOP is designed to support AI-controlled participants as bounded actors rather than omniscient extensions of the narrator.

An AI player may eventually:

- Control a complete player character.
- Receive only that character's available knowledge and perceptions.
- Make decisions according to personality, goals, memory, and relationships.
- Cooperate, disagree, converse, and develop alongside human players.
- Fill an absent seat in an existing group.
- Enable solo campaigns with a complete simulated party.

The same actor systems can support companions, recurring NPCs, factions, recruitable characters, and other persistent entities.

## Virtual tabletop runtime

The VTT layer will provide the visual and interactive surface for play. Planned capabilities include:

- Maps, scenes, grids, and spatial positioning.
- Digital tokens and physical miniature support.
- Visibility, line of sight, lighting, and fog of war.
- Encounters, initiative, dice, cards, and tabletop objects.
- Public and private information surfaces.
- Character sheets, inventories, conditions, abilities, and resources.
- Interactions with actors, props, locations, and environmental elements.
- System-specific and custom rule support.

The long-term goal is not limited to one role-playing system. The architecture is intended to support multiple RPG rulesets, board-game mechanics, card systems, and user-defined tabletop experiences.

## Mixed-mode play

The same campaign runtime is intended to support:

- Fully remote online sessions.
- Traditional in-person play.
- Bring-your-own-device play around a physical table.
- Shared room displays with private information delivered to personal devices.
- Physical miniatures placed over a digital board or map.
- Hybrid sessions with both local and remote players.
- Solo play supported by AI-controlled party members.
- Group sessions in which AI temporarily fills absent seats.

The physical table is treated as a first-class presentation surface, not an optional extension of the online client.

## Content and asset ecosystem

VTCOP includes a controlled content-production layer for creating and managing:

- Battle and exploration maps.
- Scenes and backgrounds.
- Character and creature tokens.
- Props, dungeon objects, and environmental assets.
- Encounter layouts.
- NPC and character voices.
- Ambient audio and sound effects.
- Campaign-supporting narrative material.

External creative tools, including Arcane Mapper, may participate in production workflows, but no single tool defines the platform or its architecture.

### Token Studio

Token Studio is envisioned as a component-based token builder rather than an unrestricted text-to-image prompt box. Users would assemble tokens through visible, compatible choices such as:

- Race or creature type.
- Head, face, and body characteristics.
- Arms, legs, and pose.
- Clothing and armor.
- Weapons, equipment, and accessories.
- Style, color, and presentation options.

The preview would update as the token is assembled. This requires controlled component sets, consistent proportions, attachment points, compositing rules, and a predictable rendering pipeline.

### Encounter Studio

Encounter Studio would combine maps, tokens, props, placement, lighting, visibility, environmental details, and scenario configuration into complete playable encounters.

It forms the bridge between individual downloadable assets and the full campaign runtime.

## High-level architecture

The current design groups the platform into four broad areas and thirteen principal subsystems:

| Area | Principal subsystems |
| --- | --- |
| Core runtime | Campaign State Engine; Actor and Control Layer; Validation and Adjudication; Event, Commit, and Snapshot System; Rules and Policy Binding |
| Intelligence | Campaign Master Engine; AI Player Runtime |
| Interaction | VTT Runtime; Visibility, Lighting, and Fog of War; Audio and Voice |
| Governance and support | Session and Authority; Ingestion and Normalization; Generative Content Governance; Replay and Director Mode |

Supporting models are also planned for identity, capabilities, knowledge boundaries, memory, concurrency, failure handling, configuration, logging, state queries, performance, interaction contracts, narrative pacing, world evolution, and scenario testing.

## Product progression

The platform is designed to grow through useful, progressively larger products:

1. **Asset production system** — controlled creation of maps, tokens, props, and related content.
2. **Asset catalog** — distribution of prepared tabletop assets.
3. **Token Studio** — customer-configured, component-based token creation.
4. **Encounter Studio** — construction of complete scenes and encounters.
5. **VTT runtime** — hosting and playing tabletop sessions.
6. **Campaign orchestration platform** — persistent, governed, AI-managed campaigns.

This progression allows the content ecosystem and the deterministic campaign engine to develop in parallel. Assets created early can later feed Token Studio, Encounter Studio, and the complete VTT rather than becoming disconnected products.

## Initial engineering roadmap

### Phase 1 — Deterministic campaign core

- Define canonical actors, intents, capabilities, events, and snapshots.
- Implement validation and deterministic resolution boundaries.
- Build a minimal command-line campaign runtime.
- Establish state queries, audit logging, and automated scenario tests.

### Phase 2 — Rules, authority, and knowledge

- Bind rules and campaign policies to validation.
- Implement actor-specific knowledge and perception models.
- Add session authority, permissions, and failure recovery.
- Establish reproducible event replay and snapshot restoration.

### Phase 3 — Intelligence layer

- Integrate the AI Campaign Master behind the validation boundary.
- Add persistent NPC and AI-player runtimes.
- Introduce governed ingestion of rules, setting material, and campaign content.

### Phase 4 — Play surfaces

- Develop the graphical VTT runtime.
- Add private and shared participant views.
- Implement visibility, lighting, fog of war, audio, and voice.
- Support remote, local, hybrid, and solo sessions.

### Phase 5 — Creation ecosystem

- Develop the asset production pipeline and catalog.
- Build Token Studio and Encounter Studio.
- Add governed generative-content workflows.
- Connect generated content directly to campaigns and replayable encounters.

## What VTCOP is—and is not

VTCOP is:

- A persistent campaign state and execution engine.
- A governed environment for AI-assisted tabletop play.
- A virtual tabletop for digital, physical, remote, hybrid, and solo sessions.
- A multi-agent narrative simulation platform.
- A content-production and tabletop asset ecosystem.
- A replayable record of campaign decisions and consequences.

VTCOP is not:

- An unrestricted chatbot pretending to be a Game Master.
- A collection of disconnected generation tools.
- A conventional VTT with AI narration attached afterward.
- A system in which model output automatically becomes campaign truth.
- A completed software product in its current phase.

## Vision

In its complete form, VTCOP will function as a unified operating environment for tabletop campaigns: a virtual tabletop, AI Campaign Master, multiplayer narrative simulator, campaign database, content-generation system, tabletop asset ecosystem, and persistent world engine.

Its defining goal is not simply to add AI to tabletop gaming. It is to place AI inside a controlled architecture where the world remains coherent, authority is explicit, knowledge is bounded, actions are validated, consequences persist, and the complete campaign can be understood, audited, replayed, and extended.
