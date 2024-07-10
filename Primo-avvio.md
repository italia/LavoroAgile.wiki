# Introduzione
Dopo aver inizializzato il database attraverso l'esecuzione degli script o facendo girare il job di migrazione, si può procedere con le operazioni di primo avvio.

Le informazioni riportate in questa pagina fanno riferimento ad una installazione in cui sia disattiva l'integrazione con Zucchetti e sia attiva la modalità di accesso alle strutture salvate su database.

Si fa altresì riferimento ad una installazione su macchina di sviluppo (quindi accesso in `localhost` e server di posta e SQLServer dockerizzati in locale).

Avviare il progetto `PCM-LavoroAgile` quindi aprire in un browser la pagina `https://localhost:44380`.

Il sistema mostrerà la pagina di login come riporta la figura seguente.

![image.png](.attachments/image-677ed9fd-5bb0-4b5c-9a08-29c3fc127085.png)

Se fosse attiva l'integrazione con LDAP, alla sinistra del pulsante di login sarebbe presente un altro pulsante che verificherà le credenziali attraverso l'Active Directory.

![image.png](.attachments/image-f60d9656-bc64-4a3b-9ba4-480b36e84e25.png)

Accedere digitanto le credenziali di admin (riportate anche nel file di configurazione dell'app): `admin@lavoroagile.it / Password.1` e cliccando sul pulsante _Log in_.

# Cambio password admin

Cliccare sul pulsante _Cambia password_ mostrato nella barra in alto.

![image.png](/.attachments/image-a6d56113-b79a-476b-aa21-b45e9aee09c3.png)

Digitare la vecchia password, la nuova e la conferma per modificare la password dell'utente admin.

# Censimento utenti

Selezionare _Utenti/Ruoli_ -> _Nuovo utente_, per accedere alla finestra di creazione di un account utente. Inserire le informazioni richieste e quindi cliccare sul pulsante _Register_ per registrare il nuovo account. E' eventualmente possibile associare all'utente il ruolo di amministratore, selezionando _Administrator_ dal menu a tendina _User role_.

![image.png](.attachments/image-566e2245-1994-47e8-b33d-d4d2d2666094.png)

Non è obbligatorio inserire una password, comportamento utile nel caso in cui si utilizzi l'autenticazione LDAP. Nel caso in cui non si voglia utilizzare l'integrazione con il dominio, è necessario digitare una password per consentire all'utente di accedere al sistema.

# Censimento delle componenti della segreteria tecnica

Selezionare _Segreteria tecnica_ -> _Gestione utenti_ per visualizzare la finestra che consente di gestire i componenti della segreteria tecnica.

Ad oggi da questa finestra non è possibile impostare una password per l'utente di segreteria tecnica e la produra di salvataggio creerà un'utenza senza password nel caso in cui il valore digitato nel campo _email utente_ non venisse trovato in base dati.
Per risolvere il problema, ad oggi si consiglia di censire l'utente e poi inserirne la mail in questa finestra.

Aggiungere i componenti della segreteria tecnica.

![image.png](.attachments/image-f8b27fac-94e8-4db4-a02c-fcf50ed0869b.png)

# Censimento delle strutture

Selezionare  _Struttura PCM_ -> _Nuova struttura_ per censire almeno una struttura.

In questa maschera, per le informazioni sui responsabili di struttura e per il referente interno, valgono le stesse indicazioni fornite nel paragrafo precedente: se non si utilizza l'integrazione LDAP è consigliabile censire l'utente prima di utilizzarlo nella maschera di censimento/modifica di una struttura.

Con queste informazioni il sistema è pronto per consentire la gestione degli accordi di lavoro agile.

Fare riferimento alle altre pagine della documentazione per maggiori informazioni sull'applicativo.