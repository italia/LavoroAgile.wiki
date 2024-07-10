In questa sezione vengono riportate informazioni sui meccanismi di profilazione ed autorizzazione implementati nell'applicativo.

Ogni utente può appartenere ad uno o più ruoli, ai quali all'interno dell'applicativo sono assegnate specifiche funzionalità. L'applicazione è basata su un modello di struttura a tre livelli, ognuna con il proprio dirigente:
* la struttura apicale, detta anche _Dipartimento_
* la struttura intermedia, detta anche _Ufficio_
* la struttura inferiore, detta anche _Servizio_.

Sono gestiti i seguenti ruoli:

- **Utente**: tutti gli utenti dell'applicativo hanno questo ruolo che abilita alle funzionalità necessarie per effettuare una domanda di smart working.
- **Responsabile dell'accordo**: questo ruolo abilita all'approvazione e sottoscrizione di una richiesta di accordo per il lavoro agile, nonchè alla valutazione finale di un accordo. E' il ruolo assegnato al capo servizio.
- **Capo Intermedio**: originariamente parte integrante del processo di approvazione di una richiesta di accordo, oggi è un ruolo che consente unicamente di dare visibilità al capo ufficio degli accordi sottoscritti dai dipendenti dei servizi sotto la responsabilità del dirigente.
- **Capo Struttura**: originariamente parte integrante del processo di approvazione di una richiesta di accordo, oggi è un ruolo che consente unicamente di dare visibilità al capo dipartimento degli accordi sottoscritti dai dipendenti degli uffici e dei servizi sotto la responsabilità del dirigente.
- **Referente Interno**: sono figure associate alle strutture ed hanno il compito di supportare i dipendenti nella compilazione delle richieste di accordo. Il ruolo, abilita all'inserimento di note in fase di compilazione di un accordo.
- **Segreteria Tecnica**: sono figure configurate dall'amministratore e componenti della segreteria tecnica dell'amministrazione. Questo ruolo da accesso a tutti gli accordi ed ha lo scopo di supportare gli uffici del dipartimento del personale nelle azioni si controllo.

I ruoli posseduti dal dipendente, sono identificati all'atto dell'accesso al sistema. In questa fase, qualora l'utente risulti identificato in uno di essi, il sistema aggiunge dei `claims` al cookie di sessione al fine di autorizzare le diverse figure ad accedere alle funzionalità specifiche di ogni ruolo.