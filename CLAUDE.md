# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository State

This is a **documentation-only repository** — there is no application code, build system, package manager, or test suite yet. It contains the design specifications for the **Product Experience Platform (PEP)**, a planned standalone web app delivering an interactive 3D product-discovery experience (initially for a menstrual disc), reachable from multiple touchpoints (landing pages, QR codes, WhatsApp, ads, ecommerce).

All specification documents are written in **Italian**. Keep new or updated documentation in Italian to stay consistent, unless asked otherwise.

## Documents

- `doc/Product_Experience_Platform_Volume_1_Vision_Product_Architecture.md` — Vision, business goals, conceptual architecture, bounded contexts, experience runtime pipeline, KPIs, roadmap. Volume 1 of a planned multi-volume set (later volumes: runtime, rendering, interaction, deformation, analytics, testing, coding standards, CI/CD, deployment).
- `doc/Product_Experience_Platform_SDS_Disco_Mestruale.md` — The full Software Design Specification (42 sections): requirements (FR-01…FR-16), state machine, 3D model technical sheets (sizes S/L with exact dimensions), mesh/topology budgets, PBR material parameters, gesture system, deformation engine, analytics events, channel configuration presets, QA plan, acceptance criteria.
- `doc/Product_Experience_Platform_SDS_Developer_Edition.md` — Condensed developer-facing SDS: module list, requirement IDs (FR-001…FR-017), event bus events, internal APIs, store slices, query parameters, analytics schema, sprint roadmap.

Note: the two SDS documents use different requirement numbering schemes (FR-01…FR-16 vs FR-001…FR-017). When cross-referencing requirements, cite which document you mean.

## Planned Architecture (per the specs)

When implementation begins, the specs mandate:

- **Stack**: React + TypeScript (strict) + Vite; Three.js via @react-three/fiber (+ drei); Zustand for state; React Router; abstracted analytics provider (GA4/PostHog/Segment).
- **Assets**: GLB with Draco/Meshopt compression, KTX2/WebP textures, ≤8k triangles for mobile.
- **Design principles**: Configuration over Code (experiences configured via URL query params — `product`, `size`, `channel`, `campaign`, `lang`, `theme`, `mode`, `cta`, `debug` — never via code duplication), event-driven communication between bounded contexts, mobile-first, 60 FPS target.
- **Core flow**: Touchpoint → Router → Channel Config Loader → Experience Runtime (rendering, interaction, feedback, analytics, CTA engines).
- **State machine**: Loading → Intro → SizeSelection → ViewerReady → Exploring → Pressing/Compressing → Recovering → CTA, with an Error/retry path. State must live in one centralized store, not scattered.
- **Interaction rules**: touch on model = manipulation (1 finger = local deformation, 2 fingers = global compression); touch outside model = camera/rotation; deformation is credible-looking, not physically accurate simulation.
- **Planned repo layout** (SDS §39.2): `src/` with `assets/`, `config/`, `constants/`, `core/`, `experience/`, `interaction/`, `materials/`, `model/`, `scene/`, `services/`, `state/`, `ui/`, `analytics/`, `utils/`.
- **Analytics** is a first-class, independent, swappable layer; events (e.g. `size_selected`, `pressure_start`, `compression_end`, `cta_click`, `experience_complete`) carry channel/campaign/size/device parameters.

## Working in This Repo

- There are no build, lint, or test commands — changes are edits to Markdown specs.
- Specs use Mermaid diagrams (flowcharts, state diagrams) and Markdown tables for technical data; follow that convention when extending them.
- Product dimension data (size S/L technical sheets in SDS §17–18 and §41) is duplicated within the SDS — keep both occurrences in sync if values change.
