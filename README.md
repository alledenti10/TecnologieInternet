# Preventivi aziendali generati con AI

Applicazione web per generare preventivi aziendali a partire dalla descrizione
di un progetto, archiviarli per utente e scaricarli in PDF.

## Funzionalità

- Registrazione, accesso e recupero password tramite Supabase Auth.
- Generazione di una proposta in Markdown attraverso un modello AI configurabile.
- Salvataggio dei preventivi in PostgreSQL e consultazione dello storico personale.
- Esportazione del contenuto in PDF.
- Interfaccia realizzata con Nuxt e Vue.

Gli importi generati sono stime e vanno verificati prima dell'uso commerciale.

## Tecnologie

- Nuxt e Vue per applicazione web e API server.
- Supabase Auth per l'autenticazione.
- PostgreSQL e Drizzle ORM per i dati.
- OpenRouter come provider AI predefinito; endpoint e modello sono configurabili.
- Chromium e Puppeteer per la generazione dei PDF.

## Avvio in locale

È richiesto Node.js 22.12 o successivo. Dalla root del repository:

```powershell
npm ci
npm run dev
```

La configurazione locale va salvata in `.env`.
Le variabili necessarie includono:

- `NUXT_PUBLIC_SUPABASE_URL`
- `NUXT_PUBLIC_SUPABASE_ANON_KEY`
- `DATABASE_URL`
- `AI_API_KEY`

Sono inoltre configurabili `AI_BASE_URL`, `AI_MODEL` e
`AI_MAX_OUTPUT_TOKENS`.

## Deploy su Vercel

Il progetto Nuxt e `package.json` si trovano nella root del repository.
Nelle impostazioni del progetto Vercel seleziona la root come **Root
Directory** (rimuovi un eventuale percorso alla vecchia cartella del progetto)
e inserisci le variabili d'ambiente richieste nella sezione **Environment
Variables**. Il preset Nitro è configurato per Vercel.

## Struttura principale

| Percorso | Contenuto |
| --- | --- |
| `pages/` | Pagine di autenticazione, generazione e storico |
| `components/` | Componenti dell'interfaccia |
| `composables/` | Logica riutilizzabile lato client |
| `server/api/` | Endpoint di generazione e di esportazione PDF |
| `server/db/` | Connessione e schema del database |
| `server/lib/` | Integrazione con il servizio AI |
| `sql/` | Script di creazione e manutenzione del database |

Per approfondire requisiti, architettura e prove, consulta la
[specifica del progetto](SPECIFICA_PROGETTAZIONE_IMPLEMENTAZIONE_TESTING.md)
e la [relazione finale](RELAZIONE_FINALE.md).

> `sql/elimina-tabelle-pubbliche.sql` è uno strumento distruttivo in quanto ho avuto alcune difficolta nel creare le tabelle.
