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

La struttura del progetto è stata organizzata nella root del repository
insieme alla configurazione Nuxt e alla documentazione.
Questa disposizione permette a GitHub e a Vercel di rilevare direttamente
l'applicazione.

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

Su Vercel ho impostato la directory radice del progetto e configurato le variabili d'ambiente richieste.

### Conclusione

Il progetto  che ho fatto sono riuscito a dividerlo bene in autenticazione, generazione ai,
ed esportazione PDF. Il preventivo non è al 100% giusto ed
è prevista la revisione umana prima dell'utilizzo.
