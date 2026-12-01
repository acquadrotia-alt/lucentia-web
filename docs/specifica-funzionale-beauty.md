# Lucentia — Specifica funzionale del gestionale (per la versione «Beauty»)

Questo documento descrive **nel concreto** che cosa fa il gestionale Lucentia e come si comporta ogni funzione, con i dati che usa e le regole che applica. È scritto per chi deve **replicare le stesse funzioni dentro un altro software** (la versione «Beauty»): non parla di tecnologia, parla di comportamento. Dove serve, indica il nome del campo o del record così com'è oggi, perché il modello dei dati è parte del comportamento.

Convenzioni usate in tutto il documento:

- Gli **orari** sono minuti dalla mezzanotte (`startMin`, `endMin`: 9:30 = 570). Le **date** sono stringhe `AAAA-MM-GG`. I **giorni della settimana** sono 0 = domenica … 6 = sabato.
- Gli **importi** sono euro con due decimali; nella cassa fiscale si passano in centesimi.
- Ogni record ha un **id** univoco (stringa casuale); i clienti usano invece un **codice** numerico progressivo (`code`, parte da 10001).
- «Operatore/operatrice» = persona che lavora in agenda. «Cabina» = stanza o postazione (lettino, doccia solare…), anche con più unità uguali.
- «Modulo» = funzione attivabile per licenza (vedi §18). Ciò che non è segnato come modulo c'è sempre.

---

## 1. Perimetro e ruoli

Il gestionale serve un centro estetico o un salone di parrucchieri. Un'**installazione** è un salone: ha i suoi dati separati da tutti gli altri, il suo dominio, i suoi moduli e una licenza annuale con data di scadenza.

Ruoli:

| Ruolo | Chi è | Cosa può fare |
|---|---|---|
| **Titolare** (`azienda`) | Il proprietario o la reception | Tutto. |
| **Operatore** (`operatore`) | Un'operatrice con il suo accesso | Solo lettura della propria agenda; può timbrare per sé. |
| **Cliente online** | Un cliente registrato | Solo la propria area: prenotare, spostare/annullare, vedere punti e dati. |
| **Amministratore del portale** | Chi vende il software | Gestisce licenze, moduli, installazioni; non entra nei dati dei saloni. |

Stato della licenza: `attiva`, `scaduta`, `sospesa`. Con licenza non attiva il gestionale e il sito pubblico mostrano una pagina di manutenzione e **ogni scrittura è rifiutata**; i dati non si cancellano.

---

## 2. Concetti base e modello dei dati

I dati di un salone sono dieci «collezioni». Replicarle è il primo passo.

### 2.1 Configurazione (`config`)

- **Attività** (`branding`): nome, slogan, logo, colore principale, telefono, email, indirizzo.
- **Servizi** (`services[]`): `id`, `name`, `categoria` (testo libero, raggruppa listino e prenotazione), `durationMin`, `price`, `aliquota` IVA (vuota = quella predefinita della cassa), `points` (punti fedeltà, solo in modalità «per servizio»), `operatori[]` (chi può farlo), `online` (prenotabile online sì/no), `impegni[]` (le fasi, vedi §4.2).
- **Operatori** (`staff[]`): `id`, `name`, `role`, foto o avatar, `availability` (orari per giorno della settimana: `{1: [[540,780],[840,1140]], …}` = lunedì 9-13 e 14-19), `off[]` (assenze: `{id, from, to}`), `cabinaId` (cabina abituale). Nessun elenco di servizi sull'operatore: **chi fa cosa lo dichiara il servizio**. (Resta letto, per compatibilità, un vecchio `serviceIds[]` sull'operatore quando il servizio non dichiara nulla.)
- **Cabine** (`cabine[]`): `id`, `name`, `quantita` (quante unità uguali, default 1), `availability` (vuota = segue gli orari del salone), `off[]` (fermi).
- **Chiusure** (`closures[]`): periodi `{from, to}` in cui il salone è chiuso.
- **Preavviso** (`cancelHours`, default 6): ore prima dell'inizio entro cui un cliente può ancora spostare o annullare da solo.
- **Fidelity** (`loyalty`): `mode` = `flat` (1 punto per servizio svolto) o `perService` (i punti scritti su ogni servizio); `fromSales` (anche i prodotti danno punti, quelli scritti sul prodotto); `rewards[]` = premi `{id, points, label}`.
- **Marketing** (`marketing`): i tre testi dei messaggi WhatsApp (inattivi, per servizio, per prodotto) con segnaposto `{nome}`, `{cognome}`, `{nome_completo}`.
- **Prenotazione online** (`onlineBooking`): `mode` (`antivuoto` | `griglia` | `ottimizzata`), `leadHours` (preavviso minimo per prenotare, default 2), `horizonDays` (giorni in avanti, default 30), `paused` (sospesa), `senzaAccount` (si può prenotare senza account: default no).
- **Sito** (`sito`): testi, foto, orari, social, sezioni libere, dati legali (ragione sociale, P.IVA, CF, sede, email privacy, PEC, REA), mostra eventi / mostra catalogo, favicon.
- **Google** (`google`): firma, copia a me, automatismi (`confermaAutomatica`, `promemoriaGiornoPrima`, `promemoriaOraPrima`), `recensioni {attivo, link}`, modelli delle email (`modelli[tipo] {oggetto, testo}`).
- **Fatture** (`fatture`): dati della ditta (denominazione, P.IVA, CF, indirizzo, regime fiscale, aliquota o natura IVA, bollo), numerazione (`numerazione.prossimo[anno]`), pagamento predefinito, progressivo di invio.
- **Backup** (`backup`): `enabled`, `time` (backup in cartella a un orario), `scaricaAlPrimoAvvio` (default sì).

