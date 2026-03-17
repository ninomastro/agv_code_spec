# Guida stampa marker QR — AGV Positioning

## Sito consigliato: goqr.me

**URL**: https://goqr.me  
Gratuito, nessuna registrazione, alta qualità, scarica in PNG/SVG.

---

## I 8 QR da generare

Generali uno alla volta su **goqr.me** con questi parametri:

| ID marker | Contenuto QR (testo esatto) | Foglio | Posizione fisica |
|---|---|---|---|
| **T0** | `T0` | Terra (A3) | Angolo basso-sinistra |
| **T1** | `T1` | Terra (A3) | Angolo basso-destra |
| **T2** | `T2` | Terra (A3) | Angolo alto-sinistra |
| **T3** | `T3` | Terra (A3) | Angolo alto-destra |
| **V0** | `V0` | AGV (A4) | Angolo basso-sinistra |
| **V1** | `V1` | AGV (A4) | Angolo basso-destra |
| **V2** | `V2` | AGV (A4) | Angolo alto-sinistra |
| **V3** | `V3` | AGV (A4) | Angolo alto-destra |

---

## Istruzioni su goqr.me

1. Vai su **https://goqr.me**
2. Nel campo "Content" scrivi esattamente il testo (es. `T0`)
3. **Dimensione**: imposta 500×500 pixel o superiore
4. **Margine (quiet zone)**: lascia il default (4 moduli)
5. Clicca **Download** → scegli **PNG**
6. Ripeti per tutti e 8 gli ID

> **Alternativa**: https://www.qrcode-monkey.com — stessa procedura, permette di scegliere il colore (usa nero su bianco).

---

## Foglio 1 — TERRA

**Stampa su: A3 (420×297 mm) in orizzontale**

```
Layout fisico sul pavimento (vista dall'alto):

  [T2] ←——————— 400 mm ———————→ [T3]
    ↑                                ↑
   200                             200
   mm                               mm
    ↓                                ↓
  [T0] ←——————— 400 mm ———————→ [T1]
         ↑
     (direzione arrivo AGV)
```

**Dimensione ogni QR stampato: 60×60 mm** (o più grande se spazio lo permette)

**Come assemblare il foglio A3**:
1. Su Word/LibreOffice imposta pagina A3 orizzontale
2. Inserisci i 4 QR agli angoli lasciando i margini indicati
3. Aggiungi etichette di testo sotto ogni QR (T0, T1, T2, T3)
4. Stampa in bianco e nero, qualità alta
5. **Plastificare** — protegge da sporco e usura
6. Incolla a pavimento con nastro biadesivo resistente o silicone

---

## Foglio 2 — AGV (fianco veicolo)

**Stampa su: A4 (210×297 mm) in verticale**

```
Layout fisico sul pannello AGV:

  [V2] ←——— 200 mm ———→ [V3]
    ↑                       ↑
   200                     200
   mm                       mm
    ↓                       ↓
  [V0] ←——— 200 mm ———→ [V1]
```

**Dimensione ogni QR stampato: 50×50 mm**

**Come assemblare il foglio A4**:
1. Su Word/LibreOffice imposta pagina A4 verticale
2. Inserisci i 4 QR agli angoli con le distanze indicate
3. Aggiungi etichette V0, V1, V2, V3
4. **Plastificare**
5. Fissare sul fianco AGV con biadesivo industriale

---

## Controllo qualità prima di usare

Testa ogni QR con la fotocamera dell'iPhone prima di incollare:
- Apri la app **Fotocamera** nativa di iPhone
- Punta sul QR — deve apparire una notifica di rilevamento
- Se non rileva: il QR è troppo piccolo o la stampa è sfocata — ristampare

---

## Errori comuni da evitare

- ❌ Non usare QR a colori (nero su bianco funziona sempre meglio)
- ❌ Non plastificare con pellicola lucida in ambienti con luce forte (riflessi)
- ❌ Non incollare il foglio terra su superfici riflettenti (usare carta opaca)
- ✅ Plastificare con finitura opaca
- ✅ Se l'ambiente ha luce variabile: aggiungere illuminazione LED bianca fissa sui fogli
