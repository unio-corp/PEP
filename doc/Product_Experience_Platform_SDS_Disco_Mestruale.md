# Software Design Specification (SDS)
## Product Experience Platform
### Esperienza Web 3D Interattiva per la Scoperta del Disco Mestruale

**Versione:** 1.0  
**Stato:** Draft tecnico esteso  
**Tipo di prodotto:** Product Experience Platform standalone  
**Canali di accesso:** Landing page, advertising, WhatsApp, QR code, email, ecommerce, social ads, customer care  
**Target device:** Smartphone e tablet touch  
**Obiettivo:** Presentare il disco mestruale attraverso una micro-esperienza 3D immersiva, misurabile e riutilizzabile su più touchpoint

---

# 1. Introduzione

Questa SDS definisce la progettazione funzionale, visiva, tecnica e architetturale di una **Product Experience Platform** dedicata alla scoperta del disco mestruale.

La piattaforma non deve essere interpretata come una semplice landing page con un elemento 3D, ma come un **motore di esperienza prodotto** distribuito, richiamabile da più punti del percorso utente e configurabile per contesto, canale e obiettivo di campagna.

Il comportamento previsto è il seguente:

- l’utente arriva da un touchpoint esterno;
- la piattaforma identifica il canale di ingresso e applica la configurazione corrispondente;
- viene presentata un’esperienza coerente e personalizzata;
- l’utente seleziona la taglia;
- esplora il modello 3D in scala reale;
- manipola il disco tramite touch;
- riceve feedback visivo, aptico e sonoro;
- conclude l’esperienza tramite call-to-action coerente con il canale.

---

# 2. Visione di prodotto

## 2.1 Problema da risolvere
Il disco mestruale è un prodotto che beneficia molto di una comprensione visiva e tattile. Nelle normali schede prodotto, l’utente fatica spesso a percepirne:

- dimensioni reali;
- forma tridimensionale;
- morbidezza;
- capacità di deformazione;
- facilità di manipolazione;
- differenze tra taglie.

La piattaforma deve colmare questo gap percettivo.

## 2.2 Soluzione
La soluzione è una piattaforma digitale che permette di scoprire il prodotto in modo interattivo, coerente e tracciabile, distribuendo la stessa esperienza attraverso più canali.

## 2.3 Obiettivi strategici
- aumentare comprensione e fiducia;
- migliorare engagement e tempo di interazione;
- supportare conversione e assistenza;
- creare un asset riutilizzabile per future campagne e prodotti;
- raccogliere insight utili sul comportamento degli utenti.

---

# 3. Definizione della Product Experience Platform

## 3.1 Definizione
La Product Experience Platform è un’applicazione web standalone che espone una o più esperienze digitali di prodotto.

L’esperienza è:
- accessibile via URL dedicato;
- configurabile per canale;
- riutilizzabile su landing, advertising, messaggistica e QR;
- centrata su un modello 3D interattivo;
- misurabile tramite eventi analitici.

## 3.2 Caratteristiche distintive
La piattaforma si differenzia da una landing tradizionale perché:
- non è statica;
- non è legata a un unico flusso;
- non contiene una singola esperienza monolitica;
- usa configurazioni dinamiche per adattarsi al contesto;
- espone eventi di tracking e stati di esperienza.

## 3.3 Principio di riuso
La piattaforma deve consentire di:
- richiamare la stessa esperienza da più canali;
- cambiare interfaccia e CTA senza duplicare codice;
- introdurre futuri prodotti senza rifattorizzazioni profonde;
- gestire varianti di contenuto e campagne.

---

# 4. Ambito del progetto

## 4.1 In ambito
- esperienza web standalone;
- scelta taglia disco;
- rendering 3D in scala reale;
- rotazione e zoom;
- deformazione localizzata e globale;
- ritorno elastico;
- feedback aptico e sonoro;
- configurazione per canale;
- analytics eventi;
- pannello tecnico prototipo;
- CTA finale parametrica;
- supporto a più landing e touchpoint.

## 4.2 Fuori ambito
- backend ecommerce transazionale;
- gestione magazzino;
- login utente;
- personalizzazione persistente avanzata lato account;
- simulazione fisica scientificamente accurata;
- realtà aumentata nella prima release;
- motore CMS completo di produzione editoriale.

