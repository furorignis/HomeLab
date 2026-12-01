# Fase 0.8 – Aggiornamenti automatici per il router e l'host

*29 novembre – 1 dicembre 2026 · [English version](../en/phase-0-unattended-updates.md)*

**In breve** – L'host Proxmox e il router OPNsense che ci gira sopra ora si aggiornano da soli ogni domenica alle 07:00. Prima di cambiare qualcosa ci sono un backup protetto del router, una serie di controlli che si rifiutano di partire se qualcosa è già rotto, e un messaggio Telegram all'inizio e alla fine. Niente viene ripristinato in automatico: se un passaggio fallisce, l'esecuzione si ferma prima di toccare il livello successivo e manda il comando esatto per il ripristino. Un controllo giornaliero segnala gli aggiornamenti di sicurezza dell'host e le vulnerabilità note nei pacchetti del router. La prima esecuzione vera ha aggiornato entrambi in 8 minuti, con due interruzioni di circa un minuto. Strada facendo: un HTTP 400 causato da un'intestazione, un riavvio che sarebbe stato scambiato per un fallimento, e un parser che si è rifiutato di dire "tutto a posto" quando non capiva la risposta.

## Come funziona un aggiornamento

```mermaid
flowchart TD
  T["Timer della domenica alle 07:00<br/>oppure a mano"] --> PF{"Controlli iniziali<br/>VM del router, internet, disco dei backup,<br/>nessun backup in corso, apt coerente"}
  PF -->|"un controllo fallisce"| BL["Stop, niente cambiato<br/>Telegram: il motivo"]
  PF -->|"niente da aggiornare"| Q["Silenzio"]
  PF -->|"ok"| BK["Backup protetto della VM del router<br/>verificato con zstd -t"]
  BK --> OPN["Aggiornamento di OPNsense tramite API<br/>(maggiore: 30 giorni dopo la prima volta)"]
  OPN --> W["Attesa che il router si spenga,<br/>poi versione nuova e internet"]
  W -->|"non torna, o stessa versione"| STOP["Stop prima dell'host<br/>Telegram: comando di ripristino"]
  W -->|"ok"| APT["full-upgrade di Proxmox"]
  APT --> K{"Kernel nuovo?"}
  K -->|"no"| R["Messaggio finale"]
  K -->|"sì"| RB["Promemoria su disco, riavvio"]
  RB --> V["Verifica all'avvio<br/>messaggio finale"]
```

## La scelta dell'approccio

L'host è anche il router di casa, quindi un aggiornamento fallito non vuol dire "un servizio è giù": vuol dire "la casa è senza internet", magari mentre non c'è nessuno.

- **Tre livelli, decisi prima.** (1) Sapere che ci sono aggiornamenti: il riepilogo del lunedì ora mostra OPNsense accanto a Proxmox. (2) Un solo comando che fa tutto in sicurezza, con una persona presente. (3) Solo dopo, lo stesso comando su un timer. Il timer non aggiunge logica nuova: esegue codice che aveva già fatto un aggiornamento vero.
- **Una finestra oraria al posto dell'accesso da remoto.** La VPN non c'è ancora, quindi l'aggiornamento parte la domenica alle 07:00, poco prima che di solito mi alzi e sono a casa: se qualcosa si rompe lo sistemo la mattina stessa, se non si rompe niente nessuno se ne accorge. Se a quell'ora il server è spento, l'esecuzione salta (`Persistent=false`) invece di partire più tardi in un momento imprevedibile.
- **Versioni minori ogni settimana, maggiori dopo 30 giorni.** OPNsense fa uscire due versioni maggiori l'anno, e la prima uscita di solito riceve correzioni nelle settimane seguenti. Una versione maggiore viene annotata la prima volta che la si vede e installata in automatico 30 giorni dopo, solo se non ci sono aggiornamenti minori in sospeso. Le versioni maggiori di Proxmox richiedono di cambiare i repository e una procedura apposta: lo script non le tenta mai.
- **Non l'aggiornamento automatico del router stesso.** Tra le attività pianificate di OPNsense non c'era nessun aggiornamento del firmware (verificato nella sua configurazione), e un aggiornamento lanciato dal firewall stesso non potrebbe fare prima il backup della propria VM.
- **Un secondo utente API.** Per leggere lo stato del firmware serve il privilegio *System: Firmware*, che permette anche di aggiornare e riavviare; non esiste una versione di sola lettura. Invece di allargare l'utente del monitoraggio, la cui chiave si usa ogni minuto, gli aggiornamenti hanno un utente e una chiave propri. Ogni chiave fa un solo lavoro, e il danno di una chiave persa resta limitato.

## Cosa ho costruito e perché

