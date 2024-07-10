Il sistema utilizza per l'autenticazione le librerie [Microsoft Identity](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/?view=aspnetcore-8.0).

Il meccanismo di sessione è basato su cookie di sessione per cui sono state lasciate le configurazioni di default.

Alle funzionalità standard, è stata aggiunta la login con Active Directory che autentica l'utente interagendo con il servizio LDAP dell'amministrazione. Se l'autenticazione LDAP ha esito positivo, il sistema verifica che sia presente un profilo utente nell'anagrafica e quindi utilizza queste informazioni per generare il cookie di autenticazione.

Oggi sono disponibili due modalità di accesso:
- form-based, basata su inserimento di email e password. Consente la login con account gestiti dalle librerie di identity.
- dominio, basata su autenticazione LDAP con UPN e password di dominio.