---

# 5. Stakeholder

## 5.1 Stakeholder principali
- **Marketing**: vuole una piattaforma efficace e misurabile.
- **E-commerce**: vuole supportare conversione e scheda prodotto.
- **UX/UI**: progetta il flusso e l’estetica.
- **3D artist**: cura modello e materiali.
- **Frontend engineer**: realizza l’esperienza.
- **Data analyst**: interpreta eventi e conversioni.
- **Customer care / CRM**: usa link diretti per assistenza.
- **Utente finale**: esplora il prodotto in modo semplice.

## 5.2 Bisogni per stakeholder
### Marketing
- una piattaforma richiamabile da campagne e advertising;
- varianti per canale;
- metriche affidabili.

### Prodotto
- un’esperienza premium;
- forte chiarezza delle dimensioni reali;
- supporto a differenti taglie.

### Tech
- modularità;
- manutenzione;
- ottimizzazione mobile.

---

# 6. User Journey multi-touchpoint

## 6.1 Touchpoint supportati
La piattaforma deve poter essere raggiunta da:
- landing page;
- QR code su packaging o materiali stampati;
- WhatsApp;
- Instagram / Facebook / TikTok ads;
- email marketing;
- supporto clienti;
- scheda prodotto ecommerce;
- campagne retargeting;
- blog o contenuti educational.

## 6.2 Flusso generale

```mermaid
flowchart TD
    A[Touchpoint esterno] --> B[URL con parametri]
    B --> C[Caricamento configurazione canale]
    C --> D[Intro / stato iniziale]
    D --> E[Selezione taglia]
    E --> F[Viewer 3D]
    F --> G[Interazione touch]
    G --> H[Feedback sensoriale]
    H --> I[Tracking eventi]
    I --> J[CTA finale]
```

## 6.3 Variazioni per canale
### Landing page
- maggior spazio alla narrazione;
- CTA più evidenti;
- contenuti di supporto più estesi.

### Advertising
- esperienza più breve;
- intro minimal;
- focus su esplorazione rapida.

### WhatsApp
- accesso diretto;
- copy più immediato;
- CTA orientata all’azione rapida o al supporto.

### QR code
- zero frizione;
- onboarding essenziale;
- focus sulla scoperta rapida.

### Scheda prodotto ecommerce
- integrazione visiva forte;
- CTA verso acquisto;
- indicazioni più orientate a dimensioni e fit.

---

# 7. Obiettivi di business

## 7.1 Obiettivi primari
- aumentare la comprensione del prodotto;
- ridurre il dubbio tra taglie;
- migliorare la qualità percepita;
- aumentare il tasso di interazione con la scheda prodotto;
- favorire la conversione.

## 7.2 Obiettivi secondari
- supportare campagne brand;
- raccogliere insight comportamentali;
- generare contenuti riutilizzabili;
- migliorare l’esperienza post-click.

## 7.3 KPI suggeriti
- click-through rate dalla campagna;
- tempo medio nella piattaforma;
- percentuale completamento esperienza;
- interazioni con il modello;
- selezione taglia;
- ritorno alla CTA;
- conversion rate assistito;
- retention dell’utente per sessione.

---

# 8. Requisiti funzionali

## 8.1 Elenco requisiti
**FR-01** Accesso tramite URL standalone con parametri di canale.  
**FR-02** Caricamento della configurazione in base al touchpoint.  
**FR-03** Selezione taglia del disco.  
**FR-04** Visualizzazione del modello 3D in scala reale.  
**FR-05** Rotazione del modello.  
**FR-06** Zoom del modello.  
**FR-07** Deformazione con un dito.  
**FR-08** Compressione con due dita.  
**FR-09** Ritorno elastico alla forma originale.  
**FR-10** Feedback aptico e sonoro.  
**FR-11** Pannello di configurazione per prototipo.  
**FR-12** CTA parametrica per canale.  
**FR-13** Tracking degli eventi di interazione.  
**FR-14** Gestione lingua / localizzazione.  
**FR-15** Gestione dello stato esperienza.  
**FR-16** Reset modello e parametri.

