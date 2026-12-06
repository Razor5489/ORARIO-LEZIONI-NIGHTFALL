# Nightfall RP — Orario delle lezioni

**Portale temporaneamente chiuso per disposizione della Presidenza.**

Sito pubblico: https://razor5489.github.io/ORARIO-LEZIONI-NIGHTFALL/

Il file `index.html` continua a mostrare l'avviso di chiusura: questa migrazione NON riapre gli orari, il registro né le funzioni di gestione.

## Gestione senza Vercel

Il repository è autonomo rispetto a Vercel per la visualizzazione e il futuro salvataggio dei dati.

- `orari.json`: archivio originale aggiornato, **fonte ufficiale su GitHub** per sei settimane, orari delle lezioni, corpo docenti, Punti Casa e incantesimi/lezioni svolte.
- `assets/online.js`: quando il portale verrà riaperto, leggerà `./orari.json` direttamente da GitHub Pages senza endpoint esterni.
- `assets/manager.js`: pannello di gestione predisposto per il salvataggio diretto via GitHub REST API, con controllo SHA sulle revisioni e tentativi di unione delle modifiche simultanee.
- `index.html`: **resta la pagina di chiusura**, senza caricare alcuna funzione amministrativa.

Non vengono più effettuate richieste dal sito Orari agli endpoint di Vercel. Il backend storico può restare su Vercel come archivio separato e non è più necessario al sito GitHub Pages.

## Recupero dei dati originali

Il 6 dicembre 2026 è stato recuperato il file originale dall'archivio privato e copiato **senza eliminare i dati** nel file `orari.json` del ramo `main`.

Backup separato e immutato:
https://github.com/Razor5489/ORARIO-LEZIONI-NIGHTFALL/blob/backup-prima-distacco-vercel-2026-12-06/salvataggi/orari-originali-vercel-2026-12-06.json

La copia recuperata contiene:

- Anno 1, 2 e 3, settimana 1 e 2: sei programmi da 20 caselle/orari ciascuno;
- Corpo docenti, Preside e Vicepreside;
- Punti Casa delle quattro Case;
- Registro storico di 26 lezioni svolte;
- Date e altre impostazioni già presenti nel documento originale.

Non sono stati azzerati orari, punti, docenti o registrazioni. La chiusura pubblica è rimasta invariata.

## Accesso alla gestione dopo la futura riapertura

Il precedente sistema di **password docenti / password amministratore** dipendeva dal server Vercel e non funziona più nel nuovo pannello indipendente. Non si può riprodurre in sicurezza una password condivisa all'interno di un sito statico pubblico: inserire la password o un token di scrittura nel JavaScript lo renderebbe accessibile a tutti.

Per pubblicare senza server sarà necessario un token GitHub personale, con accesso al solo repository `Razor5489/ORARIO-LEZIONI-NIGHTFALL`, permesso **Contents: Read and write** e, preferibilmente, scadenza breve.

La modifica nel pannello sarà possibile soltanto a persone a cui il proprietario GitHub abbia concesso effettivamente i permessi di scrittura. Non condividere token, soprattutto quelli personali, con i docenti: chi ha accesso GitHub in scrittura può modificare anche direttamente il file e tutte le sue sezioni, inclusi i nomi del corpo docenti.

Nel pannello, il token viene mantenuto solo in memoria per la durata della sessione, senza essere conservato nel browser o nel codice.

I cambiamenti simultanei vengono uniti usando la differenza rispetto alla bozza iniziale: orari e campi distinti non si sovrascrivono; gli incrementi dei Punti Casa sono additivi. Su conflitti GitHub `409` o `422`, il pannello riprova dopo avere letto la nuova revisione. Ogni salvataggio riuscito genera un commit consultabile e ripristinabile sul repository.

**Nota:** finché il portale rimane chiuso, il pannello amministrativo non è disponibile al pubblico. Prima della futura riapertura occorrerà verificare il flusso di accesso e pubblicazione con un token autorizzato; non è stato eseguito alcun commit di prova che modifichi i dati degli studenti.

## Contenuto del repository

- `index.html`: pagina statica di chiusura
- `orari.json`: archivio scolastico completo su GitHub
- `assets/online.js`: frontend studenti indipendente da Vercel
- `assets/manager.js`: editor futuro con GitHub REST API, senza backend Vercel
- `assets/online.css`: grafica del portale
- `assets/stemmi/case-sprite.webp`: stemmi delle quattro Case
- `nightfall-orari/` e `Nightfall-Orari-WordPress.zip`: plugin WordPress alternativo (non collegato ai salvataggi del portale)

Il foglio Google `Orario Nightfall` e la versione WordPress non vengono sincronizzati automaticamente con questo repository.
