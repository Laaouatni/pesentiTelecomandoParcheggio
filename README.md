# pesentiTelecomandoParcheggio
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/pesentiTelecomandoParcheggio)

> ⚠️ this repo is part of a group of repo that connect together so use to have a better understanding of the system before seeing this repo: https://github.com/Laaouatni/pesentiSmartParkingSystem

Interfaccia web per comandare i cancelli d'ingresso e d'uscita del sistema di
parcheggio Pesenti. È una pagina HTML, CSS e JavaScript che si collega al
middleware WebSocket, mostra lo stato dei due cancelli con pulsanti e immagini
e invia i comandi testuali `ingresso:0/1` e `uscita:0/1`.

Il telecomando non controlla direttamente i servomotori: comunica con il server
WebSocket, che propaga i messaggi agli altri client, incluso il firmware ESP32.
La pagina può essere aperta da un browser di computer o smartphone.

## Ruolo nel sistema

```mermaid
flowchart LR
    Remote["Telecomando web<br/>HTML, CSS, JavaScript"] -->|"ingresso:1 / uscita:0"| Relay["Middleware WebSocket"]
    Relay -->|"comando propagato"| ESP["ESP32"]
    ESP -->|"movimento servo"| Gate["Cancello ingresso / uscita"]
    Camera["App camera"] -->|"cancelloCameraInput:1,0"| Relay
    Relay --> Remote
```

Il telecomando ha due responsabilità:

1. permettere l'apertura e la chiusura manuale dei cancelli;
2. rispondere agli avvisi inviati dalla camera per aprire automaticamente il
   cancello interessato e richiuderlo dopo due secondi.

### Componenti correlati