## 8.2 Descrizione sintetica
La piattaforma guida l’utente con una micro-esperienza immersiva, offrendo una lettura immediata del prodotto e una struttura adattabile al contesto di ingresso.

---

# 9. Requisiti non funzionali

## 9.1 Prestazioni
- target 60 FPS;
- transizioni fluide;
- basso tempo di caricamento;
- basso impatto sulla memoria;
- rendering efficiente del modello.

## 9.2 Compatibilità
- Safari iOS;
- Chrome Android;
- browser mobile moderni;
- layout responsive;
- supporto orientamento portrait e landscape.

## 9.3 Affidabilità
- nessun blocco durante il touch;
- fallback in caso di funzionalità mancanti;
- gestione robusta di input imprevisti;
- nessun crash per mancato supporto aptico.

## 9.4 Manutenibilità
- separazione moduli;
- configurazioni esterne;
- eventi tracciabili;
- architettura estendibile.

## 9.5 Sicurezza
- URL parametrizzati ma validati;
- nessuna esposizione di dati sensibili;
- implementazione CSP dove possibile;
- protezione contro injection nelle configurazioni.

---

# 10. Architettura della piattaforma

## 10.1 Architettura concettuale

```mermaid
flowchart LR
    U[Utente] --> T[Touchpoint esterno]
    T --> R[Router / Entry]
    R --> C[Channel Config Loader]
    C --> S[State Manager]
    S --> V[3D Experience Viewer]
    V --> G[Gesture Controller]
    G --> M[Mesh Deformer]
    G --> K[Camera Controller]
    G --> F[Feedback Manager]
    F --> H[Haptics]
    F --> A[Audio]
    V --> X[Analytics Tracker]
    V --> D[Debug Panel]
    D --> P[Prototype Configuration]
    C --> L[Localization Layer]
```

## 10.2 Principi architetturali
- composizione per moduli;
- configurazione per canale;
- stato centralizzato per l’esperienza;
- separazione tra rendering e business logic;
- gestione declarativa della UI;
- analytics come parte del sistema, non aggiunta successiva.

---

# 11. Stack tecnologico consigliato

## 11.1 Frontend
- React
- TypeScript
- Vite

## 11.2 3D
- Three.js
- @react-three/fiber
- @react-three/drei

## 11.3 Asset pipeline
- Blender
- GLTF / GLB
- Draco Compression
- Meshopt Compression
- KTX2 / WebP per texture

## 11.4 UI e debug
- Tweakpane oppure lil-gui
- CSS Modules o Tailwind, in base alla direzione visiva
- Framer Motion solo per microinterazioni UI, non per la scena 3D

## 11.5 Sensori e feedback
- Web Audio API
- Vibration API
- eventuali astrazioni per aptica native wrapper se il progetto evolve in app ibrida

---

# 12. Modello operativo della piattaforma

## 12.1 Concetto di Experience Runtime
La piattaforma deve essere considerata un runtime in grado di eseguire esperienze di prodotto differenti in funzione di:
- prodotto;
- taglia;
- lingua;
- canale;
- campagna;
- obiettivo di CTA.

## 12.2 Parametri di ingresso
Esempi:
- `product=disk`
- `size=S`
- `lang=it`
- `channel=whatsapp`
- `campaign=summer25`
- `theme=warm`
- `cta=shop`
- `mode=immersive`

## 12.3 Priorità di configurazione
1. configurazione di prodotto;
2. configurazione canale;
3. configurazione lingua;
4. configurazione campagna;
5. configurazione debug locale.

---

# 13. Routing e entry points

## 13.1 URL standalone
La piattaforma deve essere accessibile tramite URL dedicato, ad esempio:
- `experience.domain.tld`
- `experience.domain.tld/disk`
- `experience.domain.tld/disk?channel=whatsapp&size=L`

## 13.2 Routing logic
Il router determina:
- variante di esperienza;
- lingua;
- CTA;
- preset grafico;
- eventuali restrizioni di interazione;
- parametri di tracking.

## 13.3 Deep link
Il sistema deve supportare link profondi per:
- avviare direttamente una taglia;
- aprire un preset specifico;
- riprendere una campagna;
- passare a una scheda prodotto particolare.

