# Nightfall RP — Orario delle lezioni

Sito degli orari scolastici di Hogwarts, consultabile dagli studenti su GitHub Pages e modificabile dai professori tramite un pannello protetto da password.

## Sito pubblico

https://razor5489.github.io/ORARIO-LEZIONI-NIGHTFALL/

Il sito mostra i programmi di **1°, 2° e 3° anno**, **settimana 1 e 2** per ciascun anno, dal lunedì al venerdì, per **Grifondoro, Tassorosso, Corvonero e Serpeverde**. Le lezioni non ancora assegnate sono chiamate **Tempo libero**.

I dati pubblici sono letti da `https://nightfall-regolamento-professori.vercel.app/api/orari-public`, che restituisce gli orari dall'archivio Vercel Blob privato. Le modifiche pubblicate sono visibili agli studenti senza effettuare commit a GitHub né attendere nuove distribuzioni GitHub Pages.

Le sei settimane (1-1, 1-2, 2-1, 2-2, 3-1, 3-2) sono state inizializzate con **Tempo libero** in tutte le Case, mantenendo gli orari delle singole fasce. Punti Casa, corpo docenti e registro degli incantesimi restano separati e non sono stati azzerati.

## Memoria dei filtri nel browser

Il sito ricorda automaticamente l'**anno (1°/2°/3°)**, la **settimana (1/2)** e la **Casa** selezionati dall'utente, anche dopo il refresh o la riapertura del sito nello stesso browser. La preferenza è salvata soltanto in `localStorage` (con `sessionStorage` come ripiego in caso di indisponibilità). Il salvataggio non contiene password, lezioni, dati dei docenti o Punti Casa; questi ultimi continuano a essere letti dal servizio online.

Se il browser non permette la memorizzazione, i filtri continuano a funzionare normalmente, ma tornano alla selezione predefinita al nuovo caricamento.

## Gestisci orari

Clicca sul pulsante **⚙ Gestisci orari** nella pagina pubblica. Sono disponibili due livelli di accesso:

- **Password professori**: consente di modificare gli orari, le materie e le fasce orarie di tutte le Case e le settimane; non consente di modificare l'elenco del personale scolastico.
- **Password amministratore**: conserva l'accesso alla gestione completa degli orari, del corpo docenti e delle operazioni massive.

Dopo le modifiche, clicca **Pubblica online**. Il pannello salva tramite `https://nightfall-regolamento-professori.vercel.app/api/orari` e unisce automaticamente le modifiche degli altri professori.

### Modifiche contemporanee

- Ogni salvataggio contiene solo le caselle realmente modificate rispetto alla bozza iniziale.
- Se due docenti modificano caselle differenti, entrambe le modifiche vengono mantenute, anche con salvataggi simultanei.
- Il server verifica la versione del file tramite ETag e riprova automaticamente quando un altro salvataggio arriva nello stesso istante; gli ETag `W/` vengono normalizzati per i file grandi.
- Se due utenti modificano **la stessa casella**, viene mantenuto l'ultimo valore salvato e il pannello segnala la sovrapposizione.
- Le modifiche al corpo docenti rimangono riservate all'amministratore.
- **Scarica backup JSON** consente di conservare una copia della bozza.

Le password e il token di accesso al Blob non sono presenti nel codice pubblico: Vercel li conserva in variabili d'ambiente protette. Non è necessario concedere ai professori accesso a GitHub, Vercel o Google.

## Direzione scolastica

Nella sezione pubblica **Corpo docenti** sono presentati, in posizione distinta e sopra le materie, i ruoli di **Preside** (Lucian Sharp) e **Vicepreside** (inizialmente non assegnato). Seguono tutti i professori delle materie già presenti.

Il nominativo dei due incarichi può essere modificato da **Gestisci orari → Corpo docenti** tramite la password amministratore, senza modificare il resto dell'organigramma. La password dei docenti non permette di cambiare la Direzione. I dati sono memorizzati nello stesso archivio Vercel Blob degli orari e le modifiche contemporanee vengono unite separatamente per ciascun incarico.

