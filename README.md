# La Terra Autisti – App dell'autista

**Versione 1.30** — 21 dicembre 2026

Il numero di versione è scritto anche nell'app, in fondo alla pagina **Profilo**:
serve a controllare quale versione è arrivata sul telefono dopo un aggiornamento.

---

## Regola per le impostazioni (dalla 1.17)

**Tutte le impostazioni dell'app stanno nella pagina nascosta «Impostazioni»**,
che si apre toccando **6 volte di fila la scritta «Profilo»** (entro 4 secondi).
Anche ogni impostazione nuova va messa lì, mai nel Profilo visibile.

Nel Profilo visibile restano solo: il nome dell'autista, la riga sullo stato
delle notifiche (senza tasti), il collegamento con l'ufficio e l'intestazione
per la fattura. Dalla 1.20 anche **«Esci» sta nella pagina nascosta**. Nella prova con i dati di esempio il Profilo resta
com'è (con le anteprime).

---

## I file di questo pacchetto

Vanno caricati tutti nella radice del repository **autisti_prova** su GitHub
(Add file › Upload files, poi Commit changes).

| File | A cosa serve |
|---|---|
| `index.html` | **È l'app.** |
| `sw.js` | Riceve le notifiche, apre l'app quando le tocchi e tiene sul telefono la copia dell'app (dalla 1.30 versione 1.4: scarica il foglio della notifica anche attraverso il portinaio). |
| `portinaio.txt` | **Dalla 1.30.** Nella prima riga c'è l'indirizzo del **portinaio autisti** (Cloudflare). **Va scritto prima di caricare il pacchetto**: vedi sotto. |
| `manifest.webmanifest` | Nome e icona dell'app sulla schermata Home. |
| `icons/` | Le icone. |
| `img/` | Dalla 1.21: il pullman La Terra delle animazioni (`bus.png`) e la sua ruota (`ruota.png`, gira davvero). |
| `vendor/` | La libreria che mostra i fogli di servizio in PDF (pdf.js, licenza Apache 2.0) e la licenza del carattere Archivo (SIL OFL). |
| `README.md` | Questo file. |

**Prima di caricare (dalla 1.30): il file `portinaio.txt`.** Aprilo con il Blocco note e al posto
della prima riga scrivi l'indirizzo del Worker «portinaio-autisti», come lo mostra Cloudflare (per
esempio `https://portinaio-autisti.nome.workers.dev`). Le altre righe lasciale come sono. Finché
c'è scritto `IL-TUO-NOME`, i telefoni non possono collegarsi con il codice e la lettura degli
scontrini resta spenta; il resto dell'app funziona come prima. L'indirizzo non è un segreto.

Dopo il caricamento: sul telefono chiudi del tutto l'app, aspetta 10 minuti e
riaprila. In fondo al Profilo deve esserci «versione 1.30». Dalla 1.21 i telefoni si
aggiornano da soli con la schermata «Ehi, c'è un aggiornamento!».

La 1.30 funziona con il **portinaio autisti 1.0** e il **servizio notifiche 2.3** (Cloudflare), la
**Diagnostica 1.3** e l'**app Presenze** (1.12 o 1.13). Con il servizio notifiche 2.2 funziona lo
stesso, ma i telefoni bloccati continuano a ricevere le notifiche e Malattia e Lutto arrivano ancora
come «no».

**Regola per i numeri di versione (dalla 1.22).** Il numero va cambiato in tutti i punti
insieme (riga 2 del file, `VERSIONE_APP`, le scritte «versione …» e `app:"…"`): se non
coincidono l'app non si aggiorna (dalla 1.22 se ne accorge e non riprova per 24 ore). Per
tornare a una versione precedente bisogna ricaricarla con un **numero più alto**: un
telefono non torna mai a un numero più basso.

---

## Modifiche della versione 1.30 (dati separati: ogni autista vede solo i suoi)

**Perché.** Il titolare ha deciso tre cose: ogni autista deve vedere solo i suoi dati; la lettura
degli scontrini con Google Gemini resta, ma la chiave non deve stare sui telefoni; i dati sanitari
(Malattia e Lutto) li vedono solo i Master. Lo schema completo, concordato con la chat dell'Agenda
Flotta, è nel documento «Schema definitivo dati separati» del 21/12/2026.

**Il portinaio autisti.** È un servizio nuovo su Cloudflare (Worker «portinaio-autisti», versione
1.0), separato dal servizio notifiche. Sta tra i telefoni e Dropbox: la chiave Dropbox e la chiave
Google stanno solo lì, nei suoi «Secret». A ogni richiesta controlla chi è il telefono e gli dà
solo i suoi fogli.

### 1. Collegamento con il codice (link `#q=`)

- L'Agenda crea un codice di 24 lettere e cifre, valido 72 ore e **una volta sola**, e lo mostra
  come QR o link (`…/autisti_prova/#q=<codice>`). Si può anche incollare il codice da solo.
- Sul telefono nuovo: l'app chiede al portinaio di chi è il codice, si collega e scarica i fogli
  come prima. Sul telefono non c'è nessuna chiave Dropbox: solo una chiave sua, che vale solo
  per il portinaio.
- Sul telefono che ha già il vecchio link (`#c=`): l'app mostra per chi è il codice e chiede
  conferma. **Prima** manda all'ufficio, con il collegamento vecchio, quello che è rimasto sul
  telefono (spese, foto, crocette), poi passa al codice. Se il codice è dello stesso autista i
  dati restano; se è di un altro autista avvisa che i dati di prima si cancellano.
- Il vecchio link `#c=` continua a funzionare per i telefoni non ancora ricollegati. Un vecchio
  link aperto su un telefono già collegato con il codice viene rifiutato.
- Nel Profilo c'è la riga «Collegamento: con il codice / con il link vecchio». Lo stesso dato
  arriva all'ufficio nel file del telefono (`"collegamento": "codice"` o `"chiave"`), così l'Agenda
  sa quali telefoni restano da ricollegare.
- **iPhone, icona sulla Home.** «Aggiungi alla schermata Home» chiede al portinaio un codice di 30
  minuti che vale una volta sola: l'icona ha così una chiave sua sullo stesso telefono.
- **L'icona con il vecchio link passa al codice da sola.** Su iPhone il QR si apre in Safari, mentre
  l'autista lavora con l'icona, che ha una memoria sua. Quando l'ufficio ha collegato con il codice
  lo stesso telefono per lo stesso autista, l'icona se ne accorge (all'apertura, poi al massimo ogni 2
  ore) e passa al codice senza perdere niente. Per questo l'ufficio deve ricollegare ogni telefono
  con lo stesso «P» del suo vecchio link.
- **QR nuovo dello stesso autista per lo stesso telefono:** le altre app del telefono restano
  collegate (al massimo 6 chiavi per telefono). Un telefono perso o rubato si toglie con «Blocca».

### 2. Cosa vede un telefono collegato con il codice

- I suoi fogli, come prima.
- Una busta di un servizio passato a un altro autista: solo date, numero della busta e pullman, e
  nella busta **solo le sue righe** e le foto delle sue righe. Le righe dell'altro autista non
  arrivano al telefono, e quando scrive restano come sono.
- I colleghi dello stesso lavoro: solo nome, giorni, ora e pullman, per «sei insieme a…».
  **Non** il loro PDF, l'itinerario, le spese o le crocette.
- **Nuovo file `tappe.json`.** Per capire se due autisti fanno lo stesso giro con pullman diversi,
  ogni telefono scrive nella cartella del proprio servizio un'impronta cifrata delle tappe del suo
  foglio (niente testo). I colleghi confrontano le impronte invece di leggere il PDF degli altri.
  Lo scrive solo quando c'è un collega con lo stesso lavoro.

### 3. Telefono bloccato o ricollegato

- Se l'ufficio **blocca** il telefono, entro un minuto l'app cancella collegamento, dati e password,
  come già dalla 1.12.
- Se la chiave del telefono non vale più per un altro motivo (per esempio lo stesso telefono è stato
  dato a un altro autista), l'app **non cancella niente**: chiude lo schermo e scrive «Questo
  telefono va ricollegato». Spese, foto e crocette non ancora inviate restano sul telefono e partono
  appena arriva il codice dello stesso autista. Un codice di un altro autista avvisa prima che si
  perdono, come sempre.
- Un errore del portinaio (rete, guasto) non cancella niente: l'app riprova.

### 4. Scontrini: la chiave Google non sta più sul telefono

- Il campo per la chiave Google nella pagina nascosta «Impostazioni» non c'è più, e la chiave
  salvata dalle versioni precedenti **si cancella da sola** alla prima apertura della 1.30.