### 2.2 Appuntamenti (`bookings[]`)

`id`, `date`, `startMin`, `endMin`, `serviceIds[]`, `staffId` (operatore principale), `impegni[]` (le risorse occupate: `{tipo: "operatore"|"cabina", risorsaId, from, to}`), `clientCode`, `clientName`, `clientEmail`, `note`, `status` (vuoto = in programma; `done` svolto; `partial` acconto; `noshow` non presentato; `cancelled` annullato), `amount` (importo incassato), `saleId` (vendita collegata), `rt` (scontrino: `{fiscalDoc, nClose, data, matricola, simulato}`), `metodo` (`contanti` | `elettronico`), `fromOnline` (preso online), `daUtenti` (preso dal telefono, con l'id dell'operatore), `sovrapposto` (doppia prenotazione voluta), `packageUsed` (ha scalato una seduta di pacchetto), `emailInviate[]`, `gcal` (collegamento a Google Calendar), `fatturaId`/`fatturaNumero`, `annullatoDa`/`spostatoDa` (`cliente` quando lo fa il cliente dalla sua area), `createdAt`.

Regola di compatibilità importante: **un appuntamento senza `impegni` occupa `staffId` da `startMin` a `endMin`**; un servizio senza `impegni` vale «un operatore per tutta la durata». Così i dati vecchi continuano a funzionare.

### 2.3 Clienti (`clients[]`)

`code`, `name`, `firstName`, `lastName`, `phone`, `email`, `birthday`, `notes`, `allergies`, `conditions` (patologie), `card` (tessera), `bonusPoints`, `redeemedPoints`, `redemptions[]` (premi riscattati `{id, label, points, at}`), `packages[]` (pacchetti sedute `{id, serviceId, total, used, price, createdAt}`), `fatturazione {denominazione, piva, cf, indirizzo, civico, cap, comune, provincia, codiceDestinatario, pec}`, `accountEmail` + `accountDal` (account online collegato), `fromOnline`, `createdAt`.

### 2.4 Catalogo prodotti (`catalog`)

`categories[] {id, name}`, `scortaMin` (soglia globale sotto scorta, default 2), `products[] {id, name, description, descrizioneSito, marca, categoryId, foto, points, aliquota, fornitore, formats[] {id, label, price, costo, stock, scortaMin, aliquota}}`.

### 2.5 Vendite e movimenti (`sales[]`)

Un unico storico con `type`:

