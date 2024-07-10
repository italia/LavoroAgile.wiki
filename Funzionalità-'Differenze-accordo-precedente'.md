Fra i pulsanti nella barra dei comandi, mostrata nel dettaglio di un accordo, è presente un pulsante che consente di visualizzare la differenza di un accordo con il suo predecessore.

La figura seguente mostra la posizione del pulsante ed un esempio di tabella.

![image.png](.attachments/image-2d37a10b-6804-4741-9499-104f814447c9.png)

![image.png](.attachments/image-85c198bc-6c09-4388-b8d0-0e647b43cafa.png)

Di seguito sono riportati dettagli utili sul funzionamento del codice JavaScript che compila la tabella del diff e su come aggiungere / nascondere campi.

Il codice che preleva la label da associare alla riga del dif, preleva  il valore di aria-label associato al campo o, in assenza di esso, il contenuto della label vicina.

Per i seguenti controlli è obbligatorio inserire aria-label (perché vengono ri-renderizzati da bootstrap):
- select
- in tutti quei campi che non hanno una label vicina

Per gli array (ad esempio ListaAttivita di Accordo), la gestione sopra riportata va effettuata nel template di elemento ma bisogna specificare anche il name per l'elemento. Questo evita il problema di etichettamento di elementi in più ed in meno fra le due istanze confrontate (fa si cioè che nel caso di attività in più o in meno rispetto all'accordo precedente, venga correttamente visualizzata la label descrittiva del campo).

Al click sul pulsante di apertura della dialog, il codice JavaScipt invoca l'endpoint `_/accordi/getaccordodiff?accordo1=ca49d5d3-40ba-49c7-93c6-e80c2d4621e4&accordo2=a8c56dc0-531a-4f72-92b2-f54a28d39ee3_`. Il codice fa poi uso della libreria `ObjectsComparer` per comparare due oggetti.

Per modificare le proprietà da considerare / ignorare, è necessario modificare la _factory_ `AccordoComparersFactory`, presente nell'assembly `Infrastructure`, namespace `Factories`.

# Differenze mostrate
NomeCognome
DataDiNascita
LuogoDiNascita
CodiceFiscale
Email
Telefono
PosizioneGiuridica
CategoriaFasciaRetributiva
StrutturaUfficioServizio
ResponsabileAccordo
CapoIntermedio
CapoStruttura
ReferenteInterno
Priorita_1
Priorita_2
DurataMesi
Modalita
FasceDiContattabilita
StrumentazioneUtilizzata
SaluteESicurezza
AccessoVPN
PrivacyEConsensoTrattamentoDati
FormazioneLavoroAgile
GiustificatoMotivoDiRecesso

Attivita
Risultati
DenominazioneIndicatore
TipologiaIndicatore
OperatoreLogicoIndicatoreTesto
TestoTarget
OperatoreLogicoIndicatoreNumeroAssoluto
NumeroAssolutoTarget
NumeroAssolutoDaTarget
NumeroAssolutoATarget
PercentualeIndicatoreDenominazioneNumeratore
PercentualeIndicatoreDenominazioneDenominatore
OperatoreLogicoIndicatorePercentuale
PercentualeTarget
PercentualeDaTarget
PercentualeATarget
OperatoreLogicoIndicatoreData
DataTarget
DataDaTarget
DataATarget