# Specifica, progettazione, implementazione e testing

## 1. Specifica dei requisiti

### Obiettivo

Realizzare un'applicazione web che aiuti un utente autenticato a creare,
consultare e scaricare preventivi aziendali. L'utente descrive il progetto;
un servizio di intelligenza artificiale genera una proposta in formato
Markdown, che può essere salvata e poi esportata in PDF.

### Requisiti funzionali

1. Permettere la registrazione, l'accesso e la gestione del recupero password
   tramite Supabase Auth.
2. Consentire l'inserimento della descrizione del progetto e rifiutare
   descrizioni più brevi di 5 o più lunghe di 10.000 caratteri.
3. Generare un preventivo tramite il modello AI configurato e mostrarlo
   nell'interfaccia.
4. Salvare il preventivo associandolo all'utente autenticato, insieme alla
   descrizione, al contenuto Markdown, alla data e all'eventuale prezzo
   riconosciuto.
5. Mostrare all'utente il proprio archivio di preventivi, dal più recente
   al meno recente.
6. Consentire l'esportazione del preventivo in un documento PDF.
7. Consentire la pulizia del modulo e del risultato mostrato.

### Requisiti non funzionali e vincoli

- L'interfaccia deve essere utilizzabile su schermi di dimensioni diverse.
- Le richieste di generazione e di accesso ai dati devono essere riservate
  agli utenti autenticati, secondo le protezioni previste dal progetto.
- Le chiavi private dei servizi non devono essere esposte nel codice client
  o condivise nel repository.
- Il progetto usa Node.js 22.12 o successivo e Nuxt/Vue.
- Gli importi prodotti dall'AI sono stime: vanno verificati prima di essere
  usati come valori commerciali.

## 2. Progettazione del sistema

### Architettura

Il sistema è organizzato in tre parti:

1. **Interfaccia web (Nuxt e Vue):** presenta le pagine di autenticazione,
   il modulo di generazione, il risultato e lo storico personale.
2. **Server Nuxt:** riceve le richieste, controlla l'autenticazione e i dati
   in ingresso, invoca il servizio AI, salva i preventivi e genera i PDF.
3. **Servizi esterni e persistenza:** Supabase gestisce autenticazione e
   database PostgreSQL; il provider AI è configurabile (OpenRouter è
   l'impostazione predefinita documentata).

### Flusso di generazione

1. L'utente accede e inserisce una descrizione.
2. L'interfaccia invia la descrizione all'endpoint
   `POST /api/genera-preventivo`.
3. Il server verifica la sessione e la lunghezza della descrizione.
4. Il server chiede al modello AI di comporre il preventivo, estrae
   l'eventuale importo e registra i dati nel database.
5. Il risultato Markdown viene mostrato nell'interfaccia.
6. L'utente può esportarlo in PDF tramite `POST /api/esporta-pdf` oppure
   ritrovarlo nello storico.

### Dati principali

La tabella `estimates` contiene l'identificativo, l'UUID dell'utente,
l'email, la descrizione originale, il Markdown generato, l'eventuale prezzo
stimato e la data di creazione. Lo storico filtra i record per utente e li
ordina dal più recente.

## 3. Implementazione del sistema

Il progetto è nella cartella `PreventiviAziendaliGeneratiConAi`.
L'interfaccia è implementata con Nuxt e Vue; `composables/usePreventivo.ts`
gestisce la richiesta di generazione e `components/VisualizzatorePreventivo.vue`
mostra il risultato e consente l'esportazione.

Le pagine in `pages/` coprono accesso, registrazione, conferma email,
recupero e reimpostazione della password, pagina principale e storico.
L'endpoint `server/api/genera-preventivo.post.ts` autentica l'utente,
valida la descrizione, invoca la logica AI e salva il preventivo tramite
Drizzle e PostgreSQL. L'endpoint `server/api/esporta-pdf.post.ts` converte
il Markdown in PDF usando Chromium.

La configurazione del provider AI e del database dipende da variabili
d'ambiente. Prima di condividere il repository, verificare che file `.env`
e credenziali non siano inclusi; usare il file di esempio se disponibile,
senza inserirvi valori segreti.

## 4. Testing

Nel `package.json` non è definito uno script automatico `test`. La seguente
è quindi una checklist di prove manuali da eseguire e registrare, non una
dichiarazione che siano già state superate.

### Verifica di build

Dalla cartella `PreventiviAziendaliGeneratiConAi`:

```powershell
npm ci
npm run build
```

### Prove funzionali manuali

| Prova | Procedura | Risultato atteso |
| --- | --- | --- |
| Autenticazione | Registrarsi, confermare l'email, accedere e uscire. | Le pagine e le azioni riservate sono disponibili solo dopo l'accesso. |
| Validazione input | Inviare una descrizione con meno di 5 caratteri e una con almeno 5. | La prima viene rifiutata; la seconda può avviare la generazione. |
| Generazione | Inviare una descrizione valida con servizio AI configurato. | Il risultato Markdown è mostrato; eventuali errori sono segnalati. |
| Salvataggio e storico | Generare un preventivo e aprire lo storico. | Il record appare nell'archivio dell'utente, ordinato per data. |
| Isolamento utenti | Accedere con un altro account. | Non sono visibili i preventivi del primo account. |
| Esportazione PDF | Esportare un preventivo visualizzato. | Si scarica un PDF leggibile con il contenuto del preventivo. |
| Limiti input | Provare una descrizione oltre 10.000 caratteri. | La richiesta viene rifiutata con un errore di validazione. |
| Configurazione mancante | Provare una funzione senza le credenziali necessarie. | L'applicazione segnala un errore, senza esporre chiavi o dettagli sensibili. |

Annotare per ogni prova data, esito e problema osservato. Eseguire i test di
integrazione solo con un database e credenziali di prova; non usare o
pubblicare segreti reali.