- `sale` — vendita: `ts`, `clientCode`, `clientName`, `items[] {productId, formatId, serviceId, bookingId, tipo ("servizio" per le righe di un appuntamento), name, label, price, qty, costo}`, `total`, `partial` (acconto), `metodo`, `staffId` («venduto da»), `rt` (scontrino), `ricevutaNonFiscale`, `resoId`/`annulloId`, `annullato`, `fatturaId`.
- `reso` e `annullo` — rettifiche fiscali con totale negativo e riferimento alla vendita.
- `load` — carico di magazzino: `fornitore`, `docTipo` (`ddt` | `fattura` | `scontrino` | `altro`), `docNumero`, `docData`, `note`, `items[] {…, qty, costo}`, `costoTotale`, `acquistoId` (dalla fattura del fornitore), `ordineId` (dall'ordine), `annullato`.
- `rettifica` — inventario: `motivo`, `items[] {…, qty (differenza), prima, dopo}`.
- `ordine` — ordine al fornitore (§10.4).

### 2.6 Buoni regalo (`vouchers[]`)

`id`, `code` (codice univoco leggibile), `tipo` (`valore` | `pacchetto`), `descrizione`, `prezzo`, `importo`/`residuo` (per i buoni a valore), `serviceId`/`sedute` (per i buoni pacchetto), `beneficiario`, `stato` (`assegnato`, `esaurito`), `utilizzi[]`, `creato`.

### 2.7 Eventi (`eventi[]`)

`id`, `titolo`, `descrizione`, `copertina`, `date`, `startMin`, `endMin`, `staffIds[]` (occupati), `dettagli[]`, `ospiti[]`, `cancellato`. Ogni evento ha una **pagina pubblica** sul sito.

### 2.8 Fatture (`fatture[]`) e fatture dei fornitori (`acquisti[]`)

Vedi §9.

### 2.9 Personale (`personale`)

Vedi §12.

### 2.10 Tabelle a parte (non nelle collezioni)

- `prenotazioni_online`: le prenotazioni fatte dal sito **prima** che il salone le importi in agenda (così una scrittura del salone non può cancellarle).
- `clienti_online` e sessioni dei clienti: gli account dei clienti (email unica per salone, password cifrata).
- `integrazioni`: segreti e chiavi monouso (token Google, credenziali Effatta, «email già mandata», token di recupero password, esito dell'ultimo giro).
- `registro`: il registro delle attività (§15).

---

## 3. Le aree di lavoro

All'accesso si vede una home con un riquadro per area, ognuno con un numero utile (appuntamenti di oggi, formati sotto scorta, clienti contattabili, dipendenti, scadenza licenza).

| Area | Sezioni | Modulo |
|---|---|---|
| **Banco** | Agenda · Clienti · Buoni · Vendita (cassa + storico + registratore) · Fatture | Vendita: `vendite`; Fatture: `fatture` |
| **Articoli** | Catalogo · Carichi · Magazzino · Ordini | `vendite` |
| **Marketing** | Messaggi · Statistiche | `marketing`, `statistiche` |
| **Gestione personale** | Fogli ore · Riepilogo del mese · Ferie e assenze · Dipendenti | sempre |
| **Impostazioni** | Attività · Servizi · Operatori e cabine · Sito e prenotazioni · Google · Fatture · Dati e backup · Licenza | — |

Nel programma della cassa (§8) si apre direttamente il Banco sulla Vendita e non si vedono le altre aree.

---

## 4. Agenda

### 4.1 Cosa mostra

- **Vista Elenco**: gli appuntamenti del giorno come schede (ora, cliente, servizi, operatore, stato), per 1 giorno, 3 giorni o settimana; filtro per operatore.
- **Vista Studio** (solo giorno): una griglia con **le ore in riga e le risorse in colonna** (operatori, cabine o entrambi). Un appuntamento compare in **ogni colonna che occupa**: un servizio a fasi è due blocchi con il vuoto della posa in mezzo. Blocchi sovrapposti nella stessa colonna si affiancano in corsie; una cabina con 3 unità mostra fino a 3 corsie.
- Le **prenotazioni online non ancora importate** compaiono come sovrapposizione «da confermare»: il titolare le importa (diventano appuntamenti veri) o le annulla.
- Gli **eventi** del salone compaiono nel giorno e occupano gli operatori coinvolti.
- Con Google Calendar: gli eventi nati su Google compaiono come «Da Google Calendar» e occupano l'operatore del loro calendario.

### 4.2 Servizi a fasi (il cuore del motore)

Un servizio può essere una **sequenza di impegni** su risorse diverse, ciascuno con `da` (minuti dall'inizio) e `durata`:

```
Colore      operatore posto 1  da 0   durata 10   (applicazione)
            operatore posto 1  da 50  durata 40   (risciacquo e piega) → fra 10 e 50 l'operatore è libero
Lampada     cabina "doccia solare"  da 0 durata 60 (nessun operatore)
Spa         operatore posto 1 0→60, operatore posto 2 170→180, cabina spa 0→180
```

Regole:

- `posto` numera gli operatori: stesso numero = stessa persona, numeri diversi = **persone diverse**.
- Chi può fare una fase: l'elenco `operatori` della fase, altrimenti quello del servizio, altrimenti (compatibilità) gli operatori che hanno quel servizio in `serviceIds`.
- Una fase di cabina senza `cabinaId` usa la **cabina abituale** dell'operatore assegnato.
- Durata totale del servizio = fine dell'ultimo impegno. Più servizi in un appuntamento si mettono **in fila** (il secondo parte alla fine del primo).
- L'assegnazione delle persone è **automatica**: il primo abilitato libero nell'ordine degli operatori; se la combinazione non sta in piedi si provano gli scambi di ruolo.

### 4.3 Quando un orario è libero (regole dure)

Per un candidato orario, servizio/i e (facoltativo) operatore scelto, l'appuntamento si può fare se:

1. il salone non è chiuso quel giorno (chiusure);
2. ogni fase di operatore cade dentro gli orari di lavoro dell'operatore quel giorno e l'operatore non è in assenza (`off`);
3. ogni fase di cabina cade negli orari della cabina (o del salone) e la cabina non è ferma;
4. nessuna fase si sovrappone a un impegno già esistente **sulla stessa risorsa**: per le cabine con `quantita > 1` conta il **picco** di sovrapposizioni (la seconda doccia è libera mentre la prima è occupata; solo quando tutte le unità sono prese l'orario è occupato);
5. per l'online: l'orario è almeno `leadHours` ore avanti rispetto ad adesso, entro `horizonDays` giorni, il servizio è prenotabile online e la prenotazione non è sospesa.

Gli impegni esistenti sono: appuntamenti non annullati (con i loro `impegni` o `staffId` + intervallo), prenotazioni online non ancora importate, eventi (ogni operatore coinvolto per tutto l'evento), eventi Google con operatore.

### 4.4 Prenotazione manuale (dal banco)

Scelta cliente (ricerca per nome, telefono, codice, tessera, o nuovo), servizi (più d'uno), operatore o «il primo libero», giorno, poi gli orari proposti ogni 15 minuti fra quelli liberi. Opzione **«Consenti sovrapposizione»**: propone anche gli orari già occupati, per fare di proposito una doppia prenotazione (segnata `sovrapposto`). Nota libera. Il banco **non è mai filtrato** dalle regole dell'online.

### 4.5 Apertura di un appuntamento

Si vedono: cliente (con **avvisi in rosso** per allergie, patologie e note), servizi e fasi con la linea del tempo per risorsa (anche i minuti «in posa o in attesa»), pacchetti del cliente per quei servizi, stato. Azioni:

- **Svolto** → chiede l'importo (precompilato con il listino) → stato `done`, `amount`; con la cassa fiscale chiede Contanti/Carta ed emette lo scontrino **prima** di registrare (§8).
- **Parziale** → acconto: stato `partial`, `amount` = acconto.
- **Non presentato**, **Annulla**, **Sposta** (nuovo giorno/orario con lo stesso motore), **Modifica**.
- Se il cliente ha un **pacchetto** per uno dei servizi, «Svolto»/«Parziale» scalano una seduta (una sola volta, `packageUsed`).
- **Email** (modulo Google): manda conferma o promemoria a mano, registrato in `emailInviate`.
- **Emetti fattura** (modulo Fatture): apre una fattura precompilata.
- **WhatsApp / chiama**.

### 4.6 Eventi

Serate, corsi, open day: titolo, descrizione, copertina, data e orario, operatori coinvolti, dettagli e ospiti. Occupano gli operatori in agenda e nell'online. Hanno una **pagina pubblica** (`/evento/:id`) con link condivisibile; compaiono sul sito e nella pagina di prenotazione, se abilitato.

### 4.7 Google Calendar (modulo Google)

Ogni operatore si abbina a un calendario Google esistente. Gli appuntamenti da 7 giorni fa in avanti vengono scritti su Google (creati, aggiornati, spostati di calendario se cambia operatore, cancellati se annullati); ogni 2 minuti si legge Google e si applicano spostamenti e cancellazioni fatti lì. Feed iCalendar in sola lettura con codice segreto per telefono e Outlook.

---

## 5. Prenotazione online (modulo `online`) e area clienti

### 5.1 La pagina di prenotazione

Su `/prenota` (o `/?prenota=<salone>` sul portale). Mostra marchio, contatti, e i passi: **servizio** (raggruppati per categoria, con durata e prezzo), **operatore** (solo se più d'uno può farlo e il servizio non è «solo cabina»), **giorno e orario**, **dati** (nome, telefono, email, nota, consenso privacy obbligatorio). Dal sito si arriva con il servizio già scelto (`?servizio=ID`).

### 5.2 I tre modi di proporre gli orari

Vale **solo** per l'online. Per ogni giorno:

- **Anti-vuoto** (default): solo il **primo orario di ogni segmento libero** (subito dopo l'ultimo appuntamento, o all'apertura). Non lascia buchi.
- **Griglia**: ogni orario libero a passi di 15 minuti.
- **Ottimizzata**: parte dai candidati della griglia **più i bordi dei buchi liberi di ogni risorsa** (un buco che inizia alle 10:40 va riempito alle 10:40, non alle 10:45); per ciascuno simula l'inserimento e tiene solo i «puliti»: attaccati a qualcosa almeno da un lato e che **non lasciano un buco più corto del servizio online più breve**. Con più risorse conta la peggiore. Se in un segmento libero nessun orario è pulito, si tengono comunque i migliori, così lo spazio non sparisce. A parità di orario si sceglie l'operatore meglio piazzato.

Alla **conferma** si ricontrolla l'orario senza il filtro di qualità (serve solo a evitare la doppia prenotazione): se non è più libero, errore «orario non più disponibile».

### 5.3 Cosa succede alla conferma

Si crea una **prenotazione online** (tabella separata) con risorse assegnate; il cliente si collega per account, altrimenti per **telefono normalizzato** (solo cifre), altrimenti nasce una scheda cliente nuova (`fromOnline`). Parte subito l'email di conferma (§6). In agenda compare «da confermare»: il titolare la **importa** (diventa un appuntamento `fromOnline`) o la annulla.

### 5.4 Account del cliente

- **Registrazione** (`/registrazione`, link dato dal salone, non pubblicato): nome, cognome, telefono, email, password (≥ 6), consenso. L'account si collega alla scheda cliente per email, poi per telefono, altrimenti ne crea una. Email di benvenuto con riepilogo dati **e password** (scelta del titolare).
- **Accesso** con email e password; «Password dimenticata?» manda un link che vale un'ora e apre la scelta della nuova password (poi si è già dentro).
- Senza account **non si prenota** (nota: «per la prima prenotazione contatta il salone»), salvo che il salone abbia acceso «senza account».
- **Area cliente** («Ciao Anna: la tua area»): appuntamenti futuri (anche quelli presi al banco), storico, punti e premi, dati.
  - **Sposta** / **Annulla**: sempre per le prenotazioni online; per gli appuntamenti presi al banco solo se non hanno ancora uno stato e manca **almeno `cancelHours` ore** all'inizio; lo spostamento solo se l'appuntamento ha un solo servizio ed è prenotabile online (altrimenti «contatta il salone»). L'annullo scrive `status: cancelled`, `annullatoDa: cliente`; lo spostamento ricalcola risorse e scrive `spostatoDa`, `spostatoDal`.
  - **«Ripeti l'ultimo»**: l'ultimo appuntamento passato con un servizio prenotabile online: apre la prenotazione con servizio e operatrice già selezionati.
  - **Dati**: cambio telefono; cambio email e password con la password attuale (l'email cambia anche sulla scheda).
- Ogni azione del cliente finisce nel registro delle attività.

---

## 6. Email automatiche (modulo Google con Gmail collegato)

Partono dalla casella Gmail del salone e restano nelle sue «Inviate». Ogni tipo ha oggetto e testo personalizzabili con segnaposto: `{cliente} {nome} {cognome} {data} {ora} {fine} {servizi} {operatore} {conOperatore} {salone} {telefono} {telefonoFrase} {indirizzo} {indirizzoFrase} {linkPrenota}` più `{linkRecensione}`, `{email} {password}`, `{linkReset}` dove servono. Firma in fondo.

| Tipo | Regola di invio | Una sola volta |
|---|---|---|
| **Conferma** | Online: subito. Banco/telefono: al primo giro, se l'appuntamento è stato creato nelle ultime 48 ore ed è futuro. | per appuntamento |
| **Promemoria** | Alle 19:00 (ora di Roma) del giorno prima; se il giro passa dopo, fino a un'ora prima dell'inizio. | per appuntamento |
| **Un'ora prima** | Quando mancano ≤ 60 minuti all'inizio, se non è già passato. | per appuntamento |
| **Recensione** | Dopo il **primo** appuntamento svolto o parziale del cliente (finito negli ultimi 3 giorni), se è acceso e c'è il link. | **per cliente (email)** |
| **Benvenuto** | Alla registrazione. | — |
| **Recupero password** | Su richiesta. | — |

Il giro passa **ogni 10 minuti** e non più di una volta al minuto; gli appuntamenti annullati o non presentati non ricevono niente; l'email del cliente è quella sull'appuntamento, altrimenti quella della scheda. Ogni invio riuscito è memorizzato (chiave «già mandata»), un invio fallito si riprova al giro dopo. Ogni automatismo si accende o spegne singolarmente.

---

## 7. Clienti, fidelity, pacchetti, buoni

### 7.1 Scheda cliente

Ricerca per nome, telefono, codice, tessera. Scheda con dati, **avvisi salute** (modulo Allergeni: allergie, patologie, note; mostrate in rosso aprendo l'appuntamento), storico appuntamenti e acquisti, tessera stampabile, dati di fatturazione, account online, punti e pacchetti. Stampa della scheda.

### 7.2 Punti fedeltà (modulo Fidelity)

Il saldo è **calcolato**, non memorizzato: `punti dai servizi + punti dai prodotti + bonus − riscattati`.

- Servizi: per ogni appuntamento `done` o `partial` del cliente, 1 punto per servizio (modo `flat`) oppure i punti scritti sul servizio (modo `perService`).
- Prodotti (se `fromSales`): per ogni vendita del cliente, i punti del prodotto × quantità.
- `bonusPoints` (aggiunti a mano) e `redeemedPoints` (scalati ai riscatti).
- **Premi**: soglie `{points, label}`; dal cliente si riscatta un premio raggiunto (si scalano i punti, resta in `redemptions`). Il cliente vede saldo e premi dalla sua area, ma riscatta in salone.

### 7.3 Pacchetti sedute (modulo Pacchetti)

Sul cliente: `{serviceId, total, used, price}`. Si vendono dalla scheda (o in cassa); ogni appuntamento svolto con quel servizio scala **una** seduta, una volta sola. Si vedono le sedute residue nella scheda, nell'appuntamento e nell'app del telefono.

### 7.4 Buoni regalo

Due tipi: **a valore** (importo, residuo scalabile in più volte: «Tutto» o un importo) e **a pacchetto** (N sedute di un servizio). Codice univoco, beneficiario, stato, storico utilizzi, stampa elegante. Un buono si vende in cassa come riga.

---

## 8. Vendita: cassa, storico, cassa fiscale

### 8.1 La cassa (modulo Vendite)

- **Carrello**: prodotti per categoria e ricerca, con formati e giacenza; non si vende oltre la giacenza. Righe di **servizio** quando si porta in cassa un appuntamento (tasto **Appuntamento**: entra ogni servizio come riga col prezzo di listino o con l'importo concordato, modificabile; alla conferma l'appuntamento diventa `done` o `partial` con `amount`, `saleId`, scontrino). Buoni e pacchetti vendibili.
- **Cliente** facoltativo (ricerca o nuovo), **Venduto da** (operatore, ricordato sul dispositivo), punti generati.
- Conferma: **Totale** (vendita) o **Parziale** (acconto, `partial: true`); un accesso «ridotto» può nascondere i parziali.
- Alla conferma: le giacenze scalano, nasce il record `sale` con il **costo** di ogni riga **fissato al momento della vendita** (per il margine), e lo scontrino di riepilogo si stampa dal browser.

### 8.2 Storico

Ogni vendita con data, totale, pezzi, cliente, scontrino, metodo, stato; incasso di oggi. Azioni: ristampa, **fattura** (modulo Fatture), reso e annullo (vedi 8.3), ricevuta non fiscale per i parziali. Carichi, rettifiche e ordini **non** compaiono qui.

### 8.3 Cassa fiscale (programma Lucentia Cassa, registratore Custom RT)

Comportamenti da replicare se si vuole lo scontrino fiscale:

- I tasti al posto di «Totale» sono **Contanti** e **Carta / POS**. La vendita si registra **solo dopo che il registratore conferma** lo scontrino (numero, chiusura Z, data, matricola). Se il registratore rifiuta, non si registra nulla; se non risponde, si rileggono i contatori per capire se lo scontrino è uscito e si chiede all'operatore cosa fare (evita doppioni e vendite perse).
- Righe dello scontrino: descrizione ASCII max 22/42 caratteri, prezzo in centesimi, **reparto** scelto dall'aliquota (o dalla categoria del prodotto), pagamento contanti o elettronico; messaggio di cortesia.
- **Reso** (quantità per riga) e **Annullo** di uno scontrino: documenti di rettifica che citano lo scontrino originale; nello storico nascono record `reso`/`annullo` con totale negativo.
- Dal menù Registratore: verifica collegamento, lettura X, **chiusura Z** (con conferma, obbligatoria a fine giornata), stato invio corrispettivi, apri cassetto, ristampa ultimo, annulla documento aperto.
- **Parziale** = acconto senza scontrino: stampa una **ricevuta non fiscale** su stampante termica ESC/POS 80 mm (intestazione, righe, totale, «Resta da pagare», «DOCUMENTO NON FISCALE»); si ristampa dallo storico.
- Impostazioni del tecnico (password): indirizzo del gestionale, IP/matricola/porta del registratore, reparti e aliquote, codici pagamento, messaggio, stampante non fiscale, **simulazione** (nessun comando al registratore, risposte finte).

---

## 9. Fatture elettroniche (modulo Fatture)

- **Dati della ditta**: denominazione, P.IVA, CF, indirizzo, regime (ordinario, forfettario…), aliquota predefinita o natura IVA (per i regimi senza IVA, con riferimento normativo), bollo virtuale sopra 77,47 € senza IVA.
- **Fattura**: tipo (fattura o nota di credito), numero (progressivo **per anno**, proposto in automatico), data, cliente con dati di fatturazione (P.IVA o CF, indirizzo, codice destinatario o PEC), righe (descrizione, quantità, prezzo inserito **IVA inclusa** e memorizzato netto, sconto %, aliquota), pagamento, causale, fatture collegate. Totali per aliquota, imposta, bollo, totale.
- Nasce da una vendita, da un appuntamento svolto o da zero; **controlli** prima dell'invio (cosa manca).
- Esportazione **XML FatturaPA 1.2.1** (nome file `IT<piva>_<progressivo>.xml`).
- **Invio allo SDI tramite Effatta** (credenziali salvate sul server): un solo invio; poi lo stato (`consegnata`, `scartata`, `mancata consegna`, `decorrenza termini`…) si aggiorna da solo ogni 2 ore finché non è definitivo. Una fattura inviata non si modifica: si fa una nota di credito. Una scartata si corregge e si reinvia.
- **Fatture dei fornitori**: scaricate da Effatta ogni ora (mese corrente e precedente, senza doppioni, solo quelle in cui il salone è il destinatario), con righe, riepilogo per aliquota, scadenza; si segnano pagate; diventano **carichi** di magazzino.
- **Riepilogo IVA**: per mese, trimestre o anno: emesse e ricevute raggruppate per aliquota (imponibile, imposta), note di credito in negativo, IVA a debito, a credito, saldo; CSV. Non include gli scontrini.

---

## 10. Articoli: catalogo, carichi, magazzino, ordini (modulo Vendite)

### 10.1 Catalogo

Categorie; prodotti con descrizione interna e **descrizione per il sito**, marca, foto, punti, aliquota, fornitore; formati con prezzo, **costo**, giacenza, scorta minima propria (altrimenti quella globale). «Sotto scorta» = giacenza ≤ soglia.

### 10.2 Carichi

Ogni rifornimento è un **documento**: fornitore (con suggerimenti), tipo (bolla/DDT, fattura, scontrino, altro), numero, data, note, righe con quantità e costo (precompilato dal formato). Registrarlo alza le giacenze; annullarlo le abbassa e lo segna annullato. Dal modulo Fatture, «Registra il carico» da una fattura del fornitore non ancora caricata (righe della fattura mostrate per riferimento).

### 10.3 Magazzino

Tabella di tutte le referenze: giacenza, scorta minima, prezzo, costo, valore al prezzo e al costo, ultimo carico; filtri sotto scorta / esauriti, categoria, ricerca; ordinamenti; **rettifica** (giacenza reale + motivo → record `rettifica` con prima/dopo); CSV; «Azzera giacenze» dalle impostazioni (protetto).

### 10.4 Ordini ai fornitori

Record `ordine`: fornitore, email, note, righe (prodotto, formato, quantità, costo), stato `bozza` → `inviato` → `ricevuto`, o `annullato`. **Proposta dal sotto scorta**: per ogni formato sotto soglia, quantità = `max(1, max(soglia×2, soglia+1) − giacenza)`. Invio: email al fornitore dalla casella del salone (modulo Google) con l'elenco delle righe e i dati di consegna, oppure link mailto, oppure stampa; «Segna come inviato». **Ricevi la merce**: crea un carico `load` con `ordineId`, alza le giacenze, segna l'ordine ricevuto (le differenze si correggono con una rettifica).

---

## 11. Marketing e statistiche

### 11.1 Messaggi WhatsApp (modulo Marketing)

Elenco dei clienti con telefono, filtrabile per: **inattivi da N giorni** (ultima visita = ultimo appuntamento o acquisto), **hanno fatto un servizio**, **hanno comprato un prodotto**. Per ogni cliente un link WhatsApp con il messaggio del filtro già compilato (segnaposto nome/cognome). I tre testi sono modificabili.

### 11.2 Statistiche (modulo Statistiche)

Periodo: 30 giorni, 90 giorni, tutto.

- **Cruscotto della settimana** (lunedì→domenica, con frecce): incasso (servizi svolti/parziali: `amount` o listino; prodotti: vendite), appuntamenti (esclusi annullati) con svolti/online/annullati, **occupazione** = minuti impegnati / minuti disponibili (disponibili = orari di lavoro meno assenze e chiusure; impegnati = fasi di operatore degli appuntamenti non annullati e non no-show, sovrapposizioni fuse), clienti distinti con **nuovi** (prima visita in settimana) e abituali, no-show e tasso; per giorno e **per operatrice** (appuntamenti, incasso, ore, %); **confronto con la settimana prima**; CSV.
- **Costo del venduto**: per prodotto pezzi, ricavo, costo (dalla riga di vendita, altrimenti dal formato), margine e margine %; totale; conteggio dei pezzi senza costo.
- Incassi servizi e prodotti mese per mese (ultimi 6), servizi più richiesti, prodotti più venduti, fasce orarie, clienti più attivi, buoni regalo (incasso, a valore/pacchetto).

---

## 12. Gestione personale

Collezione `personale`: `dipendenti[]` (gli operatori dell'agenda compaiono da soli; si aggiungono a mano quelli fuori agenda), `ore[dipId][data] = {tipo, entrata, uscita, pausa, note, timbrato}`, `assenze[dipId][] = {id, dal, al, tipo, note}`, `consulente {nome, email, oggetto}`, `invii[]`.

Per dipendente: mansione, ore a settimana, **ore al giorno** (oltre = straordinario), giorni lavorativi, matricola, note per il consulente, in forza sì/no, **provvigioni** % su servizi e su prodotti (solo per chi lavora in agenda).

- **Fogli ore** mensili: per ogni giorno tipo (lavoro, riposo, ferie, permesso, malattia, festivo, altro), entrata, uscita, pausa in minuti → ore lavorate = uscita − entrata − pausa; ordinarie fino alle ore al giorno, il resto straordinario. «Compila dagli orari» riempie i giorni vuoti dagli orari dell'operatore (riposo dove non lavora). Totali del mese: giorni, ore, ordinarie, straordinari, ferie, permessi, malattia. Stampa/PDF, CSV, **invio al consulente** via email con CSV e HTML allegati (modulo Google), con memoria degli invii.
- **Timbrature** dal telefono (§14): scrivono entrata e uscita di oggi nel foglio (segnate `timbrato`); entrata due volte o uscita senza entrata sono rifiutate; il titolare può correggere a mano.
- **Ferie e assenze** pianificate per periodo: contano nel foglio ore finché non si scrive altro; per gli operatori dell'agenda il periodo finisce anche nelle loro assenze (`off`), quindi blocca agenda e online. Elenco delle prossime assenze di tutti.
- **Riepilogo del mese** per tutti i dipendenti, con la colonna **provvigioni**: % servizi × incasso degli appuntamenti svolti/parziali con quell'operatore nel mese + % prodotti × vendite con «venduto da» quell'operatore.

---

## 13. Sito del salone (installazione sul proprio dominio)

Pagine: home, servizi (listino per categoria con durata e prezzo e tasto «Prenota» sul servizio), team (operatori con foto/ruolo), eventi, prodotti (catalogo con «disponibile»), contatti, privacy, cookie, note legali (generate dai dati legali). Marchio: logo, logo esteso, favicon, colori e caratteri; foto, testi, orari, social, sezioni libere. Ottimizzato per i motori (titoli, descrizioni, Open Graph, dati strutturati BeautySalon, sitemap, robots; tutto `noindex` se la licenza non è attiva). Tutto si modifica dal gestionale.

---

## 14. L'app per il telefono delle operatrici (`/utenti`)

Con l'accesso del salone (o quello di operatore, in sola lettura). Si sceglie **chi si è** (ricordato sul telefono). Poi:

- **La mia agenda**: 7 giorni in striscia con il numero di appuntamenti, elenco del giorno, eventi; tocco → scheda.
- **Scheda appuntamento**: l'appuntamento in corso adesso (altrimenti il prossimo, altrimenti l'ultimo di oggi), con servizi e fasi, note, prenotazione online, **avvisi salute** in rosso, pacchetti, chiamata, WhatsApp, email.
- **Nuovo appuntamento** in quattro passi: cliente (ricerca o nuova con nome, telefono, email), servizi (più d'uno, durata totale), operatore (sé stessa, un'altra, o «il primo libero»), orario (dal motore, da oggi); salva segnando `daUtenti`.
- **Timbra**: ora corrente, entrata/uscita di oggi, un bottone per volta.

Quello che si fa dal telefono compare al banco entro un minuto, e viceversa (§16).

---

## 15. Impostazioni, backup, registro

- **Attività**: dati, logo, colori, listino PDF col logo, zona ripristino protetta da password (azzera punti, azzera vendite e appuntamenti, ripristino totale).
- **Servizi**: elenco con categoria, durata, prezzo, IVA, chi lo fa, online, e l'**editor delle fasi** (righe operatore/cabina con `da` e `durata`, riordinabili, barra riassuntiva).
- **Operatori e cabine**: orari per giorno, assenze, foto/avatar, cabina abituale; cabine con quantità e orari; **accessi operatore** (email e password, limitati dal livello di licenza: 1, fino a 3, illimitati).
- **Sito e prenotazioni**: regole dell'online, link di prenotazione e di registrazione, sospensione, «senza account», contenuti e dati legali del sito.
- **Google** e **Fatture**: collegamenti, modelli, automatismi, credenziali.
- **Dati e backup**: esporta/importa backup (JSON completo, senza licenza); backup automatico in una cartella del PC a un orario; **backup scaricato al primo avvio del giorno** dal computer (non dal telefono né dalla cassa); **registro delle attività**: `quando, chi, da dove (gestionale/cassa/telefono/cliente), tipo (accesso, dati, impostazioni, cassa, fatture, backup, personale, cliente), testo, dettagli`; voci uguali e ravvicinate si fondono con un contatore; 180 giorni; filtri e CSV. Scrivono nel registro: accessi, ogni salvataggio (con i record toccati), impostazioni, scontrini, fatture, backup, timbrature, azioni dei clienti.
- **Licenza**: stato, scadenza, moduli attivi, «Verifica ora».

---

## 16. Più dispositivi insieme e lavoro senza rete

Regole che un'implementazione deve rispettare per non perdere lavoro:

1. **Salvataggio per singolo record** per appuntamenti, clienti, vendite, buoni, eventi, fatture: si manda solo ciò che è cambiato (`upsert` di record interi per id/codice, `delete` di id), e il server lo applica rileggendo l'elenco attuale. Configurazione, catalogo e personale si salvano per intero.
2. **Fusione a tre vie** ogni minuto e al ritorno sulla finestra: per ogni record si confrontano base (ultima versione nota del server), locale e server: cambiato altrove e intatto qui → arriva; modificato qui e non ancora salvato → resta il locale; cancellato altrove e intatto qui → sparisce; nuovo altrove → arriva. Le timbrature arrivate dal telefono entrano nei fogli ore salvo correzioni a mano.
3. **Coda offline**: un salvataggio fallito per rete resta in coda (nell'ordine) e riparte da solo al ritorno della linea; una spia lo dice. Un salvataggio rifiutato dal server (licenza, errore) non resta in coda.
4. **Cassa senza rete**: il programma della cassa tiene una copia locale (configurazione, catalogo, clienti, buoni, 7 giorni di appuntamenti, 400 vendite); senza rete si apre da lì con un avviso, emette scontrini (il registratore è in rete locale), accoda le vendite; al ritorno della rete svuota la coda e ricarica.
5. Un **accesso operatore** non scrive mai (solo lettura; timbratura a parte).

---

## 17. Sicurezza e dati

- Login email + password (cifrata con PBKDF2), sessione in cookie protetto 30 giorni; clienti con sessione separata di 90 giorni.
- Ogni dato è filtrato per salone **sul server**; il browser non è mai creduto.
- Segreti delle integrazioni (Google, Effatta, token) mai nel browser.
- Licenza: controllata dal portale a ogni richiesta (con memoria di 6 ore; se il portale non risponde l'ultima risposta buona vale 7 giorni); scaduta o sospesa → manutenzione, nessuna scrittura.
- Backup esportabile in qualsiasi momento; i dati sono del salone.

---

## 18. Moduli e licenza

| Modulo | Chiave | Accende |
|---|---|---|
| Fidelity & premi | `fidelity` | §7.2 |
| Vendite (cassa, articoli, ordini, costo del venduto) | `vendite` | §8, §10, parte di §11.2 |
| Statistiche | `statistiche` | §11.2 |
| Marketing WhatsApp | `marketing` | §11.1 |
| Allergeni & patologie | `allergeni` | avvisi salute |
| Pacchetti sedute | `pacchetti` | §7.3 |
| Prenotazioni online | `online` | §5 |
| Gmail & Google Calendar | `google` | §4.7, §6, email di ordini e fogli ore |
| Fatture elettroniche | `fatture` | §9 |
| Livello operatori | `op3`, `opinf` (default 1) | quanti accessi operatore |
| Su misura | chiavi proprie dell'installazione | viste e sezioni aggiuntive |

Sempre inclusi: agenda, clienti, buoni, eventi, app del telefono, gestione personale, listino PDF, backup, registro.

---

## 19. Ordine consigliato per replicare in «Beauty»

1. Modello dati (§2) e motore di disponibilità (§4.2-4.3): è il pezzo da cui dipende tutto il resto.
2. Agenda con viste, stati e prenotazione manuale (§4), clienti con avvisi (§7.1).
3. Cassa e storico con costo fissato sulla riga (§8.1-8.2), catalogo e magazzino (§10.1-10.3).
4. Fidelity, pacchetti, buoni (§7).
5. Prenotazione online con i tre modi e l'account cliente (§5), email automatiche (§6).
6. Cassa fiscale e ricevute non fiscali (§8.3).
7. Fatture e riepilogo IVA (§9), ordini ai fornitori (§10.4).
8. Statistiche e cruscotto (§11), gestione personale (§12), app del telefono (§14).
9. Salvataggi per record, fusione, coda offline, registro, backup (§15-16).

Ogni punto è autonomo rispetto ai successivi: si può consegnare a tappe.