---

# 14. Gestione dello stato

## 14.1 Stati principali
- Loading
- Intro
- SizeSelection
- ViewerReady
- Exploring
- Pressing
- Compressing
- Releasing
- Recovering
- CTA
- Error
- Debug

## 14.2 Diagramma stati

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Intro: asset ready
    Intro --> SizeSelection
    SizeSelection --> ViewerReady: taglia scelta
    ViewerReady --> Exploring
    Exploring --> Pressing: 1 dito sul modello
    Exploring --> Compressing: 2 dita sul modello
    Pressing --> Recovering: release
    Compressing --> Recovering: release
    Recovering --> Exploring: elastic return end
    Exploring --> CTA: experience end
    Loading --> Error: asset failed
    Error --> Loading: retry
```

## 14.3 Gestione stati
Lo stato non deve vivere in più punti non sincronizzati.  
Si raccomanda:
- state manager centralizzato;
- event bus leggero o store globale;
- machine a stati esplicita, se necessario, per le transizioni touch.

---

# 15. Esperienza utente e UX

## 15.1 Principi
- immediatezza;
- chiarezza;
- riduzione del carico cognitivo;
- interazione naturale;
- feedback costante;
- estetica premium.

## 15.2 Obiettivi UX
L’utente deve capire:
- cosa sta vedendo;
- come può interagire;
- come percepire la taglia;
- come il materiale reagisce;
- come proseguire dopo l’esperienza.

## 15.3 Microcopy suggerito
- “Scegli la tua taglia”
- “Tocca e scopri”
- “Ruota il modello”
- “Prova a comprimere”
- “Ripristina”
- “Vai al prodotto”

## 15.4 Onboarding
L’onboarding deve essere minimo:
- una breve indicazione iniziale;
- hint visivo contestuale;
- nessun tutorial lungo;
- eventuale overlay removibile.

---

# 16. Specifiche del modello 3D

## 16.1 Requisito principale
Il modello deve rappresentare il disco mestruale con qualità sufficiente a sostenere:
- visualizzazione in scala reale;
- rotazione completa;
- close-up;
- deformazione touch.

## 16.2 Principi geometrici
- forma ellittica;
- notch ergonomico;
- continuità del profilo;
- bordo morbido;
- cavità interna credibile;
- topologia adatta alla deformazione.

## 16.3 Livelli di dettaglio
### Livello 1: distanza iniziale
Focus su silhouette, dimensioni e forma generale.

### Livello 2: zoom intermedio
Focus su bordo, rientranza e proporzioni.

### Livello 3: close-up
Focus su materiale, micro-luce, variazioni superficiali, risposta del mesh.

---

# 17. Scheda tecnica modello — Taglia L

## 17.1 Quote primarie

| Parametro | Valore |
|---|---:|
| Asse maggiore esterno | 73 mm |
| Asse minore esterno | 63 mm |
| Profondità totale | 34 mm |
| Rapporto profondità / asse maggiore | 0.466 |
| Capacità di riferimento | 60 ml |
| Forma in vista superiore | Ellisse con notch |

## 17.2 Quote secondarie

| Parametro | Valore |
|---|---:|
| Spessore bordo | 3–5 mm |
| Profondità basin interno | 9–15 mm |
| Spessore membrana centrale | 0.3–0.4 mm |
| Raggio di transizione | morbido, senza spigoli |
| Zona notch | deformazione continua del profilo |

## 17.3 Specifiche di modellazione
- mesh pulita;
- edge loop regolari;
- densità maggiore sul bordo;
- simmetria base con asimmetria introdotta dal notch;
- pivot centrato sulla geometria;
- assi coerenti con la pipeline glTF;
- UV semplici e leggibili.

## 17.4 Note implementative
La taglia L deve offrire una lettura immediata della dimensione percepita.  
Il volume non deve apparire né eccessivamente piatto né troppo alto.  
La proporzione generale deve essere equilibrata e convincente anche a medio zoom.

---

# 18. Scheda tecnica modello — Taglia S

## 18.1 Quote primarie

| Parametro | Valore |
|---|---:|
| Asse maggiore esterno | 65 mm |
| Asse minore esterno | 55 mm |
| Profondità totale | 30 mm |
| Rapporto profondità / asse maggiore | 0.462 |
| Capacità di riferimento | 40 ml |
| Forma in vista superiore | Ellisse con notch |

## 18.2 Quote secondarie

| Parametro | Valore |
|---|---:|
| Spessore bordo | 3–5 mm |
| Profondità basin interno | 9–15 mm |
| Spessore membrana centrale | 0.3–0.4 mm |
| Raggio di transizione | morbido, senza spigoli |
| Zona notch | deformazione continua del profilo |

## 18.3 Specifiche di modellazione
- mantenere il linguaggio formale della taglia L;
- ridurre la scala senza perdere qualità del dettaglio;
- evitare l’effetto “modellino semplificato”;
- garantire la stessa coerenza visiva in scala reale;
- verificare la leggibilità su schermi piccoli.

## 18.4 Note implementative
La taglia S deve risultare proporzionata e credibile.  
Non deve sembrare un semplice downscale, ma una variante progettata del medesimo oggetto.

---

# 19. Forma, silhouette e notch

## 19.1 Silhouette
Il disco deve essere letto come un oggetto morbido, ovoidale, ergonomico.

## 19.2 Notch
Il notch non deve essere:
- un taglio booleano netto;
- un foro duro;
- una discontinuità visiva.

Deve essere:
- una deformazione del bordo;
- una variazione di profilo graduale;
- un elemento ergonomico integrato nella geometria.

## 19.3 Continuità del profilo
È essenziale che:
- il bordo sia continuo;
- la rientranza sia naturale;
- non si vedano artefatti di modellazione;
- la forma resti credibile anche in rotazione.

---

# 20. Topologia e mesh

## 20.1 Linee guida
- preferenza per quad topology;
- triangolazione finale controllata;
- distribuzione coerente dei vertici;
- maggiore densità in aree ad alta deformazione;
- mesh predisposta a morph e deformazione runtime.

## 20.2 Budget poligonale
### Target mobile
- 5.000–8.000 triangoli.

### Target desktop
- 8.000–15.000 triangoli.

### Raccomandazione
Per una prima release mobile-first, restare il più possibile sotto gli 8.000 triangoli.

## 20.3 Limitazioni
- no triangolazione casuale;
- no mesh inutilmente dense;
- no autointersezioni;
- no pole eccessivamente complessi sulla superficie visibile.

---

# 21. Materiale e resa PBR

## 21.1 Aspetto del materiale
Il silicone deve apparire:
- satinato;
- leggermente translucido;
- morbido alla luce;
- non plastico;
- non metallico;
- non eccessivamente lucido.

## 21.2 Materiale consigliato
`MeshPhysicalMaterial` o equivalente in pipeline Three.js.

## 21.3 Parametri iniziali

| Proprietà | Valore |
|---|---:|
| roughness | 0.30 – 0.50 |
| metalness | 0 |
| transmission | 0.05 – 0.15 |
| thickness | 1 – 3 mm |
| ior | 1.40 |
| clearcoat | 0.10 – 0.20 |

## 21.4 Colore
Il colore non dovrebbe essere totalmente piatto.  
Si suggerisce:
- lieve noise procedurale;
- vertex color;
- texture molto morbida;
- gradiente cromatico leggero.

---

# 22. Illuminazione e ambiente

## 22.1 Setup
L’illuminazione deve essere soffusa, elegante e controllata.

## 22.2 Principi
- luci morbide;
- ombre leggere;
- riflessi diffusi;
- niente specularità aggressiva;
- ambiente coerente con il brand.

## 22.3 Parametri
- intensità ambiente;
- intensità key light;
- intensità fill light;
- shadow strength;
- exposure;
- tone mapping.

---

# 23. Formato asset e pipeline di export

## 23.1 Formato finale
- **GLB** come formato principale.

## 23.2 Compressione
- Draco;
- Meshopt, se coerente con la pipeline finale.

## 23.3 Texture
- massimo 2K per canale, salvo esigenze particolari;
- WebP o KTX2 preferibili;
- numero texture ridotto al minimo.

## 23.4 Pipeline consigliata

```mermaid
flowchart TD
    A[Blender] --> B[Pulizia mesh]
    B --> C[Applicazione trasformazioni]
    C --> D[UV unwrap]
    D --> E[Check normali]
    E --> F[Export GLB]
    F --> G[Compressione]
    G --> H[Import in Three.js / R3F]
    H --> I[Test su device reali]
