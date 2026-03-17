# AGV QR Positioning Tool — Spec per Claude Code

## Obiettivo

Costruire una **web app statica** (singolo `index.html`, zero backend proprietario) deployata su **GitHub Pages**, che permette a più utenti iPhone di fotografare simultaneamente i marker QR su un AGV e condividere i dati di posizionamento in tempo reale con un browser desktop che scarica il CSV finale.

---

## Architettura generale

```
iPhone A ──┐
iPhone B ──┼──► GitHub Pages (index.html) ──► Firebase RTDB ──► Browser desktop
iPhone C ──┘                                        │
                                                    └──► Export CSV
```

- **Frontend**: HTML + Vanilla JS + CSS in un singolo file `index.html`
- **Sync real-time**: Firebase Realtime Database (piano Spark gratuito, no server)
- **Nessun login**: gli utenti si uniscono con un codice sessione (4 caratteri)
- **Ruoli**: `operator` (iPhone, scatta foto) | `viewer` (desktop, vede tutto e scarica)
- **QR detection**: libreria `jsQR` via CDN (jsdelivr)
- **Omografia**: implementata in JS puro (DLT 4-punti, normalizzazione di Hartley)

---

## Stack tecnico

| Componente | Scelta | CDN |
|---|---|---|
| QR detection | `jsQR 1.4.0` | `https://cdn.jsdelivr.net/npm/jsqr@1.4.0/dist/jsQR.js` |
| Firebase SDK | `firebase 9.x` (compat) | `https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js` e `firebase-database-compat.js` |
| CSS | Vanilla, nessun framework | — |
| Font | Sistema (system-ui) — funziona su iOS senza caricamenti | — |

> **Nota**: usare SOLO CDN da `cdn.jsdelivr.net`, `unpkg.com`, `cdnjs.cloudflare.com`, `www.gstatic.com` — altri CDN potrebbero essere bloccati da CSP su GitHub Pages.

---

## Configurazione Firebase (da inserire nel codice)

Lo sviluppatore deve creare un progetto Firebase gratuito su https://console.firebase.google.com e incollare il proprio `firebaseConfig`. Nel codice lasciare un placeholder chiaro:

```js
// ⚠️  SOSTITUISCI con la tua configurazione Firebase
// console.firebase.google.com → Aggiungi app web → Copia firebaseConfig
const firebaseConfig = {
  apiKey:            "INSERISCI_API_KEY",
  authDomain:        "INSERISCI_PROJECT_ID.firebaseapp.com",
  databaseURL:       "https://INSERISCI_PROJECT_ID-default-rtdb.europe-west1.firebasedatabase.app",
  projectId:         "INSERISCI_PROJECT_ID",
  storageBucket:     "INSERISCI_PROJECT_ID.appspot.com",
  messagingSenderId: "INSERISCI_SENDER_ID",
  appId:             "INSERISCI_APP_ID"
};
```

### Regole Firebase RTDB (da copiare nella console Firebase → Realtime Database → Regole)

```json
{
  "rules": {
    "sessions": {
      "$sessionId": {
        ".read": true,
        ".write": true
      }
    }
  }
}
```

---

## Struttura dati Firebase

```
/sessions
  /{SESSION_CODE}               ← codice 4 caratteri uppercase (es. "A3K7")
    /meta
      created: timestamp
      name: string              ← nome sessione
      reference: {x, y, z, theta, ts}  ← posizione di riferimento t0
    /measurements
      /{pushId}
        operatorId: string      ← identificatore iPhone (random uuid locale)
        operatorName: string    ← nome operatore
        n: number
        x: number
        y: number
        z: number
        theta: number
        dx: number
        dy: number
        dz: number
        etot: number
        ts: string              ← ISO timestamp
        gndCount: number        ← quanti marker terra rilevati
        agvCount: number        ← quanti marker AGV rilevati
```

---

## Schermate e flusso UX

### Schermata 1 — Landing (prima apertura)

