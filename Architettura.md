# Vista logica
La figura seguente mostra la vista logica dell'applicazione.

![Lavoro agile.jpg](.attachments/Lavoro%20agile-918cd0c4-b91c-46fa-b1a1-33b7538662c9.jpg).

# Componenti dell'architettura
L'architettura si compone essenzialmente di una Web App ed un database SQL Server. I tre sistemi mostrati nella parte destra della figura, rappresentano sistemi esterni con cui interagisce l'applicazione.

Seguono i dettagli delle componenti.

## Web App
La web app, aggiornata alla release 8 del framework `Microsoft .NET` contiene al suo interno 3 componenti funzionali:
- L'applicazione vera e propria, realizzata secondo il paradigma Model-View-Controller, sviluppata interamente in C# e Javascipt con le viste realizzate attraverso la tecnologia `razor`.
- L'engine di workflow, realizzato con [Elsa 2](https://elsa-workflows.github.io/elsa-core/), su cui sono stati disegnati i flussi approvativi e di verifica del raggiungimento della data di recesso pianificata per gli accordi.
- La libreria [CAP](https://cap.dotnetcore.xyz/), utilizzata per la comunicazione asincrona verso il sistema Zucchetti, verso il sistema INAIL e per l'invio di alcune email.

Per quanto concerne la parte di autenticazione, l'applicazione fa uso del framework `Microsoft Identity`, cui è stata aggiunta l'autenticazione su Dominio.

## Database SQL Server
L'interazione con il database è mediata da `Entity Framework 8` e contiene tre _schema_:
- _dbo_, su cui sono definite le tabelle specifiche del dominio applicativo
- _cap_, in cui sono definite le tabelle a supporto della libreria utilizzata per la comunicazione asincrona con i sistemi esterni
- _Elsa_, in cui sono definite le tabelle a supporto del motore di workflow

## Active Directory
L'interazione con l'active directory avviene solo nel momento di accesso all'applicativo ed avviene attraverso _UPN_ e password di dominio.

## Zucchetti
L'interazione con Zucchetti, avviene:
- in lettura (chiamata diretta), per prelevare le informazioni sull'anagrafica della persona
- in scrittura (chiamata mediata dal sistema di code), per inviare giornate ed attività al modulo _ZTimesheet_. Questa azione si scatena a seguito della sottoscrizione dell'accordo.

## INAIL
L'interazione con il sistema INAIL avviene attravero l'ivocazione di `REST API` esposte dal Ministero del Lavoro