```

---

# 24. Strategia di rendering

## 24.1 Obiettivo
Mantenere fluidità e leggibilità visiva.

## 24.2 Scelte consigliate
- una singola scena principale;
- un singolo oggetto principale;
- niente post-processing pesante;
- anti-aliasing se compatibile con il target;
- gestione attenta di ombre e riflessi.

## 24.3 Ottimizzazioni
- lazy load dell’asset;
- preload del GLB;
- cache dei materiali;
- aggiornamento mesh solo quando necessario;
- minimizzazione dei re-render React;
- separazione della scena 3D dalla UI.

---

# 25. Gestione della scala reale

## 25.1 Obiettivo
Far percepire all’utente il disco come oggetto fisicamente misurabile.

## 25.2 Principio
La scala 1:1 deve essere interpretata come obiettivo percettivo, non come uguaglianza perfetta indipendente da ogni device.

## 25.3 Requisiti
- conversione millimetri/pixel coerente;
- validazione su dispositivi rappresentativi;
- eventuale calibrazione per device specifici in QA;
- rispetto del layout e del viewport.

## 25.4 Nota importante
La coerenza percepita ha priorità rispetto alla precisione assoluta del singolo pannello.

---

# 26. Sistema di interazione

## 26.1 Gesture principali
- un dito: pressione / deformazione;
- due dita: compressione / pinch;
- drag esterno: rotazione o camera;
- tap: focus;
- long press: aumento progressivo della forza.

## 26.2 Regole di priorità
1. tocco sul modello → manipolazione;
2. tocco fuori dal modello → navigazione / rotazione;
3. due dita sul modello → compressione / pinch;
4. gesto di reset dedicato per tornare allo stato iniziale.

## 26.3 Diagramma di priorità

```mermaid
flowchart TD
    A[Touch Start] --> B{Touch sul modello?}
    B -- No --> C[Camera / Rotazione]
    B -- Sì --> D{Numero dita}
    D -- 1 --> E[Deformazione locale]
    D -- 2 --> F[Compressione globale / Pinch]
