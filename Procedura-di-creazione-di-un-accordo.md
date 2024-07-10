# Panoramica
Questa pagina documenta i flussi di generazione di un accordo. Lo scopo della pagina è quello di documentare le interazioni fra l'app di gestione degli accordi e le fonti esterne (ad oggi Zucchetti).
Sono descritte le procedure scatenate dai seguenti trigger:
- Utente avvia la definizione di un nuovo accordo
- Utente salva la definizione dell'accordo (primo salvataggio dell'accordo)
- Utente salva un accordo
- Utente chiede rinnovo/revisione di un accordo

# Utente avvia la definizione di un nuovo accordo
Quando l'utente clicca sulla card _Nuovo accordo_, viene invocato l'endpoint `Create` del controller `Accordi`.

Il controller invoca il metodo `InitCreateAccordoAsync` del service `AccordoService` il quale invoca l'extension method per il popolamento dell'anagrafica utente.

L'extension method, richiede l'anagrafica all'`IPersonalDataProviderService` e quindi con le informazioni ricevute dal provider, inizializza la sezione anagrafica dell'accordo, impostando allo stesso tempo le informazioni su struttura, superiori gerachici dell'utente (capo struttura, capo intermedio, dirigente responsabile e responsabile dell'accordo) e sul referente interno della struttura (persona designata a fornire supporto all'utente durante il ciclo di vita dell'accordo).

Il provider di identità Zucchetti (che implementa l'`IPersonalDataProviderService`):
- interroga l'anagrafica Zucchetti attraverso la mail dell'utente (vedi [Integrazione Zucchetti](Integrazione-Zucchetti) per i dettagli)
- verifica la presenza della struttura nella base dati creandola nel caso in cui non dovesse esistere o aggiornandone i dirigenti qualora queste informazioni siano state aggiornate in Zucchetti. Ad oggi il censimento della struttura è necessario per consentire il funzionamento della procedura di ricerca di accordi da parte dei dirigenti, che si basa sulla verifica dell'associazione dirigente-struttura e dell'associazione dirigente-accordo. Quest'ultima associazione viene considerata per implementare il caso di utente che modifica a mano i riferimenti gerarchici sull'accordo (operazione possibile fino a quando l'accordo non è stato inviato).

# Utente salva accordo in fase di definizione
Il salvataggio dell'accordo, invoca l'endpoint `Create` del controller `Accordi`. 

Il controller invoca il `CreateAccordoAsync` del servizio degli accordi.

Il servizio verifica che non esista già un accordo in corso, nel qual caso solleva l'eccezione _Esiste già un accordo in corso._, bloccando di fatto la procedura di salvataggio.

Se non esistono accordi in corso per il dipendente, il servizio: 
- Effettua il calcolo delle giornate di lavoro agile
- Effettua il controllo (ed eventuale creazione) sui profili dei dirigenti coinvolti dall'accordo.
- Salva in base dati l'accordo.

# Utente salva un accordo
Il salvataggio dell'accordo, invoca l'endpoint `Edit` del controller `Accordi`.

Il controller invoca l'`UpdateAccordoAsync` del servizio degli accordi.

Il servizio si occupa di effettuare il calcolo delle giornate dell'accordo, di controllare la presenza di profili utenti per i dirigenti interessati dall'accordo (eventualmente creandoli) ed infine nel salvataggio dei dati dell'accordo.

# Utente chiede rinnovo/revisione di un accordo
La richiesta di un rinnovo/revisione, invoca l'endpoint `Rinnova` del controller `Accordi`.

La discriminazione fra rinnovo e revisione avviene per mezzo del booleano `revisioneAccordo` ricevuto dall'endpoint.

Il controller invoca il servzio `RinnovaAccordoAsync` del service dell'accordo, il quale:
- effettua un clone dell'accordo in base dati
- recupera il dettaglio dell'accordo appena creato
- invoca il `SetAnagrafica`. Questa azione è necessaria per receperire eventuali modifiche ai dati anagrafici della persona o alla struttura di appartenenza.
- Effettua il controllo (ed eventuale creazione) sui profili dei dirigenti coinvolti dall'accordo.
- Aggiorna i dati sull'accordo
- Se si tratta di una revisione, ricalcola la pianificazione delle giornate ed aggiorna i dati dell'accordo.