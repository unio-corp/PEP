# Prompt Series — Product Experience Platform
### Per Claude Design · modello Fable 5

Serie di prompt incrementali derivata dalla *Software Design Specification (Developer Edition)*.
Ogni prompt è autoconsistente: copia il blocco, incollalo in Claude Design, valida l'output, poi passa al successivo.

---

## Come usare questa serie

1. **Apri con il Prompt 0.** Stabilisce ruolo, stack, NFR e design language, e forza il modello a *pianificare prima di scrivere codice*. Confermi il piano prima di procedere.
2. **Procedi in ordine (1 → 6).** Ogni step aggiunge un livello e chiude una fascia di FR/NFR. I "Criteri di accettazione" sono il tuo checkpoint SDD/TDD.
3. **La sezione "Fuori scope"** di ogni prompt evita scope creep: impedisce a Fable 5 di anticipare feature che arriveranno dopo.
4. **Fallback runtime.** Se in Claude Design `@react-three/fiber` non è disponibile, i prompt istruiscono già il modello a ripiegare su Three.js vanilla mantenendo la stessa architettura a moduli.
5. **Bonus single-shot** in fondo: usalo quando vuoi un prototipo completo (ma più grezzo) in un colpo solo, saltando l'incrementale.

Mappa FR → prompt: `0` contesto · `1` FR-001→004 · `2` FR-005→009 · `3` FR-010→012 · `4` FR-013→015 · `5` FR-016→017 · `6` NFR-001→006 + QA.

---

## PROMPT 0 — Contesto di progetto & design system

> Incollalo per primo. Non produce codice: produce il piano che approverai.

Sei un senior front-end engineer specializzato in esperienze 3D interattive per e-commerce fashion/retail. Costruiamo insieme, in modo **incrementale**, una "Product Experience Platform": un viewer di prodotto 3D con interazioni tattili (pressione locale, compressione globale, ritorno elastico), feedback aptico/audio, CTA parametrica e analytics.

**Stack obbligatorio**
- React + TypeScript (strict) + Vite
- `@react-three/fiber` + Three.js per il rendering — *fallback: Three.js vanilla se r3f non è disponibile nell'ambiente, mantenendo la stessa architettura a moduli*
- Asset 3D: GLB + Draco + KTX2
- State management: Zustand
- Routing: React Router, con stato guidato da querystring
- Analytics: provider astratto con adapter intercambiabili (GA4 / PostHog / Segment)

**Vincoli non funzionali (sempre validi)**
- 60 FPS su mobile; approccio mobile-first
- Lazy loading degli asset pesanti
- Compatibilità Safari + Chrome
- TypeScript strict: nessun `any` implicito, tipi espliciti su event bus e store
- Nessun memory leak: `dispose()` di geometrie/materiali/texture, cleanup di listener e `requestAnimationFrame` allo smontaggio

**Architettura a moduli**
`core · experience · rendering · interaction · deformation · feedback · analytics · config · localization · ui · debug`
Comunicazione tra moduli tramite **event bus tipizzato**. Eventi:
`ModelLoaded · SizeSelected · TouchStart · TouchMove · TouchEnd · CompressionStart · CompressionEnd · RecoverStart · RecoverEnd · ExperienceCompleted · CTAClick`

**API interne di riferimento**
`ConfigService · ExperienceController · MeshDeformer · GestureManager · FeedbackManager · AnalyticsService`

**Design language**
Minimale ed editoriale, da fashion/retail: molto spazio bianco, tipografia elegante, palette neutra con un singolo accento. Il prodotto 3D è il protagonista assoluto della scena; l'UI è discreta e non compete con esso.

**Adesso NON scrivere codice.** Rispondi solo con:
1. La tua interpretazione dell'architettura (5–8 righe).
2. L'albero dei file/moduli che proporrai.
3. Le dipendenze che installerai e l'eventuale strategia di fallback rendering.

Attendi la mia conferma prima di procedere allo scaffold.

---

## PROMPT 1 — Fondamenta: boot, routing, config canale, selezione taglia

> Copre FR-001, FR-002, FR-003, FR-004.

Implementa lo scheletro dell'applicazione.

**Requisiti**
- **FR-001 Boot** — entry point, provider Zustand, error boundary, `Suspense` per il lazy loading.
- **FR-002 Routing via querystring** — leggi e valida i parametri `product`, `size`, `channel`, `campaign`, `lang`, `theme`, `mode`, `cta`, `debug`. Tieni lo stato sincronizzato con l'URL (deep-link friendly).
- **FR-003 Configurazione canale** — `ConfigService` che risolve la configurazione da `channel` + `campaign` (asset, CTA, tema). Struttura tipizzata con default sicuri.
- **FR-004 Selezione taglia** — UI di selezione taglia che emette `SizeSelected` sull'event bus e aggiorna lo store.