## Punti Casa

Nella **stessa pagina degli orari** gli studenti vedono la classifica aggiornata di **Grifondoro, Tassorosso, Corvonero e Serpeverde**, ciascuna con il proprio stemma fornito dallo staff. Gli stemmi sono pubblicati come risorsa grafica ottimizzata in `assets/stemmi/case-sprite.webp`.

Per assegnare o togliere punti, apri **Gestisci orari → Punti Casa**, inserisci il numero di punti, premi **+ Assegna** oppure **− Sottrai**, quindi **Pubblica online**. La password docenti è sufficiente: non serve accedere a GitHub.

Le variazioni vengono applicate come incrementi/decrementi cumulativi. Se due professori assegnano punti anche alla stessa Casa contemporaneamente, il sistema **somma entrambe le variazioni** invece di sovrascrivere il punteggio dell'altro.

I punteggi iniziali sono `0` per ogni Casa; non viene modificato alcun orario già inserito.

## Promemoria degli incantesimi svolti

Nella stessa pagina degli orari c'è la sezione **Incantesimi svolti**, suddivisa soltanto in **1° anno** e **2° anno**. Le settimane e le Case non sono mostrate e i filtri degli orari non nascondono alcun incantesimo.

Le registrazioni storiche vengono mantenute: gli incantesimi annotati in lezioni diverse o per Case diverse sono riuniti in un elenco senza doppioni. Le lezioni non relative agli incantesimi (es. «Il molliccio») rimangono conservate nell'archivio storico, ma non sono mostrate nella lista degli incantesimi.

I professori aprono **Gestisci orari → Lezioni svolte** e scelgono **Anno scolastico** (1° o 2°) e **Incantesimo svolto**. Poi premono **Segna come svolto → Pubblica online**. Il sistema mantiene il salvataggio collaborativo; le eliminazioni delle registrazioni pregresse restano riservate alla Presidenza.

Per compatibilità con i precedenti salvataggi, l'archivio conserva i codici tecnici delle settimane, ma la pagina e il nuovo modulo non li richiedono né li visualizzano.

## Amministrazione

Il backend si trova nel repository [Regolamento-scolastico](https://github.com/Razor5489/Regolamento-scolastico) ed è distribuito nel progetto Vercel `nightfall-regolamento-professori`. Per gli orari usa queste variabili d'ambiente:

- `ORARI_DOCENTI_PASSWORD`: password dedicata da condividere ai professori
- `ADMIN_PASSWORD`: password generale amministratore (già usata per il Regolamento scolastico)
- `BLOB_READ_WRITE_TOKEN`: credenziale del Blob privato `nightfall-orari-dati`, collegato al progetto

Quando un professore non deve più avere accesso, cambia `ORARI_DOCENTI_PASSWORD` su Vercel e ridistribuisci il progetto. La password condivisa non distingue i professori individualmente.

## Contenuto del repository

- `index.html`: sito pubblico su GitHub Pages
- `assets/online.js`: visualizzazione orari dal servizio pubblico
- `assets/manager.js`: pannello e gestione protetta
- `assets/online.css`: stile dell'amministrazione
- `orari.json`: copia iniziale di riferimento, non più usata come archivio modificabile
- `nightfall-orari/`: versione alternativa sotto forma di plugin WordPress
- `Nightfall-Orari-WordPress.zip`: plugin installabile separatamente

Il foglio Google [Orario Nightfall](https://docs.google.com/spreadsheets/d/1bAdULktWYNNLEwTDhGuNIwvoLWqDcLDFYwAUSm8NHPc/edit) e il plugin WordPress non sono sincronizzati automaticamente con questo portale.

> Il sito pubblico resta ospitato su GitHub Pages. Solo i dati modificabili vengono conservati in Vercel Blob, per consentire la pubblicazione online con password senza dipendere dai permessi di scrittura del token GitHub.