- [Client ESP32](https://github.com/Laaouatni/pesentiEsp32ClientParcheggio)
- [Middleware WebSocket Node.js](https://github.com/Laaouatni/pesentiNodeJsWsMiddleware)
- [Applicazione camera](https://github.com/Laaouatni/pesentiCameraParcheggioApp)
- [Repository contenitore del sistema](https://github.com/Laaouatni/pesentiSmartParkingSystem)

## Struttura del repository

```text
.
├── index.html
├── script.js
├── style.css
├── imgs/
│   ├── barraClose.jpg
│   └── barraOpen.jpg
└── .vscode/
    └── settings.json
```

- `index.html` contiene la struttura dei due controlli;
- `script.js` gestisce il WebSocket, lo stato e i timer;
- `style.css` dispone i controlli a schermo e definisce le animazioni;
- `imgs/barraClose.jpg` e `imgs/barraOpen.jpg` rappresentano lo stato dei due
  cancelli;
- `.vscode/settings.json` configura Live Server sulla porta 5501.

## Interfaccia

La pagina mostra due sezioni verticali:

| Controllo | Identificatore | Stato iniziale |
| --- | --- | --- |
| Cancello d'ingresso | `ingressoButton` / `ingressoImg` | Chiuso |
| Cancello d'uscita | `uscitaButton` / `uscitaImg` | Chiuso |

Ogni pulsante cambia contenuto e colore:

| Stato | Testo | Colore |
| --- | --- | --- |
| Chiuso | `CHIUSO` | Rosso `rgb(255, 0, 8)` |
| Aperto | `APERTO` | Verde `rgb(0, 255, 123)` |

L'immagine associata cambia tra `barraClose.jpg` e `barraOpen.jpg`. L'immagine
dell'uscita viene riflessa orizzontalmente tramite `#uscitaImg`,
`transform: scaleX(-1)`, così da rappresentare la direzione opposta rispetto
all'ingresso.

La finestra usa:

- layout flessibile a due righe;
- sfondo nero;
- contenitore semitrasparente;
- pulsanti grandi;
- testo bianco;
- bordi arrotondati;
- `scale` al passaggio del mouse;
- `scale` e riduzione della luminosità alla pressione.

Il layout è pensato soprattutto per telefono o tablet in visualizzazione
verticale, ma può essere aperto anche da un browser desktop.

## Connessione WebSocket

La connessione è configurata direttamente in `script.js`:

```javascript
const ws = new WebSocket("wss://pesentiws-43f6274c0f11.herokuapp.com/");
```

È quindi necessario che:

1. il middleware sia raggiungibile sull'host indicato;
2. l'URL supporti WebSocket sicuro;
3. il browser abbia accesso a Internet;
4. il deployment relativo sia ancora attivo.

Non viene definita una configurazione locale alternativa o un sistema di
variabili d'ambiente.

### Eventi gestiti

#### Apertura della connessione

Alla ricezione dell'evento `open`, il codice imposta entrambi i cancelli sul
stato chiuso:

```javascript
config.ingresso.isOpen = false;
config.uscita.isOpen = false;
```

Il proxy associato a ciascun cancello invia subito i messaggi di chiusura:

```text
ingresso:0
uscita:0
```

#### Chiusura della connessione

Alla ricezione dell'evento `close`, la pagina viene ricaricata:

```javascript
window.location.reload();
```

Questo provoca un nuovo tentativo di apertura della pagina e una nuova
connessione al middleware.

#### Ricezione dei messaggi

Il telecomando converte i dati ricevuti in testo:

```javascript
const blob = e.data;
const text = await blob.text();
```

Quindi divide il payload al primo `:`:

```javascript
const [key, value] = text.split(":");
```

La sola chiave riconosciuta è `cancelloCameraInput`. Un valore atteso è:

```text
cancelloCameraInput:1,0
```

Il primo valore rappresenta l'ingresso e il secondo l'uscita:

| Posizione | Significato |
| --- | --- |
| Primo valore | Avviso di ingresso |
| Secondo valore | Avviso di uscita |

Il valore `1` indica un avviso attivo e `0` nessun avviso.

## Stato dei cancelli

Lo stato è rappresentato da due `Proxy` JavaScript creati da
`createGateProxy()`.

Ogni proxy contiene:

- `isOpen`;
- il riferimento al pulsante;
- il riferimento all'immagine.

Quando `isOpen` cambia:

1. il testo del pulsante viene aggiornato;
2. il colore viene cambiato;
3. l'immagine viene sostituita;
4. viene inviato un messaggio al middleware;
5. il nuovo valore viene salvato nell'oggetto reale con `Reflect.set()`.

Il valore inviato è numerico:

```javascript
gateName + ":" + Number(value)
```

Ad esempio, aprire l'ingresso produce:

```text
ingresso:1
```

Chiuderlo produce:

```text
ingresso:0
```

Il proxy non distingue un comando manuale da una chiusura automatica: entrambi
cambiano lo stato visibile e inviano lo stesso payload.

## Comandi manuali

Ogni pulsante registra un listener `click`.

Quando viene premuto:

1. il codice controlla se quel cancello è bloccato da un avviso attivo;
2. se non è bloccato, cambia `isOpen`;
3. se il cancello viene aperto, avvia la chiusura automatica;
4. il proxy aggiorna testo, colore, immagine e WebSocket.

Durante un avviso attivo:

```javascript
isStillWarning[gateName]
```

è `true` e il listener evita di cambiare lo stato manualmente.

## Avvisi dalla camera

Quando viene ricevuto `cancelloCameraInput`, il messaggio contiene due valori
che indicano se esiste un avviso per ciascun cancello.

Il codice crea:

```javascript
isStillWarning = {
  ingresso: ingressoWarning,
  uscita: uscitaWarning,
};
```

Poi percorre i due cancelli. Per ogni avviso attivo:

1. imposta il cancello su aperto;
2. avvia `autoCloseGate()`;
3. aggiorna il pulsante, l'immagine e invia il comando.

### Chiusura automatica

La costante `TIMEOUT` è impostata a `2000` ms.

`autoCloseGate(gateName)` attende due secondi e verifica
`isStillWarning[gateName]`.

- Se l'avviso è ancora attivo, il timer non chiude il cancello.
- Se l'avviso non è più attivo, imposta `isOpen = false`.

Il cambiamento chiude il cancello in locale e invia `gateName:0` al middleware.

La pagina può creare più timer nello stesso cancello se riceve aggiornamenti
ripetuti. Il codice non conserva gli identificatori dei timer e non cancella
quelli precedenti con `clearTimeout()`. Un timer più vecchio può quindi
attivarsi oltre l'invio di un nuovo stato.

## Avvio locale

Il progetto non contiene un sistema di build, un package manager o una
dipendenza npm.

Si possono usare due modalità:

### Aprire il file

Aprire `index.html` direttamente nel browser.

Questa modalità può dipendere dalla gestione dei blob WebSocket e dalle policy
di sicurezza del browser per file locali. Live Server o un altro server statico
sono preferibili.

### Avviare un server statico

Con Visual Studio Code è configurato Live Server sulla porta 5501:

```text
.vscode/settings.json
liveServer.settings.port = 5501
```

Dopo l'avvio, aprire normalmente l'URL locale restituito dall'estensione,
di solito sulla porta 5501.

In alternativa è possibile usare qualsiasi server statico:

```bash
python3 -m http.server 5501
```

Poi visitare:

```text
http://localhost:5501/
```

Non sono necessari passaggi di build perché l'applicazione è già composta da
HTML, CSS e JavaScript eseguibili nel browser.

## Protocollo dei messaggi

### Messaggi inviati dal telecomando

| Messaggio | Effetto nel sistema |
| --- | --- |
| `ingresso:1` | Richiede apertura ingresso |
| `ingresso:0` | Richiede chiusura ingresso |
| `uscita:1` | Richiede apertura uscita |
| `uscita:0` | Richiede chiusura uscita |

### Messaggi ricevuti dalla camera

```text
cancelloCameraInput:ingresso,uscita
```

Esempio:

```text
cancelloCameraInput:1,0
```

Significa:

- ingresso con avviso attivo;
- uscita senza avviso;
- il telecomando apre l'ingresso e mantiene chiusa l'uscita.

La chiave viene confrontata con `cancelloCameraInput`, mentre il telecomando
ignora tutti gli altri messaggi.

## Limitazioni note

- Il dominio WebSocket è scritto direttamente nel sorgente.
- Non esiste una configurazione locale per host, porta o protocollo.
- Non viene mostrata una schermata di stato della connessione.
- Non viene eseguito un tentativo esplicito di riconnessione oltre il reload.
- Alla disconnessione la pagina ricarica l'intera app.
- L'uso di `blob.text()` richiede che il messaggio ricevuto sia rappresentato
  come Blob dal browser e dal WebSocket.
- Non viene verificata la lunghezza o la struttura del payload.
- `text.split(":")` usa solo il primo elemento della chiave e il primo elemento
  del valore dopo destrutturazione.
- Il controllo degli avvisi considera soltanto esattamente `1`;
- il separatore atteso è una virgola;
- payload malformati possono produrre valori `undefined` o comportamenti
  imprevisti.
- Ogni pulsante invia un comando anche al momento della chiusura iniziale
  eseguita alla connessione.
- Il browser non mantiene un stato persistente dei cancelli dopo il reload.
- Il timer di chiusura non usa cancellazione esplicita.
- Il sistema non usa autenticazione o autorizzazione.
- Qualsiasi pagina connessa può inviare chiavi compatibili con il protocollo.
- Lo stato mostrato dipende dai messaggi ricevuti, non da una lettura reale dei
  sensori o dei servomotori.
- Il firmware o il server potrebbero confermare lo stato in modo diverso; la UI
  non implementa ack o riconciliazione dello stato fisico.
- Non sono presenti test automatici.

## Sicurezza e uso

I pulsanti inviano comandi che raggiungono l'ESP32 attraverso il middleware
WebSocket. Questo telecomando non autentica l'utente e non protegge i comandi
da accessi non autorizzati.

Prima di un utilizzo pubblico o condiviso sarebbe necessario aggiungere:

- autenticazione;
- autorizzazione;
- identificazione dei client;
- validazione dei payload;
- conferma dello stato reale;
- gestione controllata della riconnessione;
- logging degli eventi;
- limitazione delle richieste;
- configurazione HTTPS/WSS verificata.

## Cronologia

La repository è stata creata il 15 aprile 2025. Ha ricevuto lo sviluppo
principale il 28 maggio 2025 e contiene 29 commit, quasi tutti messaggi
`save` o varianti come `SAVE`.

La cronologia indica una costruzione progressiva della pagina:

- commit iniziale;
- esperimenti con HTML e pulsanti;
- aggiunta di immagini e stile;
- definizione della struttura dei due cancelli;
- integrazione del WebSocket;
- aggiunta della logica manuale;
- aggiunta degli avvisi provenienti dalla camera;
- implementazione della chiusura automatica dopo due secondi.

I messaggi `save` sono checkpoint del lavoro, non revisioni di release.
L'applicazione va quindi valutata dal codice attuale e non soltanto dalla
sequenza dei commit.

## Documentazione del progetto

Il telecomando è una parte del progetto scolastico completo di parcheggio
automatizzato:

- [Documento di progetto e diario dello sviluppo](https://docs.google.com/document/d/1FFdVeKuMIhmwBgXV3jw8s4W6VjJ6XbyIKw_SbB01VEA/edit?usp=drivesdk)
- [Video dimostrativo](https://drive.google.com/file/d/1PUMeuo5cah0uh3Rg1nmGI6J3yx-ZBISG/view?usp=drivesdk#t=240)
- [Cartella con video e materiali](https://drive.google.com/drive/folders/1ncvyAmWnHh66GQ1X4D6j5L6-yxsa5lMu)

Il video contiene una panoramica del sistema completo dal minuto indicato;
l'interfaccia remota è una delle quattro parti distribuite tra browser,
middleware e ESP32.
