# Salvadanaio: note di progetto

> Promemoria per riprendere il lavoro in una nuova chat.
> Aggiornato al 30 novembre 2026, versione **2.4** (formato dati `DATA_V = 3`).

- App: https://fabriziodavi80.github.io/salvadanaio/
- Guida rapida da condividere: https://fabriziodavi80.github.io/salvadanaio/guida.html
- Repository: `fabriziodavi80/salvadanaio` (pubblico, GitHub Pages su `main` / root)

---

## 1. Stato attuale dell'app

### Cos'è
Web app installabile (PWA) per gestire la liquidità personale: **conto corrente + contanti**, entrate, spese, obiettivo di risparmio mensile con avanzamento settimanale. Si installa da Chrome Android con "Aggiungi a schermata Home". La usano **4 persone diverse**, ognuna sul proprio telefono e con i propri dati, tutte dallo stesso link.

### File del repository
| File | Contenuto |
|---|---|
| `index.html` | **Tutta l'app** in un unico file: HTML, CSS e JavaScript, senza librerie né build (~1.700 righe) |
| `sw.js` | Service worker: funzionamento offline, strategia *network-first*, cache `salvadanaio-vN` |
| `manifest.json` | Manifest PWA (nome, icone, colori) |
| `guida.html` | Guida rapida pubblica: installazione, primo avvio, 3 regole d'oro, privacy |
| `icon-192/512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Icone app: porcellino oro con moneta €, sfondo blu notte |
| `logo-white.png` | Logo con sfondo bianco, usato nell'intestazione dell'app |
| `README.md`, `NOTE.md` | Descrizione e queste note |

### Funzioni presenti
- **Primo avvio**: saldo conto, contanti, stipendio netto, giorno di accredito (crea un ricorrente), obiettivo di risparmio. In Home compare l'invito a leggere la guida.
- **Movimenti**: Uscita / Entrata / **Prelevamento** (conto → contanti, con opzione inversa *Versamento*). Data, nota, categoria. Tutti modificabili ed eliminabili.
- **Home** (sezioni attivabili da Impostazioni → *Sezioni della Home*):
  - liquidità totale, conto e contanti (tocco = *allinea*), riga Accantonati / Obiettivi / Liberi;
  - spese rapide (un tocco + ANNULLA per 5 secondi);
  - chiusura del mese precedente (dal 1° al 15), con spostamento dell'extra in un obiettivo;
  - budget della settimana, con l'elenco di tutte le settimane del mese;
  - obiettivo del mese: budget, spese, barra con indicatore del giorno, previsione di risparmio;
  - accantonamenti, obiettivi, *Da ricevere* (anticipi), ultimi movimenti;
  - avvisi: backup oltre 30 giorni, verifica saldi, nuova versione disponibile.
- **Movimenti**: navigazione per mese, filtro conto/contanti, totali; **ricerca** in tutti i mesi per note, categoria, persona, importo e tipo.
- **Analisi**:
  - *Mese*: spese per categoria, confronto con la media degli ultimi 3 mesi, grafico del risparmio degli ultimi 12 mesi;
  - *Anno*: totali sui mesi conclusi, tabella mese per mese, categorie, **spese sanitarie** (categoria `salute`) con export CSV.
- **Impostazioni**:
  - piano mensile: stipendio, obiettivo standard, obiettivo diverso per singolo mese (per 13ª e 14ª);
  - ricorrenti, categorie personalizzabili, saldi e allineamento, intervallo del promemoria di verifica (7/14/30 giorni/mai);
  - sezioni della Home, *Come funziona* (10 argomenti), *Invita qualcuno* (condivide `guida.html`);
  - backup JSON, ripristino, export CSV, cancella tutto.
- **Carta di credito** (dalla 2.4, da attivare in Impostazioni): terzo portafoglio `carta` con saldo negativo = debito. Spese con "Pagato con: 💳 Carta"; *Pago la carta* = movimento `tr` conto → carta (non è spesa); pulsante "Paga carta" in Home; allineamento del debito; se allineando il conto manca una cifra e c'è debito sulla carta, l'app propone "È un pagamento della carta" (per gli addebiti automatici dimenticati). Liquidità netta = conto + contanti − debito carta.
- **Verifica** (dalla 2.4): spunta ✓ (`t.ok`) sui movimenti di conto e carta; Movimenti → "Da verificare". "È corretto" nell'allineamento spunta i movimenti di quel portafoglio fino a oggi. La migrazione a `DATA_V 3` spunta in automatico quelli già coperti dall'ultimo allineamento.
- **Generali**: occhio per nascondere gli importi (scelta ricordata), tasto *indietro* di Android gestito (chiude la finestra, poi torna alla Home), importi sempre con il punto delle migliaia, selettore del mese fatto dall'app.

### Modello dati
Tutto in `localStorage['salvadanaio.v1']` come JSON (`S`). La scelta dell'occhio è in `salvadanaio.hide`.

```
S = {
  v: 2, setup: 'YYYY-MM-DD',
  wallets: { conto:{init}, contanti:{init} },
  settings: { salary, goal, alignDays, home:{quick:false,…} },
  goalOv: { 'YYYY-MM': obiettivo },        // obiettivo personalizzato per mese
  tx: [ { id, date, type, amount, wallet, cat, note, ts,
          to?,                 // solo 'tr': portafoglio di arrivo
          rec?, recM?,         // generato da ricorrente
          fund?,               // id di un accantonamento o obiettivo che copre la spesa
          lent?:[{id,who,amount,forgiven?}],   // anticipi per altri (solo 'out')
          loan?, who?,         // solo 'rep': rimborso di un anticipo
          quick? } ],
  // type: 'out' | 'in' | 'tr' (prelevamento/versamento) | 'adj' (rettifica) | 'rep' (rimborso ricevuto)
  recurring: [ {id,type,name,amount,wallet,cat,day,active,start,skip[]} ],
  funds: [ {id,name,amount,every(mesi),due:'YYYY-MM',init,cat,start:'YYYY-MM'} ],   // accantonamenti
  goals: [ {id,name,target,deadline,moves:[{id,date,amount,ts,init?}]} ],          // obiettivi
  quick: [ {id,type:'out'|'tr',name,amount,wallet,cat} ],
  cats: { out:[{id,name,e,hidden?}], in:[…] },
  lastAlign: {conto, contanti}, lastBackup, closedSeen: {'YYYY-MM': true|{…}}, tipsSeen
}
```
`migrate()` aggiunge i campi mancanti ai dati vecchi. Viene eseguita all'avvio e al ripristino di un backup.

### Logica di calcolo (funzioni principali in `index.html`)
- `balance(w)`: saldo iniziale + entrate − uscite ± prelevamenti ± rettifiche + rimborsi ricevuti.
- `spendOf(t)`: per le uscite conta solo la **parte propria**, cioè l'importo meno gli anticipi non condonati; le rettifiche negative contano come spesa.
- `effSpend(t)`: `spendOf` meno la parte **coperta** da un accantonamento o obiettivo.
- `engine()`: calcolo in cache, invalidata da `REV`, che `save()` incrementa. Produce:
  - **accantonamenti**: quota del mese = (importo − già da parte) / mesi mancanti alla scadenza; il pagamento collegato è coperto fino al saldo, l'eccedenza conta come spesa; dopo il pagamento si passa alla scadenza successiva;
  - **obiettivi**: `dep` = versamenti netti, che misurano l'avanzamento; `bal` = disponibile, cioè `dep` meno le spese coperte; quota mensile = (target − dep a inizio mese) / mesi mancanti;
  - `repaid`: rimborsi ricevuti per ciascun anticipo.
- `flows(m)`: entrate, spese effettive + quote degli accantonamenti del mese.
- `plan(m)`:
  - budget = max(stipendio previsto, entrate registrate) − obiettivo;
  - spese fisse = ricorrenti + quote, escluse dal budget settimanale;
  - budget della settimana = budget variabile residuo ripartito sui giorni rimasti;
  - previsione di risparmio = entrate − quote − fisse − (rettifiche + spese con data futura, contate una volta) − altre spese variabili già avvenute / frazione del mese trascorsa (dalla 2.3.1).
- Stato della settimana: verde se la spesa è ≤ ritmo + 5%, giallo sopra, rosso oltre il budget.

### Prestazioni (test dell'8 ottobre)
3 anni di dati (3.368 movimenti, 450 KB) con il processore rallentato 4 volte: tutte le schermate si aprono in meno di 50 ms. Il limite di spazio del browser (circa 5 MB) basta per decenni.

---

## 2. Decisioni e vincoli

### Tecniche
- **PWA, non app nativa né Java**: niente Android Studio o APK, aggiornamenti immediati per tutti.
- **Un solo file `index.html`**, JavaScript puro senza librerie esterne né CDN: funziona offline ed è facile da modificare.
- **Dati solo in locale (`localStorage`)**: nessun server, nessun account, nessun dato su GitHub. Il repository pubblico contiene solo il codice.
- **4 utenti indipendenti**: stesso link, dati separati per telefono. Ogni modifica arriva a tutti, quindi:
  - **mai rompere la compatibilità dei dati**: i nuovi campi vanno sempre gestiti in `migrate()`, e `DATA_V` va incrementato se cambia la struttura;
  - le preferenze personali vanno nelle Impostazioni, non scritte nel codice.
- Telefono principale: **vivo X300 Ultra** con Chrome Android. Il selettore di mese di sistema (`<input type="month">`) non si apriva in modo affidabile ed è stato sostituito da `monthPicker()`.
- Formattazione degli importi con funzioni proprie (`numIt`, `eur`): `Intl` in italiano non mette il punto delle migliaia sotto 10.000.
- Nessuna notifica e nessun backup automatico: richiederebbero un server, escluso per scelta di privacy.

### Di prodotto
- Requisito principale: **semplice e immediata**, da usare davvero tutti i giorni. Meglio poche funzioni chiare che tante.
- Stile "finanziario" e professionale: blu notte `#0A1628`, oro `#D4AF37` / `#F0D27A`, verde `#3DBE8B`, rosso `#E5646E`; titoli in Georgia.
- Mese = **mese di calendario** (dal 1°), non dal giorno dello stipendio. Stipendio abbastanza fisso, tranne 13ª e 14ª (gestite con l'obiettivo del singolo mese).
- Carta di credito (revolving, pagata a mano e con addebito automatico circa ogni 15 giorni): dalla 2.4 ha un portafoglio separato, perché registrarla come "Conto / carta" creava confusione nelle quadrature, soprattutto con le spese pagate anche per altri.
- Il **prelevamento non è una spesa**; le **rettifiche negative sono spese** non registrate; i **rimborsi ricevuti non sono entrate**.
- Totali annuali solo sui mesi conclusi: il mese in corso gonfierebbe il risparmio.
- Lingua: tutta l'interfaccia è in italiano.

### Procedura di modifica (per chi lavora sul codice)
1. Modificare `index.html`, aggiornare `APP_VERSION` e incrementare `CACHE` in `sw.js` (`salvadanaio-vN`): è quello che fa comparire agli utenti l'avviso "nuova versione".
2. Controllare la sintassi: estrarre lo `<script>` ed eseguire `new Function(js)` con Node.
3. Provare con Playwright su viewport 412×915 (mobile): fare i calcoli su dati di prova, fissare la data con `page.clock.set_fixed_time` per chiusura del mese e confronti, ripetere i test delle funzioni esistenti e guardare gli screenshot.
4. Commit su `main` e push: GitHub Pages pubblica da solo in 1-2 minuti.

---

## 3. Prossimi passi

### Subito
- **Usare l'app per almeno un mese intero** (ottobre 2026) senza aggiungere funzioni: verificare la chiusura di ottobre a inizio novembre e il confronto con la media.
- Annotare durante l'uso quello che fa perdere tempo o non torna con i conti reali.
- Fare il primo **backup** (Impostazioni → Esegui backup) e mandare la guida agli altri 3 utenti (Impostazioni → Invita qualcuno).

### Possibili sviluppi, solo se serviranno davvero
1. **Importare l'estratto conto** (CSV/Excel della banca), con riconoscimento dei doppioni e categorie ricordate per esercente. È lo sviluppo più utile per ridurre l'inserimento manuale. **Serve prima un file di esempio** della banca dell'utente, anche con gli importi cancellati.
2. **Blocco con impronta** all'apertura (WebAuthn): utile solo se il telefono resta spesso sbloccato in mano ad altri, perché l'occhio copre già il caso comune.

### Idee scartate e perché
- App Java/nativa: troppo onerosa da mantenere e aggiornare.
- Sincronizzazione tra dispositivi: i 4 utenti sono persone diverse, e servirebbe un server.
- Notifiche e backup automatico: richiedono un server, esclusi per privacy.
