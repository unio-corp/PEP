# Product Experience Platform — Software Design Specification (Developer Edition)

## Obiettivo
Questa versione è orientata al team di sviluppo e definisce architettura, requisiti implementativi e contratti tra moduli.

# 1. Architettura
- Frontend: React + TypeScript + Vite
- Rendering: @react-three/fiber + Three.js
- Asset: GLB + Draco + KTX2
- State: Zustand (consigliato)
- Routing: React Router
- Analytics: provider astratto (GA4, PostHog, Segment)

## Moduli
- core/
- experience/
- rendering/
- interaction/
- deformation/
- feedback/
- analytics/
- config/
- localization/
- ui/
- debug/

# 2. Requisiti funzionali

FR-001 Boot applicazione
FR-002 Routing tramite querystring
FR-003 Configurazione canale
FR-004 Selezione taglia
FR-005 Caricamento GLB
FR-006 Viewer 3D
FR-007 Scala reale
FR-008 Rotazione
FR-009 Zoom
FR-010 Pressione locale
FR-011 Compressione globale
FR-012 Ritorno elastico
FR-013 Feedback aptico
FR-014 Feedback audio
FR-015 CTA parametrica
FR-016 Analytics
FR-017 Debug panel

# 3. NFR
NFR-001 60 FPS
NFR-002 Mobile first
NFR-003 Lazy loading
NFR-004 Browser Safari/Chrome
NFR-005 TypeScript strict
NFR-006 Nessun memory leak

# 4. Event Bus
ModelLoaded
SizeSelected
TouchStart
TouchMove
TouchEnd
CompressionStart
CompressionEnd
RecoverStart
RecoverEnd
ExperienceCompleted
CTAClick

# 5. API interne

ConfigService
ExperienceController
MeshDeformer
GestureManager
FeedbackManager
AnalyticsService

# 6. Store

experience
channel
product
gesture
viewer
analytics
debug

# 7. Query parameters

product
size
channel
campaign
lang
theme
mode
cta
debug

# 8. Analytics schema

event_name
timestamp
session_id
channel
campaign
size
duration
device
browser

# 9. Test

Unit
Integration
Rendering
Touch
Performance
Regression
Cross-device

# 10. Roadmap tecnica
Sprint 1 Foundation
Sprint 2 Viewer
Sprint 3 Interaction
Sprint 4 Deformation
Sprint 5 Feedback
Sprint 6 Analytics
Sprint 7 QA
Sprint 8 Release
