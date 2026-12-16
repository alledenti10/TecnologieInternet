# Relazione finale

## Preventivi aziendali generati con AI

### Obiettivo del progetto

Il progetto ha portato alla realizzazione di un'applicazione web che supporta
la preparazione di preventivi aziendali. L'utente descrive un progetto in
linguaggio naturale e riceve una proposta strutturata, che può consultare,
conservare nel proprio archivio e scaricare in formato PDF.

L'applicazione intende ridurre il lavoro necessario per predisporre una prima
bozza, mantenendo la possibilità di rivedere e correggere il risultato. Il
testo e gli importi prodotti dal modello sono contenuti indicativi: non
sostituiscono la verifica professionale né un listino prezzi ufficiale.

### Requisiti e funzionalità realizzate

Il sistema permette la registrazione e l'accesso degli utenti, la gestione
del recupero password, l'inserimento della descrizione di un progetto e la
richiesta di generazione del preventivo. Il server valida la lunghezza del
testo, richiede il contenuto al servizio AI e restituisce il risultato
all'interfaccia in formato Markdown.

Quando la generazione va a buon fine, il preventivo viene associato
all'account che ha effettuato la richiesta e salvato nel database. L'utente
può consultare il proprio storico, ordinato dal più recente, e scaricare il
contenuto in PDF. Sono inoltre disponibili la pulizia del modulo e le pagine
dedicate all'autenticazione.

### Progettazione e tecnologie

La soluzione è suddivisa in una parte client, un server applicativo e servizi
esterni. L'interfaccia è sviluppata con Nuxt e Vue. Gli endpoint Nuxt
gestiscono le operazioni server-side: `POST /api/genera-preventivo` verifica
la sessione, controlla i dati, interroga il provider AI e registra la
risposta; `POST /api/esporta-pdf` trasforma il Markdown in un documento PDF
utilizzando Chromium e Puppeteer.

Supabase gestisce l'autenticazione, mentre i dati dei preventivi sono
conservati in PostgreSQL e gestiti tramite Drizzle ORM. La configurazione
consente di scegliere il provider e il modello AI. Le credenziali sono
configurazioni d'ambiente e non devono essere pubblicate nel repository.

La struttura del progetto è stata organizzata nella root del repository,
insieme a `package.json`, alla configurazione Nuxt e alla documentazione.
Questa disposizione permette a GitHub e a Vercel di rilevare direttamente
l'applicazione senza dover indicare una sottocartella come directory del
progetto.

### Verifica e risultati

È stata eseguita l'installazione delle dipendenze con `npm ci` e la build di
produzione con `npm run build` dalla root del repository. La compilazione si
è conclusa correttamente e Nitro ha generato l'output con preset Vercel.

Il progetto non dispone di uno script automatico `test`. Per questo motivo,
le verifiche funzionali — autenticazione, validazione dei limiti, generazione
con il servizio AI configurato, salvataggio, isolamento tra utenti,
consultazione dello storico ed esportazione PDF — sono riportate come prove
manuali nella
[specifica di requisiti, progettazione, implementazione e testing](./SPECIFICA_PROGETTAZIONE_IMPLEMENTAZIONE_TESTING.md).
Non vengono dichiarate superate se non sono state eseguite nell'ambiente
completo, con database e credenziali di prova.

La build locale non garantisce da sola il funzionamento del deployment
remoto: su Vercel occorre impostare la directory radice del progetto sulla
root del repository e configurare le variabili d'ambiente richieste.

### Limiti e sviluppi futuri

Il risultato dipende dalla disponibilità e dalla configurazione del provider
AI e dalla qualità delle informazioni fornite dall'utente. Gli importi
possono essere incompleti o inesatti e devono essere controllati prima
dell'uso. Le funzionalità che richiedono database e servizi esterni devono
essere verificate anche in un ambiente di test dedicato.

Come sviluppi futuri si possono aggiungere test automatici per gli endpoint e
la validazione, migliorare la valutazione della qualità del preventivo e
integrare strumenti di revisione o personalizzazione dei modelli generati.

### Conclusione

Il progetto riunisce in un unico flusso autenticazione, generazione assistita,
archiviazione personale ed esportazione PDF. La separazione fra interfaccia,
server, database e provider rende chiari i principali componenti e consente
di configurare i servizi senza includere le credenziali nel codice. La
soluzione costituisce una base funzionante per produrre bozze di preventivo,
con la necessaria revisione umana prima del loro utilizzo.
