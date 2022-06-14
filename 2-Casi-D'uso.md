# Caso d’Uso CD1: Effettuo Prenotazione
**Scope**: Sistema Prenotazione Aerospin\
**Level**: Obiettivo Utente\
**Primary Actor**: Cliente\
**Stakeholders and Interests**:
* _**Cliente**_: Vuole acquistare un biglietto aereo in modo semplice ed intuitivo. vuole essere guidato durante l’esperienza di acquisto. Vuole poter scegliere una determinata tariffa, della quale vuole godere di benefici specifici. Vuole poter visualizzare la carta d’imbarco con il riassunto delle informazioni piú importanti
* _**Amministratore**_: Vuole effettuare operazioni di supervisione ed eventualmente delle modifiche, per esempio, nel caso di rimborsi
* _**Sistema**_: Elabora richieste del Cliente

**Preconditions**:
* Il cliente dispone di connessione a internet
* Il cliente si trova nella pagina `Home`
* Il cliente è autenticato

**Success Guaranteed (o Postconditions)**: Acquisto effettuato. Biglietto ricevuto via mail\
**Main Success Scenario (or Basic Flow)**:
1. Il cliente accede alla pagina `Search`
1. Il cliente inserisce i filtri di ricerca
1. Il sistema restituisce i voli in base alla scelta del cliente
1. Il cliente sceglie i voli desiderati (cambiando, se necessita, la data di partenza o arrivo di un giorno in avanti o indietro) e la tariffa
1. Il cliente inserisce i dati del passeggero
1. Il sistema procede alla pagina di checkout invitando il cliente a inserire i dati per il pagamento
1. Il cliente paga e il sistema effettua l’ordine
1. Il sistema aggiorna i posti disponibili per quel determinato volo
1. Il cliente riceve la conferma e il sistema invia il biglietto tramite email
1. L’utente viene reindirizzato alla pagina `Home`

**Extensions (or Alternative Flow)**:
* Il cliente chiude l’applicazione in un qualsiasi momento
* Il cliente seleziona il pulsante `Ricerca` per tornare indietro e cambiare la propria scelta
* Il pagamento viene respinto, il cliente viene invitato a provare nuovamente
* Il sistema fallisce in qualsiasi momento, il cliente viene informato e reindirizzato alla pagina `Result`

**Special Requirements**:
* Interfaccia utente intuitiva
* I prezzi saranno espressi in Euro
* Exceptions gestite con appositi Alerts

**Technology and Data Variation List**:
* Gli input del cliente avvengono tramite l’uso di tastiera e mouse
* Gli identificativi degli aeroporti devono seguire lo standard IATA
* I dati del pagamento seguono seguono lo standard ISO/IEC 7812
* Nel biglietto inviato viene stampato un QR Code 2D barcode format

**Frequency of Occurrence**: Continuo\
**Open Issues**: Check-in