- La foto va al portinaio (già ridisegnata dall'app: senza dati EXIF e senza posizione GPS), che la
  passa a Gemini con la chiave dell'ufficio e non la salva. Vale anche per i telefoni non ancora
  ricollegati.
- Tetto: 60 letture al giorno per telefono (si cambia nel portinaio con `TETTO_SCONTRINI`).
- Se la lettura non è possibile l'autista vede il motivo (spenta, tetto, chiave Google
  dell'ufficio non valida, quota finita, rete) e scrive lui l'importo; la foto resta allegata.

### 5. Elenco dei siti permessi

- Aggiunto il portinaio (`https://*.workers.dev`); tolto Google (`generativelanguage.googleapis.com`).
- Dropbox resta finché tutti i telefoni non sono ricollegati: si toglie nella 1.31, insieme al
  vecchio `#c=`.

### 6. `sw.js` 1.4

- Quando arriva la notifica di un foglio nuovo, il foglio si scarica anche attraverso il
  portinaio (telefono collegato con il codice). Con il vecchio link resta come prima.

**Collaudo della 1.30.** Telefono finto (Chromium), Dropbox finto e il portinaio 1.0 vero, fatto
girare in locale.

- Portinaio da solo: 56 controlli, 56 superati (codice una volta sola, scadenza, blocco, chi vede
  cosa, busta passata, colleghi, scontrini e tetto, indice dei fogli, cartella vuota).
- Revisione indipendente del portinaio, dell'app e del servizio notifiche: ha trovato un problema
  grave (un telefono poteva iscriversi alle notifiche di un altro autista) e altri da correggere
  (un foglio poteva sparire dall'elenco dopo un guasto di rete, la busta passata mostrava le righe
  dell'altro autista, su iPhone si potevano perdere spese non inviate). Tutti corretti; 28
  controlli nuovi sul portinaio, 28 superati.
- App 1.30 con il portinaio: 76 controlli, 76 superati (collegamento con il codice, privacy dei
  fogli, riposi e visti, busta e foto, scontrini, «insieme» con `tappe.json`, telefono con il
  vecchio link, passaggio da `#c=` a `#q=`, icona sulla Home di iPhone, blocco e sblocco, telefono
  «da ricollegare» che non perde le spese, icona con il vecchio link che passa al codice da sola,
  errori del portinaio senza perdita di dati, portinaio non indicato, `sw.js`, nessun errore di
  programma).
- Rifatti sulla 1.30 i controlli delle versioni precedenti: 65 + 23 + 15 = 103 superati; dei 45
  della 1.27 ne cambiano 2, apposta (il campo nuovo `collegamento` e la memoria di `tappe.json`).
- Non è stata provata su telefoni veri.

---

## Modifiche della versione 1.29 (riposo e rimessa di oggi non ancora confermati)

**Che cosa contiene questo pacchetto.** È la 1.28 (busta spese, foto degli scontrini, memoria del
telefono, con le correzioni della revisione indipendente) più una sola novità, chiesta dall'ufficio.

- **«OGGI RIPOSO» e «OGGI IN RIMESSA».** Se l'autista non ha mai premuto OK sul riposo o sulla
  rimessa di oggi (per esempio la sera prima non ha aperto l'app o non ha visto la notifica), il
  giorno stesso, appena apre l'app, vede l'animazione a tutto schermo con la scritta «OGGI». Si
  chiude solo con OK, come quella di domani, e con OK la conferma parte per l'ufficio. Prima, per
  oggi, c'era soltanto il riquadro in cima a Servizi.
- Se l'autista ha già confermato (la sera prima o in mattinata) non cambia niente: per oggi resta
  solo il riquadro, come prima.
- Se sono da confermare sia oggi sia domani, prima compare oggi; dopo OK compare domani da sola.
- Come quella di domani, non copre mai una domanda o una finestra aperta (per esempio la domanda
  sulle crocette di ieri): aspetta che lo schermo sia libero. Se l'ufficio toglie o cambia il
  giorno mentre è a schermo, si chiude da sola senza conferma.
- Il riquadro «Domani …» apre sempre l'animazione di domani.

**Da sapere.** La conferma fatta il giorno stesso arriva nell'archivio delle Presenze come le altre
(il servizio notifiche le passa tutte, dalla 2.1), ma l'app Presenze 1.13 colora «visto / non visto»
solo i giorni da domani in poi: per il giorno stesso non la mostra.

**Collaudo della 1.29.** Telefono finto (Chromium) e Dropbox finto, come per la 1.28.

- 15 controlli nuovi, 15 superati: rimessa di oggi mai confermata (animazione «OGGI», conferma
  all'ufficio, niente ripetizioni, riapertura con solo il riquadro), oggi e domani tutti e due da
  confermare (prima oggi, poi domani da sola, due conferme), giorno tolto dall'ufficio con
  l'animazione aperta, codici senza animazione (MA, LU), domanda sulle crocette di ieri (non viene
  coperta), riquadro di domani, nessun errore di programma.
- Gli stessi 15 controlli sulla 1.28: 8 falliscono, proprio quelli della novità (per oggi c'era solo
  il riquadro). È la prova che il collaudo misura davvero il cambiamento.
- Rifatti sulla 1.29 tutti i controlli della 1.28: 73 + 45 + 23 + 5 = 146, tutti superati. Uno solo
  è cambiato apposta: il punto 8.1 della 1.27 («rimessa di oggi: solo il riquadro, nessuna
  animazione») ora vale solo se la rimessa è già stata confermata.
- Non è stata provata su telefoni veri.

---

## Modifiche della versione 1.28 (busta spese, foto degli scontrini, memoria del telefono)

**Che cosa contiene questo pacchetto.** È la 1.27 (riposi e rimesse che non si perdono più) con
in più le migliorie che erano state preparate nelle versioni 1.23, 1.24 e 1.25, mai pubblicate.
Il pacchetto della 1.25 non si è più trovato: quelle migliorie sono state **riscritte da capo**
sopra la 1.27 partendo dagli appunti di progetto, non copiate dal vecchio codice. Per questo sono
state collaudate tutte di nuovo e qualche dettaglio a schermo può essere diverso da come era
nella 1.25. Cambiano `index.html` e questo README; `sw.js` e gli altri file sono identici alla
1.27 (e alla 1.22). La 1.26 (portinaio) non è in questo pacchetto. Dopo la 1.28 gli zip 1.23,
1.24 e 1.25 non vanno più caricati.

**Che cosa vede di diverso l'autista.**

- **Busta «in invio…».** Quando preme «Consegna» senza campo, la busta non dice più subito
  «consegnata»: dice **«in invio all'ufficio…»** (nella busta, sul tasto in Servizi e sotto il
  foglio) finché non è arrivata davvero, poi diventa «consegnata» e l'app avvisa «Busta n. …
  arrivata all'ufficio». Una busta consegnata ma non ancora partita resta in vista nella pagina
  Servizi anche se il tour è finito (prima spariva nell'archivio). Non c'è niente da fare: parte
  da sola appena c'è campo.
- **Stato su due righe**, in alto a destra. Sopra resta il collegamento («aggiornato alle
  09:05», «senza rete: salvato sul telefono»…); sotto c'è quello che è ancora sul telefono:
  **«tutto inviato»**, **«2 da inviare»**, «⚠ 1 foto da rifare», «⚠ non salvato».
- **Riga rossa in cima** solo per le due cose che richiedono l'autista: una foto da rifare o il
  telefono che non riesce a salvare. Non copre il tasto «Indietro» né la testata (la pagina
  scende sotto la riga). Toccandola si apre la spiegazione o l'elenco delle foto da rifare.
- **Foto dello scontrino persa dal telefono.** Se la foto grande non c'è più quando è il momento
  di mandarla (memoria del telefono ripulita, archivio pieno), l'app **lo dice**: la spesa è
  segnata «⚠ foto da rifare», la busta non si può consegnare finché non si decide, e dalla riga
  rossa si sceglie **«Rifai la foto»** oppure **«Non ho più lo scontrino»**. La spesa intanto
  arriva lo stesso all'ufficio (senza foto). Prima, al posto della foto grande partiva in
  silenzio la miniatura (360 punti: uno scontrino non si legge) oppure niente; ora la miniatura
  parte solo se l'autista risponde «Non ho più lo scontrino».
- **Numeri scritti a mano.** I km scritti con il punto delle migliaia («125.300») valgono
  125300 (prima diventavano 125). Un importo o dei km scritti male («12abc», «abc») non vengono
  più letti a metà: l'importo non è accettato («Scrivi quanto hai pagato»), la casella dei km
  diventa rossa finché non si corregge. «12,50», «12.50» e «1.250,00» si leggono come prima.
  Anche i litri e i km del rifornimento scritti male non vengono più scartati in silenzio: l'app
  lo dice («Controlla i litri…») e aspetta la correzione. I km scritti con la virgola delle
  migliaia («125,300») valgono come con il punto.
- **Dopo la consegna** le caselle di km e note si vedono spente (bordo tratteggiato), così è
  chiaro che non si scrivono più.
- **Busta piena.** Una busta tiene al massimo 400 spese: arrivati lì l'app lo dice («Busta
  piena») invece di accettarne altre che non sarebbero mai arrivate all'ufficio.
- **Schermi stretti** (meno di 360 punti): il logo in alto è più piccolo, così le due righe dello
  stato ci stanno.

**Che cosa cambia sotto, senza che l'autista debba fare niente.**

- **I dati stanno in due memorie del telefono.** Prima c'era solo la memoria piccola del browser:
  piena quella (capita con tante miniature di scontrini), le ultime spese restavano solo a schermo
  e chiudendo l'app si perdevano. Ora ogni salvataggio va anche nell'archivio grande del telefono
  (IndexedDB, lo stesso dove stanno già le foto e i PDF). Se la memoria piccola è piena, lì resta
  una copia leggera (tutto tranne le miniature) e quella completa sta nell'archivio; all'apertura
  vale la copia più recente. «⚠ non salvato» compare solo se non si riesce a scrivere in nessuna
  delle due. Nel Profilo c'è la riga «Memoria del telefono»: «a posto», «piena: uso l'archivio»
  oppure «⚠ non salva». La forma dei dati salvati è quella delle versioni precedenti: passando
  dalla 1.22 o dalla 1.27 non si perde niente e non c'è niente da rifare.
- **La busta non si scrive più «sopra» a quella di un altro.** Prima, se la stessa busta veniva
  scritta da due parti (lo stesso autista con due telefoni, il collega che continua il tour, un
  invio rimasto a metà), l'ultimo che scriveva cancellava le spese dell'altro. Ora il telefono
  scrive solo se nella cartella c'è ancora la busta che conosce; se è cambiata la rilegge e
  **unisce**: restano le spese aggiunte da tutti e due, una correzione fatta dall'altro resta,
  una spesa tolta resta tolta. Se tutti e due hanno cambiato la stessa spesa (o lo stesso campo:
  km, note) vale quella del telefono che sta scrivendo. Una risposta di Dropbox andata persa non
  produce doppioni né riscritture inutili.
- **Foto degli scontrini.** La foto grande si toglie dall'archivio del telefono appena è arrivata
  all'ufficio (prima restava per sempre). Una spesa corretta mentre la sua foto sta partendo non
  fa più partire la foto due volte. Eliminando una spesa la cui foto era già arrivata, la foto
  **resta** nella cartella dell'ufficio: la busta non la nomina più, è solo un file in più tra gli
  scontrini di quel servizio. Toglierla era pericoloso: se un altro telefono rimette la spesa,
  perché nel frattempo l'aveva corretta, la spesa tornava con una foto che non c'era più.
- **Pulizia dell'archivio**, una volta per apertura dopo un aggiornamento riuscito: via le foto
  grandi che non servono più e i PDF dei fogli che non sono più dell'autista. Non tocca i dati
  dell'autista, le chiavi delle notifiche e i fogli prescaricati.

**Che cosa non cambia.** Riposi, rimesse e conferme (1.27), fogli di servizio, crocette dei
pasti, notifiche, password, collegamento e aggiornamento dell'app; i nomi e il contenuto dei file
che l'app scrive nel Dropbox (`spese.json` ha gli stessi campi di prima; il file del telefono e
quelli dei pasti sono identici); le scritte della prima riga dello stato; il servizio notifiche e
l'Agenda non richiedono modifiche per questa versione.

**Limiti noti (detti chiaramente).**

- Il collaudo è fatto con un telefono finto (Chromium) e un Dropbox finto: **non è stata provata
  su telefoni veri né sul Dropbox vero**. In particolare la risposta «la busta nel frattempo è
  cambiata» è quella descritta nella documentazione di Dropbox (errore 409 `path/conflict`): il
  Dropbox finto la imita, quello vero va osservato alla prima busta scritta da due telefoni. Se
  rispondesse in un altro modo l'app non perde niente: mostra «problema con l'ufficio: riprovo»,
  tiene tutto sul telefono e, se la scrittura «solo se non è cambiata» non riesce per tre giri di
  fila, la busta parte comunque come nelle versioni precedenti (scrivendo sopra, dopo averla
  unita a quella della cartella): una busta che non parte mai sarebbe il guaio peggiore.
- L'unione lavora per spesa intera, non campo per campo: se due telefoni correggono la stessa
  spesa (uno l'importo, l'altro il luogo) vale tutta la spesa del telefono che scrive.
- Al primo avvio dopo l'aggiornamento, una busta ancora sul telefono in cui i km erano stati
  scritti con il punto («125.300», arrivati all'ufficio come 125) riparte da sola con il valore
  giusto; lo stesso per km scritti male, che ripartono vuoti.
- Se l'archivio grande risponde molto in ritardo (oltre 1,5 secondi; 6 se la memoria piccola era
  piena) l'app entra con quello che ha e quando l'archivio arriva **aggiunge** quello che manca:
  una spesa eliminata proprio in quei secondi può ricomparire.
- Con l'archivio del telefono non disponibile (per esempio navigazione privata) l'app lavora come
  la 1.27, con la sola memoria piccola.
- Le migliorie sono state ricostruite dagli appunti: se nella 1.25 c'era qualcosa che negli
  appunti non era scritto, qui non c'è.

**Correzioni dopo la revisione indipendente del codice (12 dicembre 2026).** Prima della
consegna il codice è stato riletto da un secondo controllo, che ha provato sul banco anche casi
difficili (due telefoni sulla stessa busta, archivio del telefono lento, risposte perse). Ha
trovato sei difetti, tutti corretti e riprovati:

- **Spesa, km o consegna fatti mentre arriva un aggiornamento.** Se in quel momento l'app stava
  ricevendo la busta cambiata da un altro telefono, quello che l'autista scriveva in quei secondi
  poteva finire nella copia vecchia e sparire (c'era già nelle versioni precedenti). Ora la busta
  si aggiorna «sul posto» e non si perde niente. Lo stesso per una crocetta dei pasti messa
  mentre arriva una correzione dell'ufficio.
- **Foto segnata «da rifare» per sbaglio.** Se l'archivio del telefono in quel momento non
  rispondeva (capita appena riaperta l'app), la foto veniva data per persa anche se c'era. Ora
  «non c'è» è distinto da «non sono riuscito a leggere»: nel secondo caso si riprova, e una foto
  segnata «da rifare» che poi si ritrova parte da sola e l'avviso si toglie. «Non ho più lo
  scontrino» prima controlla: se la foto grande c'è ancora, manda quella.
- **Foto tolta dalla cartella dell'ufficio**: non si fa più (vedi sopra).
- **Spesa aggiunta e subito eliminata con una risposta di Dropbox andata persa**: restava
  all'ufficio e ricompariva sul telefono (c'era già nelle versioni precedenti). Ora l'app ricorda
  l'ultimo invio rimasto in dubbio e, prima di mandare altro, guarda com'è la busta nella cartella.
- **Tocco su «Profilo» nell'attimo dell'avvio** con l'archivio lento: dava un errore di programma.
- **Telefono ricollegato con un codice nuovo**: in un caso raro poteva tornare una vecchia copia
  dei dati rimasta nell'archivio. Ora quella copia viene cancellata e ignorata.

In più: la copia dei dati nell'archivio si legge con pazienza (se l'archivio non risponde si
riprova fino a 4 volte prima di riscriverla, perché potrebbe essere più nuova di quella della
memoria piccola); la riga rossa toccata mentre si sta scrivendo una spesa non chiude più il modulo.

**Collaudo.** Telefono finto con Dropbox finto che rispetta i modi di scrittura veri (solo se non
esiste, solo se è ancora quella revisione, risposta persa, foto in formato binario, cancellazioni),
memoria del telefono piena o lenta a comando. Con la 1.28: **146 controlli su 146**.

- 73 nuovi: scrittura della busta e riga di stato (5), busta scritta anche da un altro telefono
  (9), consegna (8), memoria del telefono (16), foto degli scontrini (12), numeri (6), schermo (2),
  passaggio dalla 1.27 e dalla 1.22 sullo stesso telefono con una spesa e una foto non ancora
  partite (8), correzioni dopo la revisione (6), nessun errore di programma in tutte le prove (1);
- i 73 della 1.27 rifatti sulla 1.28 (45 + 23 + 5): riposi, rimesse e le parti che non dovevano
  cambiare.

Giro di controllo: gli stessi 59 controlli nuovi (senza quelli di passaggio) fatti girare sulla
1.27 si fermano a 36 eseguiti, di cui 8 passati (sono i comportamenti che c'erano già); quattro
gruppi si interrompono a metà perché sulla 1.27 mancano la seconda riga dello stato e la riga
rossa. È la prova che il collaudo misura davvero le novità. Durante il collaudo sono venuti
fuori e sono stati corretti due difetti della riscrittura (una busta riscritta due volte dopo
una risposta persa; una correzione ai litri che in un caso non ripartiva).

Dopo le correzioni della revisione sono state rifatte sulla versione corretta anche le prove
scritte dal secondo controllo: i casi in cui aveva trovato i sei difetti (ora non si ripresentano),
busta riaperta dall'ufficio, cambio di collegamento, telefono nuovo, passaggio dei km, e nove
prove «a caso» con due telefoni sulla stessa busta (aggiungi, correggi, elimina, km, note, ognuno
ogni tanto senza rete): alla fine cartella e telefoni dicono la stessa cosa. Le prove nuove sulle
correzioni, fatte girare sulla versione di prima della revisione, falliscono.

---

## Modifiche della versione 1.27 (riposi e rimesse che non si perdono più)

**Che cosa contiene questo pacchetto.** È la 1.22 (quella online fino al 9 dicembre 2026)
con la sola correzione descritta qui sotto. Cambia soltanto `index.html`; `sw.js` e gli
altri file sono identici alla 1.22. Le versioni 1.23, 1.24 e 1.25 (preparate ma mai
pubblicate) e la 1.26 (portinaio, mai consegnata) **non** sono in questo pacchetto:
rientrano nella versione successiva. Dopo aver pubblicato la 1.27 gli zip 1.23, 1.24 e 1.25
non vanno più caricati (un telefono non torna mai a un numero più basso).

**Il difetto (trovato sui dati veri del 9/12/2026 e riprodotto in prova).**
L'ufficio segnava «domani in rimessa» (o riposo) nell'app Presenze, il servizio notifiche
scriveva il file sul Dropbox e mandava la notifica, ma sul telefono a volte l'animazione
«DOMANI IN RIMESSA» non compariva e all'ufficio non arrivava la conferma. Cause, tutte
dentro l'app:

1. il file dei riposi (`/telefoni/presenze/<autista>.json`) veniva letto **per ultimo**,
   dopo l'elenco di tutta la cartella dei servizi e dopo tutti i fogli nuovi (anche quelli
   degli altri autisti): proprio nel pomeriggio, quando l'ufficio prepara i fogli del giorno
   dopo, l'aggiornamento è il più lungo della giornata;
2. all'apertura l'app aspettava l'aggiornamento **al massimo 5 secondi** (sui telefoni veri
   dura da 3,5 a 5,9 secondi anche in un momento tranquillo), poi andava avanti con i dati
   vecchi;
