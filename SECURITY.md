# Politica di sicurezza

## Versioni supportate

Viene supportata la versione più recente pubblicata sul branch `main`.

## Segnalare una vulnerabilità

Non aprire una issue pubblica per una vulnerabilità, per un'esposizione di dati o per un problema che coinvolga autenticazione, sessioni o cookie.

Usa la funzione **Report a vulnerability** nella scheda **Security** del repository, se è disponibile. In alternativa, contatta privatamente il maintainer tramite il profilo GitHub del repository e indica che si tratta di una segnalazione di sicurezza.

Includi una descrizione riproducibile, l'impatto stimato e una proposta di mitigazione, ma non inviare mai dati reali dell'account.

## Dati che non devono mai essere condivisi

Non inviare in issue, pull request, log, screenshot o messaggi:

- password, codici 2FA, cookie, `JSESSIONID`, token XSRF o altri token di sessione;
- file `.env`, `.esselunga-session.json` o profili browser;
- indirizzi, numeri di telefono, dati Fidaty, ordini, carrelli o dati di altre persone.

Se un segreto è stato pubblicato per errore, revocalo o rinnova la sessione immediatamente e segnala il problema in privato.

## Ambito

Sono particolarmente rilevanti problemi che possano esporre dati di sessione, consentire modifiche non confermate del carrello o aggirare i controlli di autenticazione. Il progetto non accetta contributi che tentino di aggirare CAPTCHA, 2FA, limiti di accesso o altre misure di sicurezza.
