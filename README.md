# AdventureBook 🌍

**Un'app mobile per i viaggi di gruppo - niente più PDF, niente più stampe.**

AdventureBook trasforma il classico file Word dell'itinerario in una web app mobile interattiva che ogni partecipante può aprire dal telefono. Nessuna installazione, nessun account, funziona offline.

---

## Cos'è / What is it

> **IT** — Un template HTML a file singolo per coordinatori di viaggi di gruppo. Sostituisce il documento Word stampato con un'app mobile-first elegante, con itinerario giornaliero, voli, budget, checklist bagagli e info pratiche.
>
> **EN** — A single-file HTML template for group travel coordinators. Replaces the printed Word document with a mobile-first app featuring day-by-day itinerary, flights, budget breakdown, packing checklist, and practical info.

---

## Demo live

👉 **[Vedi l'esempio Brasile 2026](https://mattiadellera.github.io/adventurebook/examples/brasile-2026/)**

---

## Come funziona / How it works

```
Coordinatore                     Partecipanti
────────────                     ────────────
1. Copia template/index.html     
2. Modifica i dati del viaggio   
3. Carica su GitHub Pages    ──► Aprono il link dal telefono 📱
4. Condividi il link             Tutto offline, sempre aggiornato
```

---

## Inizia in 5 minuti / Quick start

### 1. Fai il fork del repository

Clicca **Fork** in alto a destra su GitHub. Avrai una copia del progetto nel tuo account.

### 2. Copia il template

Nella cartella `/template/` c'è il file `index.html`. Aprilo e modificalo con i dati del tuo viaggio. Il file è ricco di commenti che ti guidano sezione per sezione.

```
adventurebook/
├── template/
│   └── index.html        ← Parti da qui
├── examples/
│   └── brasile-2026/
│       └── index.html    ← Esempio completo funzionante
├── README.md
└── LICENSE
```

### 3. Cosa modificare

Tutto quello che devi cambiare è marcato nel file con commenti come questo:

```html
<!-- ✏️ MODIFICA: Nome del viaggio -->
<h1>🌍 Il tuo viaggio 2026</h1>
```

Le sezioni principali da personalizzare:
- **Hero** — Nome viaggio, date, persone, coordinatore
- **Riquadri sommario** — Giorni, tappe, voli, persone, hotel
- **Giornate** — Una card per ogni giorno, con attività, costi, hotel
- **Voli** — Dettaglio di ogni volo con orari e numeri
- **Budget** — Hotel, transfer, escursioni con importi
- **Info pratiche** — Documenti, corrente, sicurezza, telefono
- **Checklist bagagli** — Personalizzabile per destinazione

### 4. Pubblica con GitHub Pages

1. Vai su **Settings** del tuo repository
2. Sezione **Pages** → Source: `Deploy from a branch`
3. Branch: `main` → Folder: `/ (root)`
4. Salva. Dopo ~2 minuti il link è attivo.

Il link sarà: `https://mattiadellera.github.io/adventurebook/`

### 5. Condividi con il gruppo

Copia il link e mandalo via WhatsApp, email, o salvalo come QR code. I partecipanti aprono Safari o Chrome, il gioco è fatto.

**Tip:** Su iPhone si può aggiungere alla home screen come app.

---

## Funzionalità / Features

| Funzione | Descrizione |
|----------|-------------|
| 📅 Itinerario giornaliero | Card collassabili per ogni giorno del viaggio |
| ✈️ Sezione voli | Tutti i voli con orari, scali e avvisi |
| 💰 Budget dettagliato | Hotel, transfer, escursioni con subtotali |
| 🗺️ Filtri per destinazione | Filtra le giornate per tappa o per giorni di volo |
| 🎒 Checklist bagagli | Lista interattiva con checkbox persistenti |
| ℹ️ Info pratiche | Documenti, corrente, sicurezza, SIM, consigli |
| 📱 Mobile-first | Ottimizzato per iPhone e Android |
| 🔌 Offline | Funziona senza connessione dopo il primo caricamento |
| 🎨 Personalizzabile | Colori, icone e struttura facilmente modificabili |

---

## Struttura del file template

Il template è un **file HTML unico** — nessuna dipendenza esterna, nessun framework, nessun server necessario.

```
index.html
├── <style>        CSS completo con variabili colore personalizzabili
├── <body>
│   ├── .hero      Intestazione con nome viaggio e info generali
│   ├── #s-itinerario   Giornate + filtri per destinazione
│   ├── #s-voli         Lista completa voli
│   ├── #s-escursioni   Budget per categoria
│   ├── #s-info         Info pratiche
│   └── #s-bagagli      Checklist interattiva
└── <script>       Navigazione, filtri, toggle cards
```

---

## Personalizzare i colori / Theming

Modifica le variabili CSS all'inizio del file per adattare i colori alla destinazione:

```css
:root {
  --bg: #f0f2f7;        /* sfondo pagina */
  --card: #ffffff;       /* sfondo card */
  --accent: #003580;     /* colore principale (blu) */
  --rio: #1e8a4a;        /* colore tappa 1 */
  --iguazu: #1a7fa8;     /* colore tappa 2 */
  --salvador: #c47020;   /* colore tappa 3 */
  --lencos: #a85520;     /* colore tappa 4 */
}
```

Il nav e l'header usano colori separati che puoi modificare direttamente nel CSS `.hero` e `.bottom-nav`.

---

## Esempi / Examples

| Viaggio | Link | Anno |
|---------|------|------|
| 🇧🇷 Brasile Sud Est + Lençóis | [Apri](examples/brasile-2026/) | 2026 |
| *(il tuo viaggio qui)* | | |

Hai usato AdventureBook per il tuo viaggio? Apri una Pull Request per aggiungere il tuo esempio!

---

## Contribuire / Contributing

AdventureBook è open source e benvenuto a chiunque voglia migliorarlo. Leggi [CONTRIBUTING.md](CONTRIBUTING.md) per come partecipare.

Idee per contribuire:
- Aggiungere nuovi esempi di viaggio
- Migliorare la documentazione
- Creare varianti del template (tema scuro, lingua inglese)
- Aggiungere funzionalità (condivisione contatti, mappa, countdown)

---

## Licenza / License

MIT License — libero di usare, modificare e distribuire, anche per uso commerciale. Vedi [LICENSE](LICENSE).

---

## Crediti / Credits

Progetto nato da un'idea di **Mattia Dell'Era** e **Elisabetta Poli** per il gruppo Brasile 2026 di [Avventure nel Mondo](https://www.viaggiavventurenelmondo.it/).

Costruito con HTML, CSS e JavaScript vanilla. Nessuna libreria esterna.

---

*Fatto con ❤️ per i viaggiatori di gruppo di tutto il mondo*
