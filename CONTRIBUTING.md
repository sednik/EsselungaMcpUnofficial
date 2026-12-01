# Contribuire

Grazie per l'interesse nel progetto. Le contribuzioni sono benvenute, purché restino coerenti con il suo scopo: un server MCP non ufficiale, destinato a uso personale e privato.

## Prima di aprire una issue

- Cerca se il problema o la richiesta è già stata segnalata.
- Non inserire mai password, cookie, token, identificativi di sessione, indirizzi, ordini, dati Fidaty o screenshot contenenti dati personali.
- Per vulnerabilità o esposizione di dati segui [SECURITY.md](SECURITY.md), non aprire una issue pubblica.

## Proporre una modifica

1. Apri prima una issue per modifiche importanti o per nuovi endpoint.
2. Crea un branch a partire da `develop`.
3. Mantieni la modifica circoscritta e aggiorna README, changelog e appunti API quando necessario.
4. Esegui il controllo previsto dal progetto:

   ```powershell
   npm run typecheck
   ```

5. Apri una pull request verso `develop`, spiegando cosa cambia e come l'hai verificato.

## Regole per il codice e le API

- Non aggiungere credenziali, cookie, token, file `.env`, profili browser o sessioni al repository.
- Non introdurre meccanismi per aggirare login, CAPTCHA, 2FA, limiti o controlli di sicurezza.
- Non implementare checkout, pagamento o invio ordine.
- Tratta gli endpoint Esselunga come interni e instabili: documenta le osservazioni senza pubblicare dati personali.
- Mantieni `confirm: true` per ogni azione che modifica il carrello.

## Licenza delle contribuzioni

Inviando una pull request accetti che la tua contribuzione sia distribuita secondo la [licenza del progetto](LICENSE).

Il maintainer può accettare, rifiutare o chiedere modifiche a qualsiasi contributo.
