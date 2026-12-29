# 🥊 Brawlers Engine v0.1

**Created by [sciascillo](https://github.com/sciascillo)** · MIT License · Fork it and make it yours

> No textures. No assets. No build step. Just the fight.
> Niente texture. Niente asset. Nessuna compilazione. Solo il combattimento.

## ▶ [PROVALO ORA / TRY IT NOW](https://sciascillo.github.io/brawlers-engine/)

## 👀 [GUARDA LA DEMO / WATCH THE DEMO](https://sciascillo.github.io/brawlers-engine/) — premi «GUARDA LA DEMO» e due CPU combattono da sole · press "WATCH DEMO" and two CPUs fight on their own

## ❓ [COME FUNZIONA / HOW IT WORKS](#-english) — spiegazione, fork e come usarlo con Muse, in italiano e inglese · explanation, forking and how to use it with Muse, in English and Italian

---

## 🇬🇧 English

### What is this?

Brawlers Engine is a tiny 2D fighting-game engine that lives in **one single HTML file** (`index.html`). It was recreated from scratch as a clean "v0.1" of a fighting game, stripped of every texture, sprite, sound file and character, so that **anyone can fork it and build their own fighting game on top of it**.

The fighters are drawn with pure code (shapes and lines on a `<canvas>`), the sounds are synthesized live with WebAudio, and there are **zero external files**: open `index.html` in any browser and it just works — offline too.

Already included:

- Title screen, character select, rounds (best of 3), 60-second timer, K.O. and time-over
- **VS CPU** mode with a simple AI, and **2 players** on the same keyboard
- 3 generic fighters (Balanced / Fast / Heavy) with different speed, power, jump and health
- Walk, crouch, jump, punch, kick, crouch attacks, **block by holding back**, and a projectile **special move** that costs 25 energy
- Health bars, energy bars, hit sparks, damage numbers, pause, rematch, fullscreen

### Controls

| | Move | Jump | Crouch | Punch | Kick | Special |
|---|---|---|---|---|---|---|
| **Player 1** | A / D | W | S | F | G | H |
| **Player 2** | ← / → | ↑ | ↓ | , | . | / |

Hold **back** to block. **P** pause · **Q** character select · **R** rematch.

### How to make your own game (the fork way)

1. Click **Fork** at the top of this repository.
2. In your fork, open `index.html` and edit the **`CONFIG` block** at the top of the script: game title, stage colours, fighter names, colours and stats. That's already a new game.
3. Want real graphics? Replace the shape-drawing code in `drawFighter()` with your own sprites, and `drawStage()` with your background image.
4. Publish it free with **GitHub Pages**: in your fork go to *Settings → Pages → Deploy from a branch → `main` / root*. Your game will be live at `https://YOUR-USERNAME.github.io/brawlers-engine/`.

### How to build on it with Muse

This engine was designed to be grown **together with [Muse](https://muse.ai)**, Meta's personal AI agent. You don't need to know how to code: fork the repo, then ask your Muse to do the work. Example prompts you can copy:

> "Fork sciascillo/brawlers-engine, rename the game to *Neon Brawlers*, turn the three fighters into a robot, a ninja and a pirate with matching colours and stats, and publish it on my GitHub Pages."

> "In my brawlers-engine fork, add a fourth fighter who is slow but shoots a bigger projectile, add a double-jump, and make the CPU smarter on the last round."

> "Replace the shape fighters in my brawlers-engine fork with sprite images I give you, keep the same animations (idle, walk, punch, kick, block, hurt, K.O.), and verify the game still runs."

> "Add touch controls for phones to my brawlers-engine fork and a character-select screen with portraits."

Tips for working with Muse on this engine:

- **One change at a time.** Ask for one feature, play it, then ask for the next. Small steps keep the game working.
- **Describe the feeling, not the code.** "The heavy fighter should feel slow but scary" is a great prompt; Muse will translate it into numbers.
- **Send images.** Give Muse a drawing or photo of your character and ask it to turn it into a fighter.
- **Ask it to publish.** Muse can push to your fork and enable GitHub Pages, so every version is playable online and shareable with a link.
- **Keep the credits.** The MIT License requires you to keep the copyright notice and the license text (`LICENSE`) in all copies or substantial portions of the software. A visible line like *"Built on Brawlers Engine by sciascillo"* in your game is not required by the license, but it is appreciated.

### Project structure

```
brawlers-engine/
├── index.html   ← the whole engine: HTML + CSS + JS, no dependencies
├── README.md    ← this file
└── LICENSE      ← MIT
```

The code is commented in English and Italian, and the parts you are meant to change are marked with `✏️ EDIT HERE / MODIFICA QUI`.

---

## 🇮🇹 Italiano

### Cos'è?

Brawlers Engine è un minuscolo motore per picchiaduro 2D che vive in **un solo file HTML** (`index.html`). È stato ricreato da zero come una "v0.1" pulita di un gioco di combattimento, spogliato di ogni texture, sprite, file audio e personaggio, in modo che **chiunque possa farne un fork e costruirci sopra il proprio picchiaduro**.

I lottatori sono disegnati solo con codice (forme e linee su un `<canvas>`), i suoni sono sintetizzati dal vivo con WebAudio e non c'è **nessun file esterno**: apri `index.html` in qualsiasi browser e funziona — anche offline.

Già incluso:

- Schermata del titolo, selezione del personaggio, round (al meglio dei 3), timer di 60 secondi, K.O. e fine tempo
- Modalità **contro la CPU** con una semplice intelligenza artificiale, e **2 giocatori** sulla stessa tastiera
- 3 lottatori generici (Bilanciato / Veloce / Pesante) con velocità, potenza, salto e salute diversi
- Camminata, accovacciamento, salto, pugno, calcio, attacchi accovacciati, **parata tenendo premuto indietro** e **mossa speciale** a proiettile che costa 25 di energia
- Barre della salute e dell'energia, scintille sui colpi, numeri dei danni, pausa, rivincita, schermo intero

### Comandi

| | Muoviti | Salto | Accovacciato | Pugno | Calcio | Speciale |
|---|---|---|---|---|---|---|
| **Giocatore 1** | A / D | W | S | F | G | H |
| **Giocatore 2** | ← / → | ↑ | ↓ | , | . | / |

Tieni premuto **indietro** per parare. **P** pausa · **Q** selezione personaggio · **R** rivincita.

### Come creare il tuo gioco (la via del fork)

1. Clicca **Fork** in alto in questa repository.
2. Nel tuo fork, apri `index.html` e modifica il **blocco `CONFIG`** in cima allo script: titolo del gioco, colori dello stage, nomi, colori e statistiche dei lottatori. È già un gioco nuovo.
3. Vuoi una grafica vera? Sostituisci il codice che disegna le forme in `drawFighter()` con i tuoi sprite, e `drawStage()` con la tua immagine di sfondo.
4. Pubblicalo gratis con **GitHub Pages**: nel tuo fork vai su *Settings → Pages → Deploy from a branch → `main` / root*. Il tuo gioco sarà online su `https://TUO-USERNAME.github.io/brawlers-engine/`.

### Come farlo crescere con Muse

Questo motore è pensato per crescere **insieme a [Muse](https://muse.ai)**, l'agente AI personale di Meta. Non serve saper programmare: fai il fork della repo, poi chiedi al tuo Muse di fare il lavoro. Esempi di richieste da copiare:

> "Fai un fork di sciascillo/brawlers-engine, rinomina il gioco *Neon Brawlers*, trasforma i tre lottatori in un robot, un ninja e un pirata con colori e statistiche in tema, e pubblicalo sulle mie GitHub Pages."

> "Nel mio fork di brawlers-engine, aggiungi un quarto lottatore lento ma con un proiettile più grande, aggiungi il doppio salto e rendi la CPU più furba all'ultimo round."

> "Sostituisci i lottatori a forme nel mio fork di brawlers-engine con le immagini sprite che ti do io, mantieni le stesse animazioni (fermo, camminata, pugno, calcio, parata, colpito, K.O.) e verifica che il gioco funzioni ancora."

> "Aggiungi al mio fork di brawlers-engine i comandi touch per il telefono e una schermata di selezione personaggio con i ritratti."

Consigli per lavorare con Muse su questo motore:

- **Una modifica alla volta.** Chiedi una cosa, giocala, poi chiedi la successiva. I piccoli passi mantengono il gioco funzionante.
- **Descrivi la sensazione, non il codice.** "Il lottatore pesante deve sembrare lento ma spaventoso" è un'ottima richiesta; Muse la tradurrà in numeri.
- **Manda immagini.** Dai a Muse un disegno o una foto del tuo personaggio e chiedigli di trasformarlo in un lottatore.
- **Chiedigli di pubblicare.** Muse può caricare sul tuo fork e attivare GitHub Pages, così ogni versione è giocabile online e condivisibile con un link.
- **Mantieni i crediti.** La licenza MIT richiede di mantenere l'avviso di copyright e il testo della licenza (`LICENSE`) in tutte le copie o parti sostanziali del software. Una riga visibile tipo *"Costruito su Brawlers Engine di sciascillo"* nel tuo gioco non è richiesta dalla licenza, ma è apprezzata.

### Struttura del progetto

```
brawlers-engine/
├── index.html   ← tutto il motore: HTML + CSS + JS, nessuna dipendenza
├── README.md    ← questo file
└── LICENSE      ← MIT
```

Il codice è commentato in inglese e italiano, e le parti da modificare sono marcate con `✏️ EDIT HERE / MODIFICA QUI`.

---

## Credits / Crediti

**Brawlers Engine** was created by **[sciascillo](https://github.com/sciascillo)** and released for everyone under the MIT License.
**Brawlers Engine** è stato creato da **[sciascillo](https://github.com/sciascillo)** e rilasciato per tutti con licenza MIT.

Fork it, make your own fighting game, and show the world. 🥊
Fai un fork, crea il tuo picchiaduro e mostralo al mondo. 🥊

---

## Legal notes / Note legali

**EN —** Brawlers Engine is an independent open-source project by sciascillo. It is not affiliated with, sponsored by, or endorsed by Meta. Muse and any other third-party names mentioned in this document belong to their respective owners and are mentioned only to describe how this engine can be used. The engine contains no third-party textures, sprites, characters, music, or sound files. If you add your own images, sprites, music, or other content to your fork, you are responsible for holding the rights to use and distribute that content. The software is provided "as is", without warranty of any kind, under the MIT License (see `LICENSE`).

**IT —** Brawlers Engine è un progetto open source indipendente di sciascillo. Non è affiliato a Meta, né sponsorizzato o approvato da Meta. Muse e ogni altro nome di terzi citato in questo documento appartengono ai rispettivi proprietari e sono citati solo per descrivere come questo motore può essere usato. Il motore non contiene texture, sprite, personaggi, musiche o file audio di terzi. Se aggiungi al tuo fork immagini, sprite, musiche o altri contenuti tuoi, sei responsabile di detenere i diritti per usarli e distribuirli. Il software è fornito "così com'è", senza garanzie di alcun tipo, con licenza MIT (vedi `LICENSE`).