```

---

# 27. Motore di deformazione

## 27.1 Filosofia
Non si tratta di un simulatore fisico completo.  
L’obiettivo è un comportamento credibile, leggibile e fluido.

## 27.2 Architettura
- raycast sul modello;
- selezione dei vertici influenzati;
- calcolo falloff;
- offset della mesh;
- smoothing;
- ritorno elastico.

## 27.3 Parametri
- Radius;
- Strength;
- Elasticity;
- Damping;
- RecoverySpeed;
- MaxDisplacement;
- InfluenceFalloff;
- SmoothingIterations.

## 27.4 Comportamento
- la pressione cresce con il tempo di contatto;
- il rilascio produce recupero elastico;
- la doppia pressione produce schiacciamento globale;
- il modello non deve mai perdere la sua leggibilità.

---

# 28. Feedback sensoriale

## 28.1 Canali
- aptico;
- sonoro;
- visivo.

## 28.2 Aptica
- feedback leggero all’innesco;
- intensificazione durante la pressione;
- impulso morbido al rilascio.

## 28.3 Audio
- suoni bassi, soft, non invasivi;
- micro feedback sincronizzati;
- volume prudente;
- fallback mute o preferenze utente.

## 28.4 Visivo
- variazioni di shading;
- piccola risposta luminosa;
- effetto locale in area di pressione;
- feedback di recovery.

---

# 29. CTA e conversion design

## 29.1 CTA parametrica
La CTA deve cambiare in base al canale:
- landing: “Scopri di più” / “Vai al prodotto”;
- whatsapp: “Ricevi assistenza” / “Scopri la taglia”;
- ads: “Esplora ora”;
- ecommerce: “Acquista ora” / “Vedi dettagli”.

## 29.2 Logica
La CTA non deve interrompere l’esperienza, ma emergere come naturale conclusione del percorso.

## 29.3 Posizionamento
- fine esperienza;
- accesso persistente discreto;
- visibilità adattiva al canale.

---

# 30. Analytics e tracking

## 30.1 Obiettivo
Raccogliere dati utili senza compromettere l’esperienza.

## 30.2 Eventi da tracciare
- page_view;
- channel_entry;
- size_selected;
- model_loaded;
- rotation_start / rotation_end;
- zoom_start / zoom_end;
- pressure_start / pressure_update / pressure_end;
- compression_start / compression_end;
- haptic_triggered;
- audio_triggered;
- cta_click;
- experience_complete;
- error.

## 30.3 Parametri evento
- channel;
- campaign;
- size;
- language;
- device;
- browser;
- duration;
- interaction_count;
- max_pressure_duration;
- return_completion;
- cta_type.

## 30.4 Principio
L’analytics deve essere progettato come un layer indipendente e sostituibile.

---

# 31. Configurazione per canale

## 31.1 Canale come preset
Ogni punto di accesso può configurare:
- copy;
- layout;
- CTA;
- colori;
- durata dell’onboarding;
- intensità intro;
- tracking;
- storytelling.

## 31.2 Esempi di preset
### Landing
- più informativa;
- più storytelling;
- CTA finale commerciale.

### WhatsApp
- immediato;
- diretto;
- supportivo;
- CTA breve.

### Advertising
- minimal;
- forte impatto iniziale;
- focus su visual.

### QR code
- accesso rapido;
- poca distrazione;
- azione immediata.

---

# 32. Pannello di configurazione (solo prototipo)

## 32.1 Obiettivo
Il pannello serve per regolare in tempo reale il comportamento del modello, del materiale, dell’ambiente e dell’interazione.

## 32.2 Sezioni
### Modellazione / Materiale
- colore disco;
- roughness;
- transmission;
- thickness;
- ior;
- clearcoat;
- normal scale.

### Deformazione
- forza;
- elasticità;
- damping;
- raggio;
- velocità recupero;
- max displacement.

### Interazione
- sensibilità touch;
- rotazione;
- pinch;
- priorità gesto;
- reset.

### UI / Canale
- classe CSS background;
- preset visuale;
- visibilità overlay;
- variante CTA.

### Feedback
- intensità aptica;
- tipo aptico;
- audio on/off;
- volume;
- preset sonoro.

### Debug
- fps;
- draw calls;
- triangle count;
- memory usage;
- wireframe;
- normali;
- pressure map.

---

# 33. Accessibilità

## 33.1 Obiettivi
- supportare preferenze di riduzione movimento;
- mantenere contrasto testuale leggibile;
- offrire feedback alternativi quando il dispositivo non supporta aptica;
- evitare oneri cognitivi inutili.

## 33.2 Fallback
- no aptica → solo feedback visivo/audio;
- riduzione motion → animazioni meno incisive;
- schermo piccolo → overlay semplificati.

---

# 34. Sicurezza e privacy

## 34.1 Principi
- minimizzare dati raccolti;
- nessun dato personale sensibile necessario;
- configurazioni validate lato client;
- no esecuzione di input non controllato.

## 34.2 Privacy by design
- anonimizzazione degli eventi;
- riduzione dei dati di sessione;
- impostazioni coerenti con policy del sito ospitante.

---

# 35. Error handling

## 35.1 Casi principali
- modello non caricato;
- asset corrotto;
- browser non compatibile;
- aptica non supportata;
- audio bloccato per policy;
- touch non interpretabile;
- overflow di memoria.

## 35.2 Comportamento
Il sistema deve:
- mostrare fallback chiari;
- consentire retry;
- evitare schermate vuote;
- degradare in modo elegante.

---

# 36. QA e test plan

## 36.1 Test funzionali
- selezione taglia;
- caricamento modello corretto;
- visualizzazione in scala;
- interazioni touch;
- feedback;
- CTA;
- tracking eventi.

## 36.2 Test UX
- comprensione del gesto;
- comprensione delle dimensioni;
- qualità percepita;
- fluidità dell’esperienza;
- chiarezza delle CTA.

## 36.3 Test prestazionali
- FPS;
- frame time;
- tempo caricamento;
- stabilità input;
- uso memoria;
- tempi di recupero deformazione.

## 36.4 Test cross-device
- iPhone recente;
- iPhone fascia media;
- Android fascia media;
- Android entry premium;
- tablet;
- orientamento portrait/landscape.

---

# 37. Criteri di accettazione

## 37.1 Acceptance criteria principali
L’esperienza è considerata accettabile quando:
- il prodotto giusto viene caricato in base alla configurazione;
- la scala reale è percepita correttamente;
- l’interazione è fluida e comprensibile;
- la deformazione è credibile;
- il ritorno elastico è naturale;
- il canale determina l’esperienza in modo appropriato;
- la piattaforma raccoglie eventi utili;
- il codice è modulare e sostenibile.

## 37.2 Soglie minime
- nessun blocco nell’uso normale;
- degradazione accettabile quando aptica/audio non disponibili;
- esperienza comprensibile senza istruzioni complesse;
- supporto funzionante nei browser target.

---

# 38. Roadmap di sviluppo

## Fase 1 — Fondazione
- setup del progetto;
- routing standalone;
- configurazione canali;
- loading modello base;
- selezione taglia.

## Fase 2 — Viewer 3D
- rendering;
- scala reale;
- rotazione;
- zoom;
- onboarding.

## Fase 3 — Interazione
- raycast;
- pressione;
- compressione;
- ritorno elastico.

## Fase 4 — Feedback
- aptica;
- audio;
- feedback visivo.

## Fase 5 — Configurazione e debug
- pannello prototipo;
- preset;
- tuning.

## Fase 6 — Analytics e hardening
- eventi;
- performance;
- QA;
- ottimizzazione;
- rilascio.

---

# 39. Convenzioni di progetto

## 39.1 Naming
- componenti con nome descrittivo;
- moduli tecnici separati;
- asset catalogati per taglia e versione;
- preset nominati per funzione.

## 39.2 Struttura repository

```text
src/
  assets/
  config/
  constants/
  core/
  experience/
  interaction/
  materials/
  model/
  scene/
  services/
  state/
  ui/
  analytics/
  utils/