- **`opnsense-updates`** parla con l'API del firmware di OPNsense: un controllo che stampa una riga (o JSON per gli altri script), `--run update|upgrade` per lanciare un aggiornamento e seguirlo, `--audit` per `pkg audit`. È in Python con `urllib`, così la chiave non compare mai tra gli argomenti di un processo.
- **`homelab-update`** è l'esecuzione di manutenzione. I controlli iniziali possono bloccarla: una sola esecuzione alla volta, VM del router accesa, ping e DNS, disco dei backup montato con spazio per due backup, nessun backup o ripristino in corso, OPNsense che risponde, `apt` che non vuole rimuovere pacchetti. Poi: backup protetto della VM del router verificato con `zstd -t`; aggiornamento di OPNsense tramite API; attesa che il router si spenga e torni con una versione nuova e internet funzionante; `apt full-upgrade` sull'host, tenendo i file di configurazione esistenti; riavvio solo per un kernel nuovo. `--dry-run` mostra il piano senza cambiare niente.
- **La verifica dopo il riavvio** è un'unità systemd che parte solo se lo script ha lasciato un promemoria prima di riavviare, dopo l'avvio delle VM, e manda il messaggio finale.
- **`homelab-security-check`** gira ogni giorno: aggiornamenti in attesa da Debian-Security sull'host, `pkg audit` sul router e, se qualcosa è vulnerabile, se esiste già un aggiornamento. Scrive solo quando qualcosa cambia, e salta il giro mentre un aggiornamento tiene il lock, perché un audit sostituirebbe il log del firmware che l'aggiornamento sta seguendo.
- **Backup protetti, ma non per sempre.** Senza protezione la rotazione notturna cancellerebbe l'ultimo backup della versione vecchia dopo circa una settimana; con la sola protezione si accumulerebbero. Lo script tiene protetti solo i suoi due backup più recenti e non tocca mai quelli protetti a mano.

## Cosa è andato storto e come l'ho risolto

- **HTTP 400 a ogni lettura dello stato.** La prima versione mandava `Content-Type: application/json` con ogni richiesta. OPNsense allora prova a leggere un corpo JSON, che una `GET` non ha. L'esecuzione falliva dopo esattamente 3 secondi, cioè alla prima lettura dopo il `POST`. Ora l'intestazione accompagna solo le richieste con un corpo, e ogni messaggio d'errore dice quale chiamata è fallita.
- **Un riavvio che sembrava un fallimento.** Quando OPNsense finisce un aggiornamento annuncia il riavvio, ma la rete resta su ancora qualche secondo. Leggere subito la versione avrebbe dato quella vecchia e fermato l'esecuzione con un falso fallimento. Lo script aspetta che il router sparisca dal bridge di gestione prima di aspettare che torni. Trovato in fase di progetto, confermato dalla prima esecuzione vera: giù alle 23:54:58, di nuovo su alle 23:56:13 con la versione nuova.
- **Un parser che non capiva la risposta.** Su OPNsense 26.7, `pkg audit` ha scritto "2 problem(s) in 2 package(s) found", non la formula che il parser si aspettava. Siccome un riepilogo non riconosciuto è per progetto un errore, il controllo ha detto "esito non riconosciuto" invece di "nessuna vulnerabilità". È bastata una parola facoltativa in un'espressione regolare.
- **Una ricerca vuota non è una risposta.** Cercando le attività pianificate di OPNsense nella sua configurazione non usciva niente, anche se almeno un'attività c'era: il tag XML aveva degli attributi e il mio criterio non li ammetteva. La ricerca corretta ha mostrato un'attività e nessun aggiornamento del firmware.
- **Un'unità che non sarebbe mai partita.** Il servizio di verifica era installato ma `disabled`: `install.sh` abilita un elenco preciso di unità, non tutto quello che installa. Scoperto controllando `is-enabled` prima di fidarsi; ora l'unità è nell'elenco.

## Come è stato verificato

| Prova | Risultato |
|---|---|
| Esecuzione vera, 30 novembre 2026 | OPNsense 26.7.9_3 → 26.7.10p1 (46 pacchetti), 43 pacchetti dell'host (7 da Debian-Security, Proxmox VE 9.2 → 9.3), kernel 7.0.14-31: 8 minuti in tutto |
| Internet durante l'esecuzione | riavvio del router circa 1 minuto; host di nuovo online 50 s dopo l'avvio |
| Verifica all'avvio, riavvio vero con un promemoria di prova | partita nello stesso secondo in cui le VM hanno finito di avviarsi; messaggio mandato, promemoria cancellato |
| Esecuzione automatica con il disco dei backup smontato | fermata, motivo mandato, niente cambiato |
| Esecuzione automatica senza niente da aggiornare | silenzio |
| Versione maggiore simulata (solo con `--dry-run`) | vista oggi: data dell'aggiornamento automatico; vista 31 giorni fa: nel piano |
| Seconda esecuzione; controllo di sicurezza durante un aggiornamento | rifiutata; saltato |
| File della chiave mancante, API irraggiungibile | una riga che spiega, mai un crash |

## Ancora aperto

- **Il primo aggiornamento maggiore non c'è ancora stato.** Le attese sono larghe di proposito (30 minuti per internet), e il primo conto di farlo a mano con `--major`, per guardarlo.
- **Due pacchetti del router con vulnerabilità note** (`python313`, `zstd`) e nessuna correzione uscita al 1 dicembre 2026; il controllo giornaliero dirà quando arriva un aggiornamento.
- **Nessun ripristino per l'host.** È su ext4 senza snapshot: un aggiornamento dell'host andato male vuol dire procedura di emergenza.
- **`install.sh` abilita i timer degli aggiornamenti su ogni host**, mentre gli script presuppongono la VM del router sulla stessa macchina: da rendere condizionale prima di un secondo server.
- **Troppi avvisi di login SSH** durante le sessioni di lavoro, uno per comando: da raggruppare.
- I kernel vecchi si accumulano in `/boot`; se aggiungere `apt autoremove` è ancora da decidere.

## Competenze

Gestione delle patch e automazione delle modifiche · controlli preliminari e fallimento sicuro · backup prima della modifica e piano di ripristino · integrazione con API REST a privilegi minimi · gestione delle vulnerabilità (`pkg audit`, aggiornamenti di sicurezza Debian) · unità e timer systemd · prove con guasti simulati · documentazione operativa