**Store (slice Zustand):** `channel`, `product`, `experience`, `debug`.

**Criteri di accettazione**
- Aprendo l'app con `?product=X&size=M&channel=web&debug=1`, lo stato riflette i parametri e il debug panel è attivo.
- Un parametro non valido ricade sul default **senza crash**.
- L'event bus è tipizzato; `SizeSelected` viene loggato in console in modalità debug.

**Fuori scope in questo step:** rendering 3D, deformazione, feedback. Usa un placeholder statico per l'area viewer.

---

## PROMPT 2 — Viewer 3D: caricamento GLB, scala reale, orbit, zoom

> Copre FR-005 → FR-009. Applica già NFR-001/003.

Sostituisci il placeholder con il viewer 3D reale.

**Requisiti**
- **FR-005 Caricamento GLB** — Draco + KTX2 (loader configurati, lazy). Emetti `ModelLoaded` a fine caricamento; mostra skeleton/loader durante il fetch.
- **FR-006 Viewer 3D** — scena con luci soft, ambiente/HDRI leggero, ombra a contatto, camera calibrata sul prodotto.
- **FR-007 Scala reale** — il modello è renderizzato a dimensione fisica reale in base alla taglia selezionata (mappa taglia → dimensioni in mm). Prevedi un riferimento di scala opzionale.
- **FR-008 Rotazione** — orbit controls con damping, limiti verticali, auto-rotate disattivabile.
- **FR-009 Zoom** — pinch su mobile + wheel su desktop, con `minDistance`/`maxDistance`.

**NFR attivi qui:** 60 FPS (`dispose` corretto, nessun re-render inutile dentro `useFrame`), lazy loading del GLB, gestione del resize.

**Criteri di accettazione**
- Cambiando `size`, il modello si ridimensiona in modo coerente.
- Su mobile pinch-zoom e drag-rotate sono fluidi; nessun warning di memory leak allo smontaggio del viewer.

**Fuori scope:** deformazione della mesh, feedback aptico/audio.

---

## PROMPT 3 — Interazione tattile e deformazione della mesh

> Copre FR-010 → FR-012. È il cuore dell'esperienza: dedicagli un'iterazione a parte.

Aggiungi la deformazione fisica del prodotto in risposta al tocco.

**Requisiti**
- **FR-010 Pressione locale** — su `TouchStart`/`TouchMove` in un punto della mesh, deforma localmente i vertici attorno al punto di contatto con falloff radiale. Emetti `TouchStart` / `TouchMove` / `TouchEnd`.
- **FR-011 Compressione globale** — gesture di "stretta" (due dita o pressione prolungata) che comprime l'intero modello lungo un asse. Emetti `CompressionStart` / `CompressionEnd`.
- **FR-012 Ritorno elastico** — al rilascio, la mesh torna alla forma originale con easing elastico (spring). Emetti `RecoverStart` / `RecoverEnd`.

**Implementazione**
- `MeshDeformer` opera sui vertici della geometria (o via displacement/shader per performance su mesh dense).
- `GestureManager` normalizza input pointer/touch (unico modello di eventi per desktop e mobile).
- Conserva una copia della **posizione a riposo** dei vertici per il ritorno.
- Il recovery usa una **molla numerica smorzata** (damped spring), non una lerp lineare: overshoot leggero + smorzamento.

**Criteri di accettazione**
- Deformazione fluida a 60 FPS anche durante la compressione.
- Ritorno elastico credibile (piccolo overshoot, poi smorzamento).
- Nessuna deriva della mesh dopo cicli ripetuti di pressione/rilascio.

**Fuori scope:** audio/aptica, CTA, analytics.

---

## PROMPT 4 — Feedback aptico, audio e CTA parametrica

> Copre FR-013 → FR-015.

Aggiungi il layer sensoriale e la call-to-action.

**Requisiti**
- **FR-013 Feedback aptico** — `navigator.vibrate` (dove supportato) sincronizzato con gli eventi di deformazione: pattern distinti per pressione, compressione e recovery. Degradazione graceful dove non supportato.
- **FR-014 Feedback audio** — micro-suoni sottili (contatto, compressione, rilascio) via Web Audio API, precaricati. Controllo mute; rispetto di `prefers-reduced-motion` e dell'autoplay policy (audio sbloccato solo dopo interazione utente).
- **FR-015 CTA parametrica** — label / target / stile derivati da `config` (canale + campagna) e dal parametro `cta`. Emetti `CTAClick`. Al completamento dell'esperienza emetti `ExperienceCompleted`.