3. se il file arrivava dopo, mentre a schermo c'era la domanda «Ieri non hai messo la
   crocetta» o un'altra schermata, l'animazione veniva **scartata e non tornava più** (restava
   solo il riquadro nell'elenco dei servizi, che non manda la conferma);
4. bastava **un solo errore passeggero** di Dropbox su un file qualsiasi per saltare la
   lettura dei riposi, e il tentativo successivo era dopo due minuti;
5. quello che l'app aveva già scaricato si salvava solo alla fine: chiudendo l'app prima
   (apertura di pochi secondi) al giro dopo si ripartiva da capo.

**Che cosa cambia.**

- **Il file dei riposi si legge per primo e per conto suo**, mentre sotto l'app continua con
  i fogli di servizio. Arriva in 1–2 secondi anche quando il resto è lento, e un problema con
  i fogli non lo ferma più.
- **L'animazione non si perde più.** Finché il giorno di domani non è confermato con **OK**,
  l'app la ripropone da sola appena lo schermo è libero: dopo una domanda, dopo aver chiuso
  una finestra o il foglio di servizio, e ogni volta che si torna nell'app (senza aspettare i
  3 minuti dell'animazione di apertura). Se arriva mentre l'autista sta facendo altro (una
  domanda, una finestra aperta, il foglio di servizio, un campo in cui sta scrivendo) aspetta
  che abbia finito. Dopo l'OK non insiste più.
- **Dopo un problema di rete l'app riprova da sola dopo 5, 15 e 40 secondi** (prima sempre due
  minuti), poi torna al giro normale. Quando torna il campo o si torna nell'app riparte subito.
