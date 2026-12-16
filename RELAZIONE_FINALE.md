# Relazione finale

## Preventivi aziendali generati con AI

Il progetto consiste in un'applicazione web per creare preventivi aziendali
a partire da una descrizione testuale. L'obiettivo è semplificare la
preparazione di una prima proposta, conservarla nell'archivio dell'utente
e renderla scaricabile in PDF.

L'applicazione è realizzata con Nuxt e Vue. Supabase gestisce gli account e
PostgreSQL conserva i preventivi; il server interroga un modello AI tramite
un provider configurabile. L'utente può registrarsi e accedere, inserire la
descrizione del progetto, visualizzare il risultato Markdown, consultare lo
storico personale e scaricare un PDF.

La soluzione separa l'interfaccia, gli endpoint server e i servizi esterni.
Il server controlla l'autenticazione e la validità della descrizione prima
di generare e salvare il risultato. Le credenziali dei servizi devono essere
fornite tramite variabili d'ambiente e non pubblicate nel repository.

Il progetto non definisce uno script automatico `test`. La compilazione e le
prove funzionali manuali sono descritte nel documento
[Specifica, progettazione, implementazione e testing](./SPECIFICA_PROGETTAZIONE_IMPLEMENTAZIONE_TESTING.md);
gli esiti vanno completati dopo aver eseguito le verifiche nell'ambiente
configurato. Le cifre prodotte dall'AI sono stime e devono essere controllate
da una persona prima di essere usate come preventivi definitivi.

In conclusione, il progetto integra generazione assistita, autenticazione,
archiviazione ed esportazione in un unico flusso. Il lavoro futuro può
includere test automatici e ulteriori verifiche di qualità dei preventivi.
