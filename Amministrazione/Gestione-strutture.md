Dal menù _Struttura PCM_ sarà possibile gestire le strutture censite nell'applicativo. Le pagine di questa sezione hanno lo scopo di consentire la manutenzione nel tempo delle strutture.

Cliccando sul sotto menù _Lista strutture_, sarà visualizzato l'elenco delle strutture censite a sistema. Da questa pagina si possono ricercare, modificare e cancellare le strutture. Dal sotto menù _Nuova struttura_, è invece possibile censire una nuova struttura.

Attraverso il parametro di configurazione `StruttureService` nell'`appsettings.json`, è possibile indicare al sistema se le strutture sono gestite internamente su DB o vengono recuperate da una fonte esterna. I valori supportati sono:

- `Infrastructure.Services.ZucchettiStruttureService, Infrastructure`
Integrazione con i servizi di Zucchetti per il recupero e la gestione delle strutture e dei loro responsabili

- `Infrastructure.Services.DatabaseStruttureService, Infrastructure`
Gestione interna su DB delle strutture e dei loro responsabili

Qualora si volesse implementare una nuova integrazione con una diversa fonte esterna, è necessario definire un nuovo `Service` che implementi l'interfaccia `IStrutturaService`.

Dato che le strutture fanno parte dell'anagrafica dell'accordo e che l'anagrafica stessa può essere alimentata da fonte esterna, quelli che seguono sono gli scenari ammissibili:

1. _Anagrafica fonte estrena e Strutture fonte esterna_
Per quanto riguarda le struttura, in amministrazione è possibile gestirne solo il referente interno.
Nell'accordo i campi di anagrafica forniti dal servizio esterno, sono bloccati e popolati in automatico.
E' possibile editare i responsabili.
Se la struttura recuperata da fonte esterna non è censita a database o è diversa da quella censita, il sistema effettua un censimento (o una modifica) della struttura censita.

2. _Anagrafica fonte esterna e Strutture gestite internamente_
Per quanto riguarda le struttura, in amministrazione è possibile gestirne tutte le informazioni.
Nell'accordo i campi di anagrafica forniti dal servizio esterno, sono bloccati e popolati in automatico.
E' possibile editare i responsabili.

3. _Nessuna integrazione esterna per l'anagrafica e Strutture gestite internamente_
Per quanto riguarda le struttura, in amministrazione è possibile gestirne tutte le informazioni.
Nell'accordo i campi di anagrafica, sono tutti editabili e la struttura la si può scegliere da un menù a tendina popolato con tutte le informazioni prelevata dal database.