- Campo testo: **Nome operatore** (salvato in localStorage)
- Pulsante: **Crea nuova sessione** → genera codice 4 caratteri random → crea nodo Firebase
- Pulsante: **Unisciti a sessione esistente** → campo per inserire codice
- Toggle: **Modalità viewer** (per desktop che non ha camera)
- Il codice sessione va mostrato grande e copiabile per condividerlo via WhatsApp/chat

### Schermata 2 — Sessione attiva (modalità operator / iPhone)

Layout verticale ottimizzato per iPhone (thumb-friendly):

1. **Header**: codice sessione | nome operatore | badge connessione Firebase
2. **Preview camera** (usa `getUserMedia` con `facingMode: 'environment'`)
3. **Pulsante grande**: "SCATTA E ANALIZZA" (min 56px height, facile da toccare)
4. **Readout posizione**: X / Y / Z / θ in griglia 2×2
5. **Readout errore**: ΔX / ΔY / ΔZ / |E| in griglia 2×2 (vuoto finché non c'è riferimento)
6. **Badge QR**: T0 T1 T2 T3 V0 V1 V2 V3 — verde=rilevato, grigio=mancante
7. **Pulsanti azione**:
   - "Imposta t0 (riferimento)" — invia ref a Firebase, visibile a tutti
   - "Campiona posizione" — invia misura a Firebase
8. **Mini lista** ultime 3 misure (scroll)

### Schermata 3 — Sessione attiva (modalità viewer / desktop)

Layout 2 colonne:

- **Colonna sinistra**: tabella completa misure in real-time (aggiornamento live da Firebase)
- **Colonna destra**:
  - Riquadro riferimento t0 attivo
  - Statistiche: media, σ, max, min su |E|
  - Lista operatori attivi con ultima misura inviata
  - Pulsante **Esporta CSV** (tutte le misure di tutti gli operatori)
  - Pulsante **Stampa marker QR**

### Schermata 4 — Stampa marker (modale/pagina)

Genera pagina di stampa con:
- **Foglio 1 (Terra / A3)**: 4 QR — T0, T1, T2, T3 agli angoli di rettangolo 400×200 mm
- **Foglio 2 (AGV / A4)**: 4 QR — V0, V1, V2, V3 agli angoli di quadrato 200×200 mm
- Le immagini QR vengono generate via API pubblica: `https://api.qrserver.com/v1/create-qr-code/?size=600x600&data=T0&margin=6`
- Ogni QR ha etichetta leggibile sotto (es. "T0 — Angolo BL Terra")
- Istruzioni di montaggio nella pagina di stampa

---

## Configurazione fisica marker (costanti nel codice)

```js
const MARKER_CFG = {
  // Foglio Terra — rettangolo 400mm × 200mm
  // Origine = T0, X = destra, Z = profondità
  terra: {
    'T0': [  0,   0],   // basso-sinistra (origine)
    'T1': [400,   0],   // basso-destra
    'T2': [  0, 200],   // alto-sinistra
    'T3': [400, 200],   // alto-destra
  },
  // Foglio AGV — quadrato 200mm × 200mm
  agv: {
    'V0': [  0,   0],
    'V1': [200,   0],
    'V2': [  0, 200],
    'V3': [200, 200],
  },
  qrPhysicalSizeMm: 60,  // lato QR fisico stampato in mm
};
```

---

## Algoritmo di stima posizione (JS puro)

### 1. Rilevamento multi-QR (masking iterativo)

```
repeat up to 16 times:
  detected = jsQR(currentImageData)
  if not detected: break
  save {id, centerX, centerY, size, corners}
  paint detected region WHITE on offscreen canvas  ← così jsQR lo salta
```

### 2. Omografia 4-punti (DLT)

```
Input:  srcPts = pixel centers dei marker terra rilevati (min 3, ideale 4)
        dstPts = coordinate mm reali da MARKER_CFG.terra
Output: matrice H 3×3

Passi:
1. Normalizzazione di Hartley (srcPts → srcNorm, dstPts → dstNorm)
2. Costruzione matrice A (8×9) con le equazioni DLT
3. Soluzione con eliminazione Gaussiana con pivot parziale
4. Denormalizzazione: H = T_dst^-1 · H_norm · T_src
```

### 3. Stima posizione AGV

```
agvCenter = media pixel dei marker V* rilevati
[worldX, worldZ] = applyHomography(H, agvCenter)

mmPerPx = MARKER_CFG.qrPhysicalSizeMm / avg(pixel_size of terra markers)
gndMeanY = media coordinata Y pixel dei marker terra
worldY = (gndMeanY - agvCenter.Y) * mmPerPx

theta = atan2(V1.cy - V0.cy, V1.cx - V0.cx) in gradi
        (se V0 e V1 non disponibili, usa i primi 2 marker AGV rilevati)
```

### 4. Calcolo errore (differenziale)

```
dx = current.x - reference.x
dy = current.y - reference.y
dz = current.z - reference.z
etot = sqrt(dx² + dy² + dz²)
```

---

## Requisiti iPhone / camera

```js
// Configurazione camera per iPhone (ottimizzata per qualità)
const constraints = {
  video: {
    facingMode: { exact: 'environment' },  // camera posteriore
    width:  { ideal: 1920, min: 1280 },
    height: { ideal: 1080, min: 720 },
    focusMode: 'continuous',               // autofocus continuo
    whiteBalanceMode: 'continuous',
    exposureMode: 'continuous',
  },
  audio: false
};

// Fallback se 'exact' non disponibile (alcuni browser mobile)
const constraintsFallback = {
  video: { facingMode: 'environment', width: {ideal:1920}, height: {ideal:1080} },
  audio: false
};
```

- Richiedere permesso camera solo al click (non all'avvio) — iOS lo richiede così
- Mostrare messaggio esplicativo prima del `getUserMedia()` — iOS Safari è strict
- Gestire il caso in cui l'utente rifiuti la camera (fallback: upload file immagine)
- `<video>` deve avere attributi `autoplay playsinline muted` — senza `playsinline` su iOS non funziona

---

## Requisiti di sincronizzazione Firebase

### Invio dati (operator → Firebase)

```js
// Imposta riferimento (sovrascrive il precedente)
await db.ref(`sessions/${code}/meta/reference`).set(referenceObject);

// Aggiungi misura
await db.ref(`sessions/${code}/measurements`).push(measurementObject);
```

### Ricezione real-time (viewer ← Firebase)

```js
// Ascolta tutte le misure in real-time
db.ref(`sessions/${code}/measurements`).on('value', snapshot => {
  const data = snapshot.val();
  // Ricostruisci array da oggetto Firebase (le chiavi sono pushId)
  const rows = Object.values(data || {}).sort((a,b) => a.n - b.n);
  updateTable(rows);
});

// Ascolta il riferimento
db.ref(`sessions/${code}/meta/reference`).on('value', snap => {
  reference = snap.val();
  updateRefDisplay();
});
```

### Gestione offline

- Salvare sempre in `localStorage` come backup
- Se Firebase non raggiungibile → mostrare badge "Offline — dati salvati localmente"
- Al ritorno online → sincronizzare automaticamente i dati locali

---

## Export CSV

Header CSV:
```
sessione,operatore,n,x_mm,y_mm,z_mm,theta_deg,dx,dy,dz,etot_mm,marker_terra,marker_agv,timestamp
```

Riga riferimento:
```
Test_1,operatore1,REF,12.34,-5.67,320.1,0.2,0,0,0,0,4,4,2025-01-15T10:30:00
```

Riga misura:
```
Test_1,operatore2,1,12.41,-5.70,319.8,0.3,+0.07,-0.03,-0.30,0.31,4,4,10:31:05
```

---

## Stile visivo

- **Palette**: sfondo scuro (`#0d0f14`), card (`#141720`), testo primario (`#e2e2e2`), accento verde (`#3ddc84`), accento blu (`#90cdf4`), errore rosso (`#e05555`)
- **Font**: `system-ui` — nessun Google Fonts (caricamento lento su iPhone in fabbrica)
- **Touch targets**: tutti i pulsanti min 48×48px — linea guida iOS HIG
- **Pulsante principale "Scatta"**: almeno 64px di altezza, posizionato nella metà inferiore dello schermo (raggiungibile col pollice)
- **Niente animazioni pesanti**: `transition: opacity 0.15s` al massimo — iPhone in fabbrica spesso ha connessione debole
- **Testo errore/delta**: verde se |Δ| < 1mm, giallo se 1–3mm, rosso se > 3mm

---

## Struttura file da consegnare

```
agv-positioning/
├── index.html          ← UNICO FILE (tutto inline: HTML + CSS + JS)
└── README.md           ← istruzioni deploy e configurazione Firebase
```

---

## README.md da generare

Il README deve contenere:

1. **Prerequisiti**: account GitHub, account Firebase (gratuito)
2. **Step 1**: Creare progetto Firebase
   - Vai su https://console.firebase.google.com
   - "Aggiungi progetto" → nome a piacere → disabilita Google Analytics
   - "Realtime Database" → Crea database → modalità test → posizione europe-west1
   - "Impostazioni progetto" → "App web" → registra app → copia `firebaseConfig`
3. **Step 2**: Configurare le regole RTDB (incollare le regole JSON fornite sopra)
4. **Step 3**: Modificare `index.html` — incollare `firebaseConfig`
5. **Step 4**: Deploy su GitHub Pages
   - Crea repo pubblico su github.com
   - Carica `index.html`
   - Settings → Pages → Branch: main → Folder: / (root) → Save
   - Attendi 2 minuti → URL disponibile
6. **Come usare**: workflow passo-passo
7. **Stampa marker**: istruzioni fisiche
8. **Troubleshooting**: problemi comuni iOS Safari

---

## Test e validazione da fare

- [ ] Camera si avvia su iPhone Safari (iOS 15+)
- [ ] `playsinline` presente sul tag `<video>` — senza questo iOS non mostra il video
- [ ] Masking iterativo rileva almeno 4 QR in una singola foto
- [ ] Omografia produce coordinate ragionevoli con 3 e 4 punti terra
- [ ] Firebase sync visibile in < 2 secondi su viewer desktop
- [ ] CSV esportato contiene tutte le misure di tutti gli operatori
- [ ] App funziona offline (dati in localStorage) e si risincronizza online
- [ ] Pulsante "Scatta" raggiungibile col pollice su iPhone SE (schermo piccolo)
- [ ] Nessun errore in console su Safari (no API non supportate)

---

## Note per Claude Code

- **Non usare** `async/await` nei moduli ES6 top-level — Safari lo gestisce male nei file HTML inline
- **Non usare** `OffscreenCanvas` come OffscreenCanvas costruttore — usare invece `document.createElement('canvas')` per compatibilità iOS
- **Non usare** `navigator.permissions.query` per la camera — non supportato su iOS Safari
- **Usare** `firebase compat SDK` (v9 compat, non modular) — più semplice in file HTML singolo senza bundler
- Il file finale deve essere **un singolo `index.html`** — nessun file CSS separato, nessun JS separato
- Testare mentalmente ogni API contro **iOS Safari 15** come target minimo
- La funzione di omografia DLT deve gestire il caso degenere (< 3 punti terra) con un messaggio chiaro, non un crash JS

---

## Comandi Claude Code suggeriti

```bash
# Dopo aver creato index.html, testare localmente:
python3 -m http.server 8080
# Aprire http://localhost:8080 nel browser

# Deploy su GitHub Pages (da CLI con gh):
gh repo create agv-positioning --public
git init && git add . && git commit -m "init"
gh repo set-default
git push -u origin main
gh api repos/:owner/agv-positioning/pages -X POST -f source[branch]=main -f source[path]=/
```