- **Un'apertura breve non butta via il lavoro**: i fogli già scaricati si salvano strada
  facendo.
- Se il file dei riposi non si riesce a leggere nemmeno al secondo tentativo, i fogli di
  servizio arrivano lo stesso (prima si fermava tutto); in alto compare «ufficio non
  raggiungibile: riprovo», l'app riprova presto e il problema si vede nella Diagnostica.
  Una lettura che resta appesa a metà viene lasciata dopo 30 secondi (non blocca più tutto).
- **La conferma (tasto OK) parte per prima** fra le cose da mandare all'ufficio: prima era in
  coda dietro le buste e le foto degli scontrini.
- **Se l'ufficio toglie o cambia il giorno**, l'animazione fatta con i dati vecchi si chiude da
  sola senza mandare conferme, e la conferma già data per quel giorno viene tolta: se l'ufficio
  rimette lo stesso giorno, l'autista lo conferma di nuovo (nell'app Presenze l'icona torna
  grigia finché non preme OK).
- **Un foglio di servizio nuovo non resta più invisibile.** Difetto che c'era anche nella 1.22:
  se l'aggiornamento si interrompeva dopo aver scaricato un foglio nuovo, il foglio era sul
  telefono ma nell'elenco compariva solo chiudendo e riaprendo l'app. Ora compare al giro dopo
  (pochi secondi).
- **App lasciata aperta a mezzanotte**: riparte da sola con il giorno nuovo (prima solo uscendo
  e rientrando), così «domani» è sempre il giorno giusto.

**Che cosa non cambia.** L'animazione a tutto schermo resta solo per **domani** (per oggi c'è
il riquadro in cima a Servizi, come dalla 1.6); si chiude solo con OK; alla riapertura dell'app
si rivede come prima; il compensativo resta un riposo; fogli, buste, crocette, notifiche e
aggiornamento dell'app funzionano come nella 1.22 (confronto fianco a fianco nel collaudo).

**L'altra metà del problema** era nell'app Presenze (corretta nella Presenze 1.13): un riposo o
una rimessa segnati mentre un'altra presenza stava partendo verso l'archivio andavano persi e non
arrivavano mai né al servizio notifiche né all'autista.

**Collaudo.** Telefono finto con Dropbox finto e rete lenta o guasta: 73 controlli su 73 con la
1.27 (45 sul difetto e sulle parti che non dovevano cambiare, 23 sulle correzioni aggiunte dopo
una revisione indipendente del codice, 5 controlli veloci su ingresso, password e memoria già
esistente della 1.22). Gli stessi controlli sulla 1.22 falliscono proprio nei punti corretti
(29 su 45 e 7 su 23): è la prova che il collaudo misura davvero il difetto.

---

## Modifiche della versione 1.22 (bug-test completo)

- **L'aggiornamento non blocca mai l'app.** Se il download si ferma (pullman in
  movimento, poco campo) per 20 secondi, o dura più di due minuti e mezzo, compare
  «Aggiornamento rimandato» e l'app si usa normalmente; riprova da sola. Prima la
  schermata «Ehi, c'è un aggiornamento!» poteva restare per sempre sopra a tutto.
- **Mai riavvii all'infinito.** Se una versione pubblicata ha i numeri scritti male,
  l'app la scarica una volta, se ne accorge, resta sulla sua e non la ripropone per
  24 ore. Prima si riavviava di continuo.
- **Mai la versione vecchia al posto della nuova.** La copia dell'app sul telefono
  (`sw.js` 1.3) non viene mai sostituita con una versione più vecchia; dopo un
  aggiornamento la pagina si prende dal sito. Prima, subito dopo un aggiornamento,
  poteva tornare la versione di prima e l'aggiornamento ripartiva.
- **Niente file mescolati.** I file dell'aggiornamento (pullman, lettore dei PDF) si
  scaricano tutti e solo alla fine vanno nella copia del telefono.
- **Barra del download giusta.** Prima su GitHub arrivava subito all'88% e si fermava.
- **Il foglio arrivato con la notifica si vede anche senza campo.** Se la notifica è
  arrivata (il telefono ha già scaricato foglio e PDF) e l'autista apre l'app dove
  non c'è campo, il foglio nuovo c'è subito. Prima compariva solo con il campo.
- **Il telefono non si scollega più per un errore qualsiasi di Dropbox.** Si scollega
  (e cancella i dati) solo quando Dropbox dice chiaramente che il collegamento è
  bloccato dall'ufficio. Prima bastava un errore passeggero per cancellare tutto,
  spese non ancora inviate comprese.
