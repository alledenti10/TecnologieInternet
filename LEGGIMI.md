# Preventivi aziendali generati con AI

Applicazione Nuxt/Vue per creare preventivi a partire da una descrizione,
salvarli in PostgreSQL e scaricarli in PDF. Supabase gestisce gli account;
il provider AI è configurabile (OpenRouter è quello predefinito).

## Documentazione

- [Specifica, progettazione, implementazione e testing](SPECIFICA_PROGETTAZIONE_IMPLEMENTAZIONE_TESTING.md)
- [Relazione finale](RELAZIONE_FINALE.md)

## Avvio in locale

Il progetto richiede Node.js 22.12 o successivo. Dalla root del repository:

```powershell
npm ci
npm run dev
```

Apri `http://localhost:3000/accesso`. Il comando `npm run dev` compila anche
lo stile PDF. Le credenziali locali vanno conservate nel file `.env`, che non
deve essere caricato su GitHub.

## Deploy su Vercel

Il progetto Nuxt e il `package.json` si trovano nella root del repository.
Nelle impostazioni Vercel imposta **Root Directory** sulla root (`.` o campo
vuoto, secondo l'interfaccia) e configura in **Environment Variables** le
variabili necessarie per Supabase, database e provider AI. Non copiare le
chiavi private nel repository.

Per un database nuovo, lo script `sql/ricrea-tabelle-progetto.sql` definisce
le tabelle e le policy. Non rilanciarlo su tabelle già esistenti.
`sql/elimina-tabelle-pubbliche.sql` è uno strumento distruttivo e non serve
per avviare l'applicazione.
