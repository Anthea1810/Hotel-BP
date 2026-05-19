# 🏨 Hotel Business Plan — ITS Academy
## Guida alla pubblicazione su GitHub Pages per 5 gruppi

---

## ✅ Cosa puoi fare con questo file HTML

Il file `HotelBusinessPlan_ITS_v3.html` è **già pronto per essere pubblicato su GitHub Pages** — non serve modificare nulla. Ogni gruppo lavora sul proprio browser, salva la bozza come file JSON, e può ricaricarla in qualsiasi momento.

---

## 🚀 OPZIONE A — GitHub Pages (CONSIGLIATA)

### Perché GitHub Pages?
- URL pubblico e permanente (es. `https://tuonome.github.io/hotel-bp/`)
- Chiunque può aprirlo dal browser, su qualsiasi device
- Gratuito, nessuna scadenza
- I dati di ogni gruppo rimangono **sul browser del gruppo** (localStorage)

### Passo 1 — Crea un account GitHub (se non ce l'hai)
Vai su [github.com](https://github.com) → Sign up → account gratuito.

### Passo 2 — Crea un nuovo repository

1. Clicca **"New repository"** (pulsante verde in alto a destra)
2. **Repository name**: `hotel-bp` (tutto minuscolo, senza spazi)
3. Spunta **"Public"** ← obbligatorio per GitHub Pages gratuito
4. Spunta **"Add a README file"**
5. Clicca **"Create repository"**

### Passo 3 — Carica il file HTML

1. Nel repository appena creato, clicca **"Add file"** → **"Upload files"**
2. Trascina il file `HotelBusinessPlan_ITS_v3.html` nella finestra
3. **IMPORTANTE**: rinomina il file in `index.html` prima di caricarlo  
   *(o caricalo come `HotelBusinessPlan_ITS_v3.html` e poi vedi il Passo 5)*
4. Scrivi un messaggio nel campo "Commit changes": `Carica pagina esercitazione`
5. Clicca **"Commit changes"**

### Passo 4 — Attiva GitHub Pages

1. Vai su **Settings** (tab in alto nel repository)
2. Nel menu laterale sinistro, clicca **"Pages"**
3. Sotto **"Source"**, seleziona **"Deploy from a branch"**
4. Branch: **"main"**, cartella: **"/ (root)"**
5. Clicca **"Save"**

### Passo 5 — Ottieni il link pubblico

Dopo 1-2 minuti, torna su **Settings → Pages** e troverai:

```
Your site is published at: https://TUONOME.github.io/hotel-bp/
```

Se hai caricato il file con il nome originale (non `index.html`), il link sarà:
```
https://TUONOME.github.io/hotel-bp/HotelBusinessPlan_ITS_v3.html
```

### Passo 6 — Condividi il link con i 5 gruppi

Manda questo link a tutti i gruppi. Ogni studente lo apre nel proprio browser.

---

## 💾 Come lavorano i 5 gruppi

### Selezione del gruppo
In alto a sinistra nella toolbar c'è il **selettore "Gruppo"** (1–5).  
Ogni gruppo seleziona il proprio numero prima di iniziare.

### Salvataggio del lavoro
Il file usa **localStorage del browser** → i dati sono salvati automaticamente  
sul computer di chi sta lavorando, NON sul server.

**Workflow consigliato per ogni gruppo:**
1. Aprire il link → selezionare il proprio numero gruppo
2. Lavorare normalmente (autosave attivo)
3. Al termine: cliccare **"💾 Salva Bozza"** → scarica un file `.json`
4. Conservare il file `.json` come backup
5. Per riprendere: **"📂 Carica Bozza"** → selezionare il file `.json`

---

## 📁 OPZIONE B — Google Drive (più semplice, meno flessibile)

### Procedura

1. Carica `HotelBusinessPlan_ITS_v3.html` su Google Drive
2. Clicca destro sul file → **"Condividi"** → **"Chiunque abbia il link"**
3. Copia il link di condivisione

### ⚠️ ATTENZIONE — Problema con Google Drive

Google Drive **non esegue HTML come pagina web**: mostra il codice sorgente, non la pagina interattiva.

**Soluzione**: gli studenti devono:
1. Cliccare sul file in Drive → **Download**
2. Aprire il file scaricato nel browser (doppio click)
3. Lavorare in locale

**Svantaggio**: ogni studente lavora su una copia locale separata. Non c'è un URL condiviso.

---

## 🔄 Confronto rapido

| Caratteristica | GitHub Pages | Google Drive |
|---|---|---|
| URL pubblico permanente | ✅ Sì | ❌ No |
| Apri direttamente nel browser | ✅ Sì | ❌ Scarica prima |
| Gratuito | ✅ Sì | ✅ Sì |
| Setup necessario | ~10 minuti | ~2 minuti |
| Funziona su mobile | ✅ Sì | ⚠️ Solo dopo download |
| Dati condivisi tra gruppi in tempo reale | ❌ No* | ❌ No |

*I dati rimangono locali in entrambi i casi. La condivisione avviene tramite file JSON.

---

## 🗂️ Struttura file di questo repository

```
hotel-bp/
├── index.html          ← il file dell'esercitazione (rinominato)
└── README.md           ← questa guida
```

---

## ❓ FAQ

**Posso aggiornare il file HTML dopo la pubblicazione?**  
Sì — carica la nuova versione su GitHub con lo stesso nome. GitHub Pages si aggiorna in ~1 minuto.

**I dati dei gruppi si mescolano?**  
No — ogni gruppo usa il proprio browser/computer. Il selettore Gruppo 1–5 è per distinguere i dati sulla stessa macchina (es. se un docente vuole vedere tutti i lavori dallo stesso PC).

**Posso usare GitHub Pages con un account universitario/scolastico?**  
Sì, se l'account è public. Alcuni account organizzativi richiedono GitHub Pro per Pages su repo private.

**Gli studenti devono creare un account GitHub?**  
No — solo chi pubblica ha bisogno dell'account. Gli studenti aprono solo il link.
