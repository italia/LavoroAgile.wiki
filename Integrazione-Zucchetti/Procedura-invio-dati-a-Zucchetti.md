Al sistema Zucchetti, vengono inviate due informazioni:
- Le giornate lavorative
- Le attività dell'accordo (mappate in Attività, Commesse, Entità libere)

## Invio giornate lavorative
Le giornate vengono inviate una ad una attraverso il servizio fsendjustify. Il codice considera come positive le richieste per cui Zucchetti risponde con i codici:
- 0715, significa che esiste già un giustificativo identico per quella data
- 0756, significa che non è consentito inserire giustificativi per quel giorno (ad esempio perché è un ferstivo)
- 0744, significa che è stata superata la scadenza per effettuare la richiesta

Nel caso in cui la richiesta contenga un riferimento ad un accordo per il quale bisogna eliminare giornate (ad esempio perché l'accordo per cui si stanno inviando le giornate nasce a seguito della chiusura per revisione di un accordo) il sistema, prima di inviare le giornate del nuovo accordo, procede all'eliminazione delle giornate di lavoro agile dell'accordo precedente non fruite, attraverso il servizio hfwe_fdeletereq. Il sistema considera positivo il codice di errore 0501 restituito da Zucchetti nel caso in cui la giornata non sia cancellabile da Zucchetti (ad esempio perché non esiste o perché fa riferimento ad un mese per cui è già girata la procedura Zucchetti di consolidamento dei giustificativi).

## Invio attività
L'invio delle attività di accordo si articola nei seguenti passi:
1. Censimento Attività (corrispondente all'accordo), Commessa (ne crea una specifica per l'accordo), Attività libera (una per ogni attività specifica di accordo). Il codice considera come positivo il caso in cui il servizio indichi "Chiave già utilizzata.", che indica che l'entità è già censita. Servizio utilizzato fwsztsanag.
2. Linking entità attività - commesse (2 standard corrispondente a formative, non programmabile + 1 specifica dell'accordo). Servizio fwsztsrelstruct.
3. Invia associativa utente-commessa con servizio fwsztsanag.
   1. Se il servizio risponde con "Attribuzione già definita per il periodo", elimina associazione utente-commessa con servizio fwsztsanag e ritenta associazione reinvocando servizio fwsztsanag.
   2. Se il servizio va in eccezione, elimina associazione utente-commessa con servizio fwsztsanag e imposta commessa come non visibile con il servizio fwsztsanag