**Implementazione:** `FeedbackManager` centralizza aptica + audio e si sottoscrive all'event bus.

**Criteri di accettazione**
- Aptica e audio sono coerenti con la fase di interazione e disattivabili.
- La CTA cambia in base a `?channel=` e `?cta=`.
- Nessun errore di autoplay audio (gesture-gated).

**Fuori scope:** analytics, debug panel.

---

## PROMPT 5 — Analytics astratta e Debug panel

> Copre FR-016 → FR-017.

Chiudi le funzionalità con osservabilità e strumenti di sviluppo.

**Requisiti**
- **FR-016 Analytics** — `AnalyticsService` con provider astratto (adapter GA4 / PostHog / Segment intercambiabili + un adapter "console" di default per la verifica). Traccia ogni evento dell'event bus mappandolo sullo schema:
  `event_name · timestamp · session_id · channel · campaign · size · duration · device · browser`.
  `ExperienceCompleted` include la durata totale della sessione.
- **FR-017 Debug panel** — attivo con `?debug=1`. Mostra FPS, stato dello store, ultimi eventi sull'event bus, parametri risolti, info device/browser. Toggle per audio / aptica / auto-rotate.

**Criteri di accettazione**
- Ogni evento chiave produce un evento analytics conforme allo schema (verificabile nell'adapter console).
- Il debug panel non finisce nel bundle di produzione (tree-shaken quando `debug` è off).

**Fuori scope:** nuove feature. Solo strumentazione.

---

## PROMPT 6 — Hardening: performance, mobile, memory, cross-device

> Copre NFR-001 → NFR-006 + il piano di test.

Passa in rassegna l'intera esperienza e portala in condizione di release.

**Verifica e correggi rispetto agli NFR**
- **NFR-001 60 FPS** — profila `useFrame`, azzera le allocazioni per-frame, usa `useMemo`/instancing dove utile.
- **NFR-002 Mobile-first** — layout e gesture ottimizzati per touch, safe-area, nessuna dipendenza da hover.
- **NFR-003 Lazy loading** — code-split del viewer 3D e degli asset; skeleton/placeholder.
- **NFR-004 Safari + Chrome** — verifica KTX2/Draco, Web Audio, `vibrate`, pointer events.
- **NFR-005 TypeScript strict** — zero `any`, tipi espliciti su event bus e store.
- **NFR-006 Nessun memory leak** — `dispose()` di geometrie/materiali/texture, cancellazione di rAF e listener allo smontaggio; test di mount/unmount ripetuto.

**Output richiesto:** un report con (1) cosa hai cambiato, (2) dove c'erano rischi di leak o frame drop, (3) una checklist di QA con lo stato di ciascuna voce:
`Unit · Integration · Rendering · Touch · Performance · Regression · Cross-device`.

---

## Prompt BONUS — Single-shot (prototipo completo compatto)

> Usalo per un prototipo end-to-end veloce, saltando l'incrementale. Output più grezzo ma completo.

Sei un senior front-end engineer specializzato in esperienze 3D per e-commerce. Costruisci un prototipo interattivo funzionante di "Product Experience Platform" in React + TypeScript, rendering con `@react-three/fiber` + Three.js (fallback Three.js vanilla se r3f non disponibile). Priorità: mobile-first, 60 FPS, nessun memory leak, TypeScript strict.

L'esperienza: viewer 3D di un prodotto morbido caricato da GLB (Draco/KTX2), reso a scala reale in base alla taglia; orbit + pinch-zoom; **deformazione tattile** con pressione locale (falloff radiale), compressione globale (gesture di stretta) e **ritorno elastico** con molla smorzata; feedback aptico (`navigator.vibrate`) e audio sottile (Web Audio, gesture-gated) sincronizzati alle fasi; CTA parametrica da querystring; event bus tipizzato (`ModelLoaded, SizeSelected, TouchStart/Move/End, CompressionStart/End, RecoverStart/End, ExperienceCompleted, CTAClick`); analytics astratta con adapter console; debug panel attivo con `?debug=1` (FPS, store, ultimi eventi).

Parametri querystring: `product, size, channel, campaign, lang, theme, mode, cta, debug`, con default sicuri.
Design: minimale ed editoriale, palette neutra con un accento, il prodotto 3D come protagonista.

Prima descrivi in 5 righe l'architettura a moduli (`core, experience, rendering, interaction, deformation, feedback, analytics, config, localization, ui, debug`), poi genera il prototipo completo.
