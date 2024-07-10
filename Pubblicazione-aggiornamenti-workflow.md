Per evitare di doversi connettere all'engine di workflow e modificare direttamente da dashboard i flussi, il sistema carica automaticamente i flussi a partire dalle loro definizioni JSON.

Tutte le definizioni sono salvate all'interno della cartella _Workflows_ del frontend di lavoro agile.

Non potendo coesistere due definizioni uguali per lo stesso flusso, è stata creata una web app dedicata alla definizione (_PCM-WorkflowDefinition_), che storicizza i flussi in un database SQLLite.

Per esportare un aggiornamento di un flusso:
1. Avviare il designer
2. Modificare il flusso e pubblicare le modifiche
3. Esportare il flusso e copiare il file json nella cartella Workflows