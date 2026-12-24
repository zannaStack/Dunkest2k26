# Dunkest 2k26

Web app in React e Vite per gestire dal vivo un'asta di fantabasket Dunkest, tenendo sotto controllo crediti, vincoli di ruolo e budget degli avversari.

## Perché l'ho fatta

Durante un'asta live è facile sbagliare i conti: capire qual è la puntata massima sicura, rispettare gli slot tra Guardie, Ali e Centri e tenere d'occhio quanto possono ancora spendere gli altri partecipanti. Questa app raccoglie tutto in una sola schermata.

## Cosa fa

- **Gestione asta:** assegna i giocatori in tempo reale e aggiorna automaticamente i budget di tutte le squadre.
- **Roster e vincoli:** mostra titolari, panchina e tribuna, impedendo acquisti che violano i limiti di ruolo.
- **Monitoraggio avversari:** calcola il max bid residuo degli altri partecipanti.
- **Filtri e ricerca:** filtra per nome, squadra, ruolo e stato (disponibile, mio, preso da altri).
- **Salvataggio locale:** salva lo stato dell'asta in localStorage per conservarlo dopo un ricaricamento della pagina.

## Stack

- React 18 e Vite
- Stato gestito tramite custom hook (`useDunkestApp`)
- CSS separato per componente

## Avvio in locale

Richiede Node.js 18 o superiore.

```bash
cd web
npm install
npm run dev
```

L'app parte di default su http://localhost:5173.

## Autore

Fabio Zanetti — [fabiozanetti.it](https://fabiozanetti.it) · [GitHub](https://github.com/zannaStack)