```

## 39.3 Principi di implementazione
- TypeScript strict;
- componenti isolati;
- side effect controllati;
- configurazioni esterne;
- test automatizzabili.

---

# 40. Estendibilità futura

La piattaforma deve poter crescere senza riscritture importanti.

## Possibili evoluzioni
- nuovi prodotti;
- nuove taglie;
- nuovi canali;
- versioni multilingua;
- analytics avanzate;
- tutorial guidati;
- integrazione AR;
- CMS per configurazioni;
- personalizzazione campagne;
- A/B testing nativo.

---

# 41. Schede tecniche sintetiche finali

## Taglia L
- Asse maggiore: 73 mm
- Asse minore: 63 mm
- Profondità: 34 mm
- Capacità: 60 ml
- Bordo: 3–5 mm
- Membrana: 0.3–0.4 mm
- Basin: 9–15 mm

## Taglia S
- Asse maggiore: 65 mm
- Asse minore: 55 mm
- Profondità: 30 mm
- Capacità: 40 ml
- Bordo: 3–5 mm
- Membrana: 0.3–0.4 mm
- Basin: 9–15 mm

---

# 42. Conclusione

Questa Software Design Specification definisce una **Product Experience Platform** standalone per la scoperta del disco mestruale, progettata per essere richiamabile da molteplici touchpoint e adattabile al contesto di ingresso.

L’approccio proposto consente di:
- offrire un’esperienza coerente e premium;
- migliorare la comprensione del prodotto;
- raccogliere dati utili;
- riutilizzare la stessa infrastruttura per futuri prodotti e campagne;
- creare un sistema solido, estendibile e professionale.

L’obiettivo non è costruire una singola pagina interattiva, ma una piattaforma digitale di presentazione prodotto, misurabile e riutilizzabile, capace di accompagnare l’utente in modo naturale lungo il processo di scoperta e acquisto.
