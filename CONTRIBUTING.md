# Come contribuire / Contributing Guide

Grazie per voler migliorare AdventureBook! Questo documento spiega come partecipare al progetto.

---

## Per chi inizia / Getting started

1. **Fai un fork** del repository su GitHub
2. **Clona** il tuo fork in locale: `git clone https://github.com/tuousername/adventurebook`
3. **Crea un branch** per le tue modifiche: `git checkout -b mia-modifica`
4. **Fai le tue modifiche**, poi aggiungi e committa: `git add . && git commit -m "Descrizione chiara"`
5. **Apri una Pull Request** verso il branch `main` del repository originale

---

## Tipi di contributo / What you can contribute

### 🗺️ Aggiungere un esempio di viaggio

Il modo più semplice per contribuire. Se hai usato AdventureBook per un viaggio:

1. Copia `template/index.html` in `examples/nome-viaggio-anno/index.html`
2. Compila il file con i dati reali del tuo viaggio
3. Aggiungi la tua riga nella tabella Examples del `README.md`
4. Apri una Pull Request

Prima di pubblicare, assicurati di avere il consenso dei partecipanti a condividere i dati (itinerari, costi generici vanno bene; nomi completi e dati personali no).

### 🐛 Segnalare un bug

Usa le **GitHub Issues**. Descrivi:
- Cosa stavi cercando di fare
- Cosa è successo invece
- Browser e dispositivo (es. "Safari su iPhone 14")

### 💡 Proporre una funzionalità

Apri una Issue con il tag `enhancement`. Descrivi il caso d'uso: chi userebbe questa funzione e perché aiuta i coordinatori di gruppo.

### 📝 Migliorare la documentazione

Errori nel README, traduzioni, esempi migliori: tutto è benvenuto. Apri una Pull Request direttamente.

---

## Linee guida / Guidelines

**File unico.** Il template deve rimanere un file HTML singolo, senza dipendenze esterne. Nessuna libreria JS, nessun framework CSS. Chi riceve il link deve poter aprire l'app senza connessione.

**Mobile first.** Ogni modifica va testata su schermo mobile (375px di larghezza). Le schermate desktop sono un bonus, non la priorità.

**Commenti chiari.** Se modifichi il template, mantieni i commenti `<!-- ✏️ MODIFICA: -->` esistenti e aggiungine di nuovi dove necessario. Il template serve a persone che non sono sviluppatori.

**Dati dei partecipanti.** Negli esempi non inserire mai nomi completi, numeri di telefono, email o altri dati personali dei partecipanti al viaggio.

**Lingua.** Il codice e i commenti tecnici vanno in inglese o italiano (l'italiano va benissimo). I contenuti degli esempi seguono la lingua del viaggio.

---

## Struttura del progetto / Project structure

```
adventurebook/
├── template/
│   └── index.html        Template principale da modificare
├── examples/
│   └── brasile-2026/
│       └── index.html    Esempio funzionante (non modificare)
├── README.md
├── CONTRIBUTING.md       Questo file
└── LICENSE
```

---

## Domande? / Questions?

Apri una Issue su GitHub, risponderemo il prima possibile.

---

*Grazie per contribuire a rendere i viaggi di gruppo più belli!*