- **Memoria del telefono piena.** Con tanti scontrini, dopo qualche mese la memoria
  dell'app poteva riempirsi e da lì in poi niente veniva più salvato, senza che
  nessuno se ne accorgesse. Ora l'app toglie da sola le miniature degli scontrini
  delle buste già consegnate (le foto le ha l'ufficio) e, se non basta, mostra
  «Memoria dell'app piena: avvisa l'ufficio».
- **Notifiche: il file del telefono si riscrive una volta al giorno**, così se la
  Diagnostica l'ha tolto o è stato rovinato torna da solo; e se l'autista toglie il
  permesso delle notifiche, il servizio e la Diagnostica lo sanno subito.
- **«Insieme» dopo mezzanotte.** Una fermata di carico dopo mezzanotte (partenza
  alle 23:30, carico alle 00:15) resta una fermata di carico. Prima contava come
  destinazione e i due autisti risultavano «non insieme».
- Le notifiche arrivate con l'app aperta non compaiono più tra quelle «arrivate
  mentre l'app era chiusa».

---

## Modifiche della versione 1.21

- **«Ehi, c'è un aggiornamento!»** Ogni volta che l'app si apre (e ogni mezz'ora
  mentre è aperta) guarda la versione pubblicata su GitHub. Se è più nuova, appena
  lo schermo è libero (non mentre l'autista scrive una spesa, fa una foto o guarda
  un foglio) compare la schermata dell'aggiornamento: il pullman avanza con la
  barra mentre la versione nuova si scarica davvero, poi «Fatto!» e l'app si
  riavvia da sola. Dopo il riavvio: «Aggiornata! Ora hai la versione …».
  Prima del riavvio parte quello che c'era da mandare all'ufficio. Senza campo:
  «Aggiornamento rimandato», riprova da sola. **Si vede dal prossimo
  aggiornamento dopo la 1.21** (la 1.21 arriva ancora nel modo di prima).
- **Il pullman nuovo** (disegno dell'ufficio, cartella `img/`) in tutte le
  animazioni: schermata d'ingresso, rimessa e aggiornamento, con le ruote che
  girano davvero. Nell'animazione «insieme» il pullman resta tolto (dalla 1.16).
  Nella rimessa, al posto della casetta a sinistra, c'è un capannone più piccolo
  per il **lavaggio**: dentro un pullman, due spazzole blu che girano, l'acqua che
  scende dalla barra e la schiuma (senza insegna). La scritta La Terra resta
  sopra il capannone principale.
- **Copia dell'app sul telefono** (file `sw.js` 1.2): l'app si apre subito,
  anche senza campo, e in sottofondo la copia si rinfresca da sola. Su Android,
  quando il telefono lo permette, si rinfresca anche con l'app chiusa.
- **Il foglio arriva prima dell'app**: quando arriva la notifica di un foglio
  nuovo o aggiornato, il telefono scarica subito il foglio e il PDF, anche con
  l'app chiusa. Aprendo l'app il foglio è già lì e il PDF si apre subito.
- **Novità subito all'apertura**: le notifiche arrivate con l'app chiusa si
  vedono in un riquadro «📬 Arrivato mentre l'app era chiusa» appena si apre
  l'app, anche prima che abbia finito di aggiornarsi.
- **Contiene anche la 1.20** (password una volta sola, «Esci» nella pagina nascosta,
  dati protetti), che su GitHub non era stata caricata.
- Nient'altro cambia. Servizio notifiche: 2.0. Presenze: 1.11. Diagnostica: 1.2.
- Prove: 22 controlli nuovi (aggiornamento da 1.21 a 1.22 con riavvio e
  «Aggiornata!», attesa mentre una busta è aperta, aggiornamento rimandato senza
  campo, copia dell'app e apertura senza campo, rinfresco in sottofondo, foglio
  e PDF scaricati all'arrivo della notifica, novità, pullman nuovo), 63 con
  l'app collegata (le 58 di prima più novità e foglio già scaricato), 36 di
  sicurezza e 46 del giro con Presenze (compreso il pullman nella rimessa):
  tutti superati.

---

## Modifiche della versione 1.20

- **Password una volta sola.** Sul telefono collegato all'ufficio la casella
  «Resta collegato su questo telefono (sempre)» è sempre spuntata e non si può
  togliere: dopo la prima volta l'app entra direttamente, anche quando Android la
  chiude. La password si chiede di nuovo solo dopo «Esci» o con un collegamento
  nuovo dall'ufficio. Chi oggi è rimasto fuori la scrive una volta e poi resta
  dentro. (Nella prova con i dati di esempio non cambia niente.)
- **«Esci» nella pagina nascosta** (6 tocchi su «Profilo»), con la spiegazione
  «Dopo, per rientrare serve di nuovo la password»: gli autisti non lo toccano
  per sbaglio.
- **Dati protetti.** All'ingresso l'app chiede al telefono di non cancellare mai
  i suoi dati (collegamento, password, fogli, buste). È il telefono a decidere:
  di solito accetta se l'app è sulla schermata Home e ha le notifiche attive.
  Com'è andata si vede nella Diagnostica.
- **La Diagnostica vede se l'app è ferma sulla password.** Quando l'app mostra
  la schermata della password, il telefono lo scrive nel suo file
  (`chiedePassword`, con l'ora); appena si rientra la scritta sparisce. Nel file
  c'è anche `datiProtetti` (sì/no).
- Nient'altro cambia. Servizio notifiche: resta la 1.12. Presenze: resta la 1.11.
- Prove: 58 controlli (i 49 della 1.19 più 9 nuovi: «Esci» solo nella pagina
  nascosta, spunta «Resta collegato» fissa, file del telefono con l'attesa della
  password che compare e sparisce, nessuna password alla riapertura, dati
  protetti), 36 di sicurezza e 45 del giro con Presenze: tutti superati.

---

## Modifiche della versione 1.19

**Nuove regole per «insieme»** (decise dall'ufficio il 18 novembre 2026).

- **Stesso pullman**: come prima, più autisti nello stesso foglio di servizio.
- **Ognuno con il suo pullman**: fogli diversi che, letti dal **foglio di servizio
  completo** (il PDF, non più l'anteprima dell'itinerario), hanno:
  1. stesso cliente;
  2. stessi giorni;
  3. stessa ora di partenza;
  4. stessa prima tappa (il punto di carico);
  5. stesse destinazioni, cioè le altre tappe senza contare:
     - le fermate di carico in più all'inizio (tappe con l'orario **entro
       un'ora** dalla partenza, per esempio «ore 07:30 Coffa»);
     - le soste lungo il percorso;
     - la partenza per il rientro.
- Nelle tappe non contano gli orari, le maiuscole, gli accenti e la punteggiatura.
  Nei tour di più giorni si confronta il programma giorno per giorno.
- Due pullman che vanno in destinazioni diverse **non sono insieme**, anche se
  l'anteprima dell'itinerario è uguale. Con ora o punto di partenza diversi
  (per esempio l'Outlet dell'8 novembre) non sono insieme.
- Il telefono legge il PDF di un collega **solo** se il suo servizio ha stesso
  cliente, giorni e ora; non lo conserva: delle tappe tiene solo un codice.
  Il proprio PDF resta sul telefono come prima.
- Finché non riesce a leggere i PDF (per esempio senza rete) non dice «insieme».
- L'avviso «insieme» è solo nell'app (animazione e scritta «Con …» nella scheda
  del servizio): dal **servizio notifiche 1.12** la notifica del foglio nuovo non
  lo dice più.
- Prove: la regola sui testi veri dei fogli di novembre (Randazzo 8/11 insieme
  anche con il carico a Coffa; Ist. Comprensivo A. Amore 10/11 insieme; Comune
  1/11 Campo e Giummarra insieme, Accardi no; Comune 2/11 no; Outlet 8/11 no;
  tour e transfer), 13 controlli; 49 controlli nell'app con PDF di prova
  (destinazione diversa con la stessa anteprima, carico entro un'ora, fermata
  dopo più di un'ora, PDF dei colleghi non conservati, notifiche senza
  «insieme»), 36 di sicurezza e 45 del giro con Presenze: tutti superati.

---

## Modifiche della versione 1.18

- **Il telefono dice all'ufficio che versione ha.** Il file del telefono nella
  cartella Dropbox (`/telefoni/<telefono>.json`) ora contiene anche: la versione
  dell'app, l'ora dell'ultimo aggiornamento riuscito, l'ultimo invio all'ufficio,
  quante cose restano da inviare e l'ultimo problema (se c'è).
- Si scrive quando l'app si apre, dopo il primo aggiornamento riuscito (o dopo
  il primo problema) e di nuovo quando l'app torna davanti dopo almeno 3 ore.
- Serve alla **Diagnostica 1.1**: prima la versione si capiva solo dalle
  conferme dei riposi, che partono solo quando cambia qualcosa, e un telefono
  aggiornato poteva risultare «vecchio».
- **Contiene anche la 1.16 e la 1.17**, che su GitHub non erano mai state
  caricate (online c'era ancora la 1.15): animazione «insieme» senza il disegno
  del pullman e tutte le impostazioni nella pagina nascosta (6 tocchi su
  «Profilo»).
- Nient'altro cambia. Servizio notifiche: resta la 1.11. Presenze: resta la 1.11.
- Prove: 47 controlli (i 41 di «insieme» più 6 sul file del telefono: versione,
  aggiornamento riuscito, problema scritto e poi tolto, nessuna scrittura
  inutile, nuova apertura dopo 3 ore), 36 di sicurezza e 45 del giro con
  Presenze, tutti superati.

---

## Modifiche della versione 1.17

- **Impostazioni tutte nascoste.** Nella pagina «Impostazioni» (6 tocchi su
  «Profilo») ora ci sono: **Notifiche** (attivarle, avviso del servizio di
  domani con l'orario, notifica di prova, spegnerle), **Animazione di apertura**
  (dopo quanti minuti, «Guardala adesso»), **Lettura automatica degli
  scontrini** (chiave Gemini) e **Icona sulla schermata Home**.
- **Profilo visibile:** nome, una riga «Notifiche: attive» oppure «Notifiche:
  non attive · chiedi in ufficio» («bloccate dal telefono · chiedi in ufficio»
  se il telefono le blocca), collegamento con l'ufficio (con «Aggiorna e invia
  adesso»), intestazione per la fattura, Esci.
- Sui telefoni nuovi le notifiche le attiva chi prepara il telefono in ufficio,
  con i 6 tocchi.
- Il riquadro «Metti l'app sulla schermata Home» nella pagina Servizi resta: è
  un invito e apre direttamente le Impostazioni.
- Nient'altro cambia. Servizio notifiche: resta la 1.9. Presenze: resta la 1.11.
- Prove: 41 controlli (i 33 di «insieme» più 8 sul nuovo Profilo e sulle
  Impostazioni nascoste), 36 di sicurezza e 45 del giro con Presenze, tutti
  superati.

---

## Modifiche della versione 1.16

- Nell'animazione «insieme» non c'è più il disegno del pullman: restano i
  tesserini degli autisti (nome, cognome e posti del pullman), uniti da un
  trattino giallo. «Sullo stesso pullman» o «Ognuno con il suo pullman» lo dice
  la scritta sotto. La scena è più bassa, quindi tutto resta al centro.
- Nient'altro cambia. Servizio notifiche: resta la 1.9. Presenze: resta la 1.11.
- Prove: 33 controlli su «insieme» (compreso «niente disegno del pullman»),
  36 di sicurezza e 45 del giro con Presenze, tutti superati.

---

## Modifiche della versione 1.15

- Nell'animazione «insieme» i colleghi hanno **nome e cognome**: nella scritta
  grande («MARIO / DOMANI SEI INSIEME A / LUCA VERDI»; con più colleghi «PINO
  BIANCHI E UGO GIALLI», più piccola se è lunga), sui tesserini (nome e sotto il
  cognome; sul tuo «Tu» e sotto nome e cognome) e nella riga sotto («Pino
  Bianchi: 50 posti»).
- Il tuo nome in alto resta solo il nome, come nelle altre animazioni.
- Nient'altro cambia. Servizio notifiche: resta la 1.9. Presenze: resta la 1.11.
- Prove: 32 controlli su «insieme», 36 di sicurezza e 45 del giro con
  Presenze, tutti superati.

---

## Modifiche della versione 1.14

### Più autisti nello stesso servizio
Quando nell'Agenda Massimo mette più autisti sullo stesso servizio, il foglio
arriva già a tutti. Dalla 1.14 l'app riconosce due casi:
- **Stesso pullman**: più autisti nello stesso foglio (un solo pullman), come
  la gita a Cesarò dell'8 novembre con Lo Buglio e Calabrese.
- **Pullman separati**: fogli diversi con **stesso cliente, stessi giorni,
  stessa ora di partenza e stesso luogo di carico**, come le navette del
  Comune di Ragusa del 1° novembre. Il luogo di carico è la parte «da …»
  dell'itinerario («da ragusa x scicli» → Ragusa); se l'itinerario non comincia
  con «da», conta l'itinerario intero. Se un giorno l'Agenda manderà un campo
  `luogoCarico`, l'app userà quello.

### Animazione «insieme» (i tesserini)
- «MARIO / DOMANI SEI INSIEME A / LUCA» (con più colleghi «PINO E UGO»), con i
  tesserini degli autisti: collegati a un solo pullman se è lo stesso, ognuno
  con il suo pullman se sono separati. Sotto: «Sullo stesso pullman» con data,
  posti e targa, oppure «Ognuno con il suo pullman» con i posti di ciascuno.
- Compare **quando arriva il foglio** (con il giorno: «GIOVEDÌ 12 SEI INSIEME
  A») e **la sera prima** («DOMANI»), una volta ciascuna; se il foglio arriva
  proprio la sera prima, una volta sola. Si chiude **solo con OK**.
- Se arriva il foglio di un altro collega dello stesso servizio, ricompare con
  i nomi aggiornati (anche con l'app aperta).
- Ordine all'apertura: animazione di apertura, festa, riposo o rimessa di
  domani, «insieme», poi la domanda sulle crocette di ieri.
- Nelle schede dei servizi: «Con Luca Verdi · stesso pullman» oppure «Con Pino
  Bianchi · ognuno il suo pullman».
- Nella prova con i dati di esempio: Profilo › Animazioni › «Insieme».

### Busta spese con lo stesso pullman
- Scrive nella busta **solo il primo autista** dell'elenco dell'Agenda.
- Gli altri la vedono, aggiornata, con la scritta «La busta la gestisce …: tu
  puoi solo guardarla»: niente spese nuove, km, note o consegna. Il loro
  telefono non riscrive mai la busta.
- Con i pullman separati ognuno ha la sua busta, come prima.

### Dati sul telefono
Dei fogli degli altri autisti il telefono tiene solo quello che serve per
sapere chi è insieme: una chiave cifrata del servizio, i nomi degli autisti e
i posti del pullman (niente cliente né itinerario). Alla prima apertura della
1.14 i fogli degli altri si rileggono una volta.

### Prove fatte prima della consegna (1.14)
Con Dropbox e archivio simulati e due telefoni: 32 controlli sulle novità
(stesso pullman, pullman separati, luogo di carico o ora diversi esclusi,
animazione all'arrivo e la sera prima, solo con OK, collega aggiunto con l'app
aperta, schede, busta in sola lettura per il secondo autista, notifiche del
servizio 1.9, errore 520), più i 36 controlli di sicurezza e i 45 del giro con
l'app Presenze: tutti superati.

---

## Modifiche della versione 1.13

### 1. Tasto «OK» e conferma per l'ufficio
- Nelle animazioni del riposo e della rimessa di domani il tasto ora dice
  **«OK»** (prima «Va bene»). Nelle feste resta **«Grazie!»**.
- Riposo e rimessa si chiudono **solo con OK**: toccando lo schermo non si
  chiudono più. Le feste si chiudono anche toccando lo schermo, come prima.
- Quando l'autista preme OK, il telefono scrive in
  `/telefoni/visti/<autista>.json` il giorno, il tipo (`RI` riposo, `RM`
  rimessa) e l'ora; se non c'è campo lo manda appena torna. Il servizio
  notifiche 1.8 lo porta all'app Presenze 1.11, dove l'icona si colora.
- Il file si scrive anche vuoto alla prima apertura: così l'ufficio sa che quel
  telefono ha l'app 1.13 (per gli altri le icone in Presenze restano come prima).
- Se l'ufficio cambia il giorno (per esempio da riposo a rimessa), compare la
  nuova animazione e serve un nuovo OK.
- Si tengono le conferme degli ultimi 7 giorni e di quelli futuri.

### 2. Animazione di apertura
- Le tre frecce del pullman (arancio, rossa, rosso scuro) attraversano lo
  schermo, poi compaiono il logo, «AUTISTI» e **«BUON LAVORO»**. Dura circa
  2,5 secondi; toccando lo schermo si salta.
- Parte quando si apre l'app e quando ci si torna dopo un po' che non la si
  usa. I minuti si scelgono nel **Profilo › Animazione di apertura** (1, 2, 3,
  4, 5 o 10 minuti; **predefinito 3**); lì c'è anche «Guardala adesso».
- Non parte: entrando con la password (c'è già il pullman della schermata
  d'ingresso), tornando dalla fotocamera dello scontrino, sui telefoni con
  «riduci movimento» attivo.
- Dopo l'animazione di apertura arrivano, come prima, la festa del giorno e il
  riposo o la rimessa di domani. Il riposo di domani ricompare quando parte
  l'animazione di apertura (prima: dopo 5 minuti fissi).

### Prove fatte prima della consegna (1.13)
Giro completo con un archivio Supabase simulato, un Dropbox simulato, il
servizio notifiche (prima 1.7, poi aggiornato alla 1.8) e due telefoni:
45 controlli tutti superati (tasto OK, chiusura solo con OK, conferma inviata
con l'ora, icone grigie e colorate in Presenze, avviso, cambio da riposo a
rimessa, animazione di apertura con i minuti scelti, salto col tocco,
fotocamera, «riduci movimento», feste con «Grazie!», prova con i dati di
esempio). Più i 36 controlli di sicurezza della 1.12, tutti superati.

---

## Modifiche della versione 1.12 – sicurezza

Per l'autista non cambia niente nell'uso di tutti i giorni: fogli, busta, crocette,
notifiche e animazioni funzionano come nella 1.11. Il servizio notifiche su
Cloudflare resta alla **versione 1.7**.

### 1. Niente più istruzioni nascoste nei dati
I codici dei fogli e delle spese che arrivano da Dropbox vengono «ripuliti» prima
di essere mostrati: un foglio o una spesa manipolati non possono più far eseguire
istruzioni all'app (nella 1.11 potevano leggere la chiave di Dropbox del telefono).
Nelle immagini delle spese vanno solo le foto fatte dall'app.

### 2. Elenco dei siti permessi
In cima a `index.html` c'è la riga **Content-Security-Policy**: l'app può
collegarsi solo a Dropbox e a Google Gemini (lettura scontrini). Tutto il resto è
bloccato dal telefono.
**Se un giorno l'app deve usare un servizio nuovo, il suo indirizzo va aggiunto in
quella riga, dopo `connect-src`, altrimenti il telefono lo blocca.**

### 3. Carattere dentro l'app
Il carattere Archivo è dentro `index.html` (licenza in `vendor/LICENSE-archivo.txt`):
il telefono non contatta più Google Fonts a ogni apertura.

### 4. Sul telefono solo i fogli dell'autista
Prima ogni telefono teneva in memoria i fogli di servizio di **tutti** gli autisti
(clienti, itinerari, buste). Ora tiene solo i suoi. Di un tour passato a un altro
autista, se la busta era già iniziata, tiene solo numero della busta, mezzo e date
(per poter mandare le spese ancora in sospeso). Alla prima apertura della 1.12 i
fogli degli altri già salvati vengono tolti.

### 5. Link di collegamento diverso: controlli e conferma
- Se il telefono è già collegato e si apre un link diverso, l'app chiede conferma
  («Nuovo collegamento»; se il link è per un altro autista lo dice).
- Prima di usarlo controlla che sia della **stessa app Dropbox** e dello **stesso
  Dropbox dell'ufficio**; se no compare «Link non valido» e il telefono resta com'era.
- Prima del cambio manda all'ufficio quello che è rimasto sul telefono.
- **Stesso autista** (per esempio password dimenticata): spese, foto e crocette
  restano sul telefono; si sceglie solo una password nuova.
- **Altro autista**: se c'è qualcosa non ancora arrivato all'ufficio, l'app avvisa
  e serve un secondo tocco («Collega lo stesso»); poi i dati del vecchio autista
  vengono tolti e le sue notifiche spente su quel telefono.
- Il telefono si ricorda il Dropbox dell'ufficio (campo `acc` nel collegamento,
  letto da Dropbox al primo aggiornamento).
- Facoltativo: nel codice c'è la costante `APP_DROPBOX`. Se ci si scrive l'«App
  key» dell'app Dropbox dell'ufficio, l'app accetta solo link di quell'app anche
  sui telefoni nuovi.

### 6. Icona sulla schermata Home
Su Android il codice di collegamento non va più nell'indirizzo dell'icona (non
serve: l'icona usa la memoria di Chrome). Su iPhone resta, perché lì l'icona ha una
memoria separata da Safari.

### 7. Password
- Le password nuove devono avere almeno **6 caratteri** e non possono essere troppo
  facili (123456, tutte uguali, il proprio nome…). Le password già scelte restano valide.
- I tentativi sbagliati restano contati anche chiudendo e riaprendo l'app: dopo 5
  errori si aspetta 30 secondi, dopo 10 cinque minuti, dopo 15 mezz'ora.

### 8. Telefono bloccato dall'ufficio
Come prima: il telefono cancella collegamento, dati e foto non ancora inviate. È
voluto: serve quando un telefono viene perso o rubato.

### Restano da fare (servono l'Agenda e il servizio su Cloudflare)
- Il link/QR contiene ancora la chiave di Dropbox: chi lo copia può entrare nella
  cartella finché l'ufficio non blocca il telefono.
- La chiave di ogni telefono può leggere e scrivere tutta la cartella
  «Autisti La Terra», anche i dati degli altri autisti.
Soluzione prevista: il QR contiene un codice che vale una volta sola e il telefono
parla con il servizio su Cloudflare, non direttamente con Dropbox.

#### Da chiedere nella chat dell'Agenda
> L'app autisti 1.12 ripulisce (escape HTML) tutto quello che arriva da Dropbox.
> L'Agenda deve fare lo stesso con tutti i testi scritti dai telefoni prima di
> mostrarli: `spese.json` (righe: id, luogo, nota, autista, modificataDa; note),
> `letto_*.json` (autista), `telefoni/*.json` (autista, dispositivo),
> `telefoni/push/*.json`, `telefoni/pasti/*/*.json`. Un telefono può scrivere in
> tutta la cartella, quindi questi file non sono affidabili.

#### Prove fatte prima della consegna (1.12)
Con un Dropbox simulato e un telefono simulato, 36 controlli tutti superati:
foglio e spesa manipolati (nessuna istruzione eseguita), foglio di un altro
autista non salvato, PDF del foglio, invio di spese e «aperto», password corte o
facili rifiutate, attesa dopo 5 errori che resta riaprendo l'app, link nuovo per
lo stesso autista (spese conservate, vecchie notifiche spente), link di un'altra
app Dropbox e link verso un altro Dropbox (rifiutati), telefono passato a un altro
autista con spese non inviate (avviso, poi dati tolti), icona sulla Home su
Android e su iPhone, lettura dello scontrino con Gemini, telefono bloccato, prova
con i dati di esempio; nessun collegamento a siti non previsti, nessun errore.
In più: pulizia dei fogli degli altri salvati dalla 1.11 e blocco di un invio
verso un sito non permesso.

---

## Modifiche della versione 1.11

- Nelle animazioni del riposo la scritta grande ora è **«NOME DOMANI RIPOSO»**
  (prima era «RELAX»), in tutte le scene: inverno, primavera, estate, autunno
  e feste.
- Nei riquadri della pagina Servizi ora c'è scritto **«Oggi a riposo»** e
  **«Domani a riposo»** (prima «relax»).
- Nessun altro cambiamento: rimessa, feste, notifiche, Profilo e Impostazioni
  funzionano come nella 1.10.

## Modifiche della versione 1.10

### Profilo più semplice per i ragazzi
Nel Profilo dei telefoni collegati all'ufficio restano solo:
- il nome dell'autista;
- **Notifiche** (attivarle e scegliere l'orario dell'avviso del servizio di domani);
- **Collegamento con l'ufficio** (fogli ricevuti, ultimo invio, «Aggiorna e invia adesso»);
- **Intestazione per la fattura**;
- **Esci**.

### Impostazioni nascoste
Toccando **6 volte di fila** la scritta «Profilo» (entro 4 secondi) si apre la
pagina **Impostazioni**, con:
- la **chiave per la lettura degli scontrini** (Gemini): salva o togli;
- le istruzioni per l'**icona sulla schermata Home**.
In alto «‹ Profilo» torna indietro; cambiando pagina le Impostazioni si
richiudono. Con meno tocchi, o troppo lenti, non succede niente e non compare
nessun avviso. Il pulsante «Metti l'app sulla schermata Home» in Servizi apre
direttamente le istruzioni dentro Impostazioni.

Nella prova con i dati di esempio il Profilo resta come prima (con le
anteprime delle animazioni).

Prove: 9 controlli sul nuovo Profilo e tutte le prove delle versioni
precedenti. Il servizio notifiche resta alla **versione 1.7**.

---

## Modifiche della versione 1.9

### Il riposo cambia con le stagioni
L'animazione del riposo di domani («MARIO DOMANI RELAX») ha una scena diversa
secondo la stagione del giorno di riposo:
- ☃️ **inverno** (dicembre–febbraio): casetta di notte con la neve sul tetto, fiocchi
  che cadono, pupazzo di neve, camino che fuma;
- 🌷 **primavera** (marzo–maggio): casetta di giorno, sole, nuvole, fiori che
  ondeggiano, albero in fiore, farfalle;
- 🏖️ **estate** (giugno–agosto): amaca tra le palme, mare, sole, gabbiano;
- 🍂 **autunno** (settembre–novembre): casetta al tramonto, alberi arancioni,
  foglie che cadono.
Se il riposo cade in una festa, la scena è quella della festa (sotto c'è il nome
della festa). Anche i riquadri in cima a Servizi hanno i colori della stagione.

### Le feste
La **prima volta che l'autista apre l'app** in un giorno di festa compare
un'animazione di auguri a tutto schermo (pulsante «Grazie!»); poi in cima a
Servizi resta il riquadro degli auguri, che la fa rivedere.
- 25/12 **Natale** – albero con le lucine, stella, regali, neve;
- 26/12 **Santo Stefano** – capanna illuminata e stella cometa;
- 31/12 **San Silvestro** – «Buona fine e buon inizio», orologio che arriva a
  mezzanotte, fuochi sulla città;
- 1/1 **Capodanno** – «Buon anno» con l'anno nuovo, calici che brindano, fuochi,
  coriandoli;
- 6/1 **Befana** – la Befana sulla scopa davanti alla luna, calze appese;
- **Pasqua** (calcolata ogni anno) – uovo che si apre con il pulcino, colomba;
- 15/8 **Ferragosto** – ombrellone, anguria, pallone, mare;
- **San Giorgio** (23 aprile; si cambia con la costante SAN_GIORGIO nel codice)
  – il Duomo con i fuochi, le bandierine e le luminarie.
Se domani è riposo o rimessa: prima la festa, poi l'animazione di domani.
Riaprendo l'app lo stesso giorno la festa non si ripete.

### Prova con i dati di esempio
In Profilo › **Animazioni** ci sono i pulsanti per vedere tutte le scene: le 4
stagioni del riposo, la rimessa e le 8 feste.

Il servizio notifiche resta alla **versione 1.7**.

---

## Modifiche della versione 1.8

### Oggi e domani sono due giorni distinti
- In cima a **Servizi** ci sono due riquadri separati:
  - **oggi** riposo o rimessa → «Oggi relax» / «Oggi in rimessa», **senza data**
    e senza freccia (non si apre);
  - **domani** riposo o rimessa → «Domani relax» / «Domani in rimessa» con la
    data e la freccia: toccandolo si rivede l'animazione di domani.
- Se oggi è riposo o rimessa e oggi non ci sono servizi, la parte «Oggi – Oggi
  nessun servizio» non compare più (se c'è un foglio per oggi, resta).
- L'animazione a tutto schermo resta solo per domani.

### Servizio notifiche 1.7 (Cloudflare)
- Una notifica **per ogni giorno**: con oggi rimessa e domani riposo arrivano
  «🔧 Giorno in rimessa – …oggi…» e «🏡 Giorno di riposo – …domani…».
- Dalla 1.5: campanelli (Dropbox per l'Agenda, Supabase per le Presenze) per le
  notifiche in pochi secondi, lucchetto contro i doppioni, motivo dei rifiuti nel
  registro. Dalla 1.6: Lo Buglio/Lobuglio e Cascone Saro/Rosario abbinati.

---

## Modifiche della versione 1.7

### Il riposo compensativo è un riposo come gli altri
Per l'autista non c'è più differenza tra riposo e riposo compensativo:
- **una sola animazione per il riposo**: la casetta, con «MARIO DOMANI RELAX»
  e sotto «Domani sei a riposo» (tolta l'animazione dell'amaca e la frase
  «ti aspetta un altro po' di riposo»);
- la parola «compensativo» non compare più da nessuna parte nell'app
  dell'autista: riquadro in Servizi «Domani relax» / «Oggi relax», crocette del
  tour «riposo»;
- nella prova con i dati di esempio restano due pulsanti: Riposo e Rimessa.

Servizio notifiche su Cloudflare: **versione 1.4** – anche nelle notifiche il
compensativo è «🏡 Giorno di riposo … sei a riposo. Relax!»; se l'ufficio
cambia un riposo in compensativo (o il contrario) non parte nessuna notifica,
perché per l'autista non cambia niente.

---

## Modifiche della versione 1.6

### L'animazione parte solo per il giorno dopo
Per non creare confusione:
- **domani** riposo, riposo compensativo o rimessa → all'apertura dell'app parte
  l'animazione a tutto schermo («MARIO DOMANI RELAX», «MARIO DOMANI IN
  RIMESSA», «MARIO TI ASPETTA UN ALTRO PO' DI RIPOSO»);
- **oggi** riposo, riposo compensativo o rimessa → **nessuna animazione**: c'è
  solo il riquadro in cima a Servizi («Oggi in rimessa», «Oggi relax»…), che
  non si apre;
- oggi e domani tutti e due → riquadro «Oggi in rimessa · domani in rimessa» e
  animazione solo per domani; toccando il riquadro si rivede l'animazione di
  domani;
- tolta dall'animazione la riga «E domani: …».

Prove: 35 controlli sulle schermate di riposo e rimessa (compresi «solo oggi»,
«oggi e domani», riposo segnato con l'app aperta), più le prove di busta,
crocette e collegamento con le Presenze: tutte superate.

Servizio notifiche su Cloudflare: versione 1.3 (notifiche quando l'ufficio
segna, cambia o toglie un riposo, un compensativo o una rimessa).

---

## Modifiche della versione 1.5

### 1. Schermate di riposo, riposo compensativo e rimessa
Quando nell'app Presenze l'ufficio segna per un autista **Riposo**, **Riposo
compensativo** o **Rimessa**, l'app dell'autista lo mostra a tutto schermo con
un'animazione, il giorno prima e il giorno stesso:
- **Riposo** – casetta animata (fumo dal camino, finestre accese, luna, stelle,
  «z» che salgono): «MARIO DOMANI RELAX» / «MARIO OGGI RELAX».
- **Riposo compensativo** – amaca che dondola tra due palme, mare, sole e
  medaglia: «MARIO TI ASPETTA UN ALTRO PO' DI RIPOSO».
- **Rimessa** – capannone con l'insegna La Terra illuminata, la serranda si alza
  e il pullman entra: «MARIO DOMANI IN RIMESSA» / «MARIO OGGI IN RIMESSA».
- Il nome è quello dell'autista collegato. Sotto ci sono il giorno e la data.
- Compare **ogni volta che l'autista apre l'app**, quando la riapre dopo almeno
  5 minuti in un'altra app, e subito se l'ufficio segna il giorno mentre l'app è
  aperta. Si chiude con «Va bene» o toccando lo schermo.
- (1.5) Se oggi è rimessa e domani riposo, si vedeva oggi con la riga «E domani: relax» — cambiato nella 1.6.
- In cima a **Servizi** resta un riquadro («Domani relax», «Domani in
  rimessa»…) che riapre l'animazione.
- Nelle crocette del tour quel giorno è scritto «riposo», «riposo
  compensativo» o «in rimessa».
- **Malattia e lutto: nessuna animazione** e nessun motivo scritto (come prima:
  solo niente crocette).
- La domanda «Ieri non hai messo la crocetta» arriva dopo la chiusura
  dell'animazione.
- Nella prova con i dati di esempio, in Profilo › «Riposo e rimessa», tre
  pulsanti mostrano le tre schermate.

### 2. Il pullman delle animazioni è il due piani La Terra
Nella schermata d'ingresso e nella rimessa il pullman è disegnato come il due
piani della flotta: argento, finestre scure sui due piani, frecce arancio,
rossa e rosso scuro dietro, scritta La Terra al centro, tre assi.

### Servizio notifiche 1.2 (Cloudflare)
Prima scriveva per ogni giorno solo «no» (niente crocette). Ora per Riposo,
Riposo compensativo e Rimessa scrive il codice (RI, RC, RM) in
`/telefoni/presenze/<autista>.json`; per malattia e lutto continua a scrivere
solo «no», perché la cartella è leggibile da tutti i telefoni.
L'app 1.4 legge il nuovo file senza problemi.

### Prove fatte prima della consegna
- 29 controlli sulle nuove schermate (i tre tipi di giorno, oggi e domani,
  riapertura dell'app, ritorno dopo 5 minuti, riposo segnato con l'app aperta,
  malattia e lutto senza animazione, vecchio servizio con «no», telefono da
  360 px, tema scuro, prova con i dati di esempio);
- prova completa Presenze → servizio notifiche 1.2 → telefono;
- tutte le prove delle versioni precedenti, senza errori.

---

## Modifiche della versione 1.4

### 1. La busta si apre sempre, appena arriva il foglio
Prima il pulsante «Busta spese n. …» compariva solo **durante** il servizio:
un tour inviato il giorno prima (per esempio Memory Viaggi, busta n. 103)
arrivava con il foglio ma senza la busta. Adesso la busta si apre prima del
servizio, durante e dopo (fino alla consegna), ogni volta che il foglio ha la
busta e non è stato ritirato.
- **Scheda grande** (foglio nuovo, oggi, prossimo servizio): sotto «Apri il
  foglio di servizio» c'è sempre «Busta spese n. … · restano € …».
- **Schede piccole** di «Altri giorni»: sotto la scheda c'è una riga
  «Busta spese n. …» che apre la busta.
- **Foglio di servizio aperto**: sotto il foglio c'è il pulsante della busta.
  Nei giorni del servizio ci sono anche le crocette, e la busta sta sotto.
- **Spese e km anche prima della partenza**: nessun blocco legato alla data.
  La data proposta per una nuova spesa è sempre quella di oggi.

### 2. Cambio bus durante il tour
Nella busta, sotto i chilometri, c'è il pulsante **«+ Cambio bus durante il
tour»**.
- Bus 1 (quello del foglio): km all'inizio e km alla fine.
- Bus 2, 3…: targa o numero del bus (lo scrive l'autista), km all'inizio e
  km alla fine. Fino a 6 bus; un bus aggiunto per sbaglio si toglie con «Togli».
- Il totale dei km è la somma di tutti i bus. Un bus con i km di fine minori
  di quelli di inizio non entra nel totale.
- Alla consegna, se mancano i km di fine di qualche bus, l'app avvisa (si può
  consegnare lo stesso).
- Se il tour passa a un altro autista, bus e km restano nella busta.

**Cosa arriva all'Agenda** (file `spese.json`, collegamento versione 1):
- `kmPartenza` e `kmRientro` restano quelli del **Bus 1**, come prima;
- nuovi campi `bus` (elenco: numero, targa o mezzo, km di inizio e di fine) e
  `kmTotali`; l'Agenda 2.5 li ignora senza errori;
- per vederli subito, l'app aggiunge in fondo alle **note** della busta un
  riepilogo «— Cambio bus (scritto dall'app) —» con i km di ogni bus e il
  totale. Quando l'app rilegge la busta, questo riepilogo non viene ripetuto.

### Non cambiato
«Consegna la busta», busta riaperta dall'ufficio, crocette, notifiche, grafica,
file `spese.json` e `letto_*.json` come previsto dal foglio di collegamento con
l'Agenda.

#### Da chiedere nella chat dell'Agenda (facoltativo)
> L'app autisti 1.4 scrive in spese.json, quando c'è un cambio bus, i campi
> `bus: [{n, mezzo, kmPartenza, kmRientro}]` (n = 1 è il bus del foglio) e
> `kmTotali`. Mostrare nella scheda spese una tabella dei bus e usare
> `kmTotali` come «Km effettuati» quando c'è.

#### Prove fatte prima della consegna (1.4)
Con un Dropbox simulato e un telefono simulato, tutte superate:
- 22 controlli sulla busta e sul cambio bus (busta prima della partenza, data
  proposta, spese e km prima della partenza, totale km, bus aggiunto e tolto,
  consegna con km mancanti, busta consegnata bloccata, busta riaperta
  dall'ufficio, riga busta sulle schede piccole, foglio senza busta, foglio
  ritirato, niente fuori dallo schermo);
- foglio di oggi con crocette e busta insieme;
- tutte le prove delle versioni precedenti (collegamento, foglio, «Aperto
  dall'autista», busta e consegna, cambio autista, notifiche, crocette e
  collegamento con l'app Presenze);
- lettura dei file da parte del codice vero dell'Agenda 2.5.

---

## Versioni precedenti (in breve)


- **1.3** – Giorni di riposo dall'app Presenze (niente crocette né
  promemoria); crocette corrette dall'ufficio che tornano sul telefono; nome di
  chi scrive ogni spesa; crocette di un tour già iniziato che restano se il
  tour passa a un altro autista; correzione del blocco degli invii al telefono.
- **1.2** – «Crocette del tour» solo durante i tour; nei servizi di
  un giorno le crocette sono sotto il foglio; prossimo servizio sempre grande
  ed evidenziato; crocette solo nei giorni con un foglio.
- **1.1** – Notifiche (fogli nuovi, crocette alle 16, 17 e 18,
  servizio di domani all'ora scelta), con il servizio su Cloudflare.
- **1.0.x** – Collegamento con l'Agenda tramite la cartella Dropbox
  «Autisti La Terra», QR, password, PDF del foglio, busta, icona sulla Home,
  controllo del collegamento nel Profilo.
