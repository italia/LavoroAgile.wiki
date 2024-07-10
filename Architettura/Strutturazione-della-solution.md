La figura seguente mostra uno screenshot della soluzione, così come mostrata dal _solution explorer_ di Microsoft Visual Studio 2022.

![image.png](.attachments/image-f4f05e31-ae2f-44d0-a0b5-1f1401666fcb.png)

Nella cartella `test` sono presenti una serie di test unitari, realizzati con la libreria _XUnit_.

# Assembly dell'applicazione
La soluzione principale, contenuta nella cartella `src`, si compone dei seguenti assembly:
- `Domain`, contiene la definizione delle entità di dominio, le interfacce di servizi e repository ed i settings applicativi.
- `Infrastructure`, contiene i database context, le implementazioni dei repository, i servizi e le _custom activities_ utilizzate nei workflow Elsa.
- `PCM-LavoroAgile`, costituisce l'applicazione principale e, oltre alle pagine `razor` delle viste, definisce i controller ed i view model. Ingloba altresì il motore di workflow.
- `PCM-MonitoringDashboard`, è una applicazione web che contiene la dashboard del sistema di Workflow ed il sistema di monitoraggio delle code.
- `PCM-WorkflowDefinition`, è un monolite contenente motore e dashboard del database. E' stata concepita per agevolare la creazione dei workflow senza doversi necessariamente collegare all'istanza di produzione. Si appoggia ad un database _SQLLite_, aggiunto al repository GIT. Per informazioni sull'uso di questa applicazione, fare riferimento alla pagina [Pubblicazione aggiornamenti workflow](Pubblicazione-aggiornamenti-workflow).