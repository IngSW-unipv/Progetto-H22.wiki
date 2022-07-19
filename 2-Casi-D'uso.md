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
* Gli identificativi degli aeroporti devono seguire lo standard _IATA_
* I dati del pagamento seguono seguono lo standard _ISO/IEC 7812_
* Nel biglietto inviato viene stampato un _QR Code 2D Barcode format_

**Frequency of Occurrence**: Continuo\
**Open Issues**: Check-in

***

# Caso d’Uso CD2: Registrazione Utente
**Scope**: Sistema Prenotazione Aerospin\
**Level**: Obiettivo Utente\
**Primary Actor**: Cliente\
**Stakeholders and Interests**:
* _**Cliente**_: Vuole registrarsi in modo semplice per poter acquistare viaggi 
* _**Sistema**_: Elabora richieste del Cliente

**Preconditions**: 
* Il cliente dispone di connessione a internet
* Il cliente si trova nella pagina `Home`

**Success Guaranteed (o Postconditions)**: Registrazione avvenuta con successo\
**Main Success Scenario (or Basic Flow)**:
1. Il cliente seleziona il pulsante `Accedi`
1. Il cliente inserisce le proprie credenziali
1. Il cliente seleziona il pulsante `REGISTRATI`
1. Il sistema dopo aver controllato la correttezza dei dati inseriti conferma l’avvenuta registrazione
1. Il cliente viene reindirizzato alla pagina `Account`

**Extensions (or Alternative Flow)**:
* Il cliente chiude l’applicazione in un qualsiasi momento
* In caso di errore nei dati inseriti il sistema suggerisce l’errore
* Se viene inserita una email già in database, il sistema avvisa che l’utente è già esistente

**Special Requirements**:
Le descrizioni dei campi di inserimento devono essere di facile interpretazione\
**Technology and Data Variation List**:
* Il campo _email_ deve seguire il formato valido (mail@esempio.dominio)
* Il campo _password_ deve seguire il formato valido (_REGEX_ definito nel codice)

**Frequency of Occurrence**: Singola\
**Open Issues**:

***

# Caso d’Uso CD3: Autenticazione Utente
**Scope**: Sistema Prenotazione Aerospin\
**Level**: Obiettivo Utente\
**Primary Actor**: Cliente, Admin o Dipendente\
**Stakeholders and Interests**:
* _**Cliente**_: Vuole autenticarsi per poter utilizzare il servizio
* _**Sistema**_: Elabora richieste dell'Utente

**Preconditions**: 
* L'utente dispone di connessione a internet
* L'utente si trova nella pagina `Home`
* L'utente si è già registrato

**Success Guaranteed (o Postconditions)**: Autenticazione avvenuta con successo\
**Main Success Scenario (or Basic Flow)**:
1. L'utente seleziona il pulsante `Accedi`
1. L'utente inserisce le proprie credenziali
1. L'utente seleziona il pulsante `LOGIN`
1. Il sistema controlla la correttezza dei dati inseriti
1. L'utente viene reindirizzato alla pagina `Account`

**Extensions (or Alternative Flow)**:
* L'utente chiude l’applicazione in un qualsiasi momento
* In caso di errore nei dati inseriti il sistema suggerisce l’errore

**Special Requirements**:
La descrizione dell’errore di inserimento non deve essere troppo specifica\
**Technology and Data Variation List**:
* Il campo _email_ deve seguire il formato valido (mail@esempio.dominio)
* Il campo _password_ deve seguire il formato valido (_REGEX_ definito nel codice)

**Frequency of Occurrence**: Ad ogni utilizzo del programma\
**Open Issues**:

***

# Caso d’Uso CD4: Gestione Prenotazioni
**Scope**: Sistema Gestione Prenotazione Aerospin\
**Level**: Obiettivo Utente\
**Primary Actor**: Cliente\
**Stakeholders and Interests**:
* _**Cliente**_: Vuole visualizzare informazioni riguardanti i suoi viaggi
* _**Sistema**_: Elabora richieste utente

**Preconditions**:
* Il cliente dispone di connessione a internet
* Il cliente si trova nella pagina `Home`
* Il cliente è autenticato

**Success Guarantee (or Postconditions)**: Informazioni fruite\
**Main Success Scenario (or Basic Flow)**:
1. Il cliente seleziona il pulsante `ACCOUNT`
1. Il sistema restituisce l’elenco delle prenotazioni effettuate
1. Il cliente può selezionare un particolare ordine e visualizzarne i dettagli

**Extensions (or Alternative Flow)**:
* Il cliente chiude l’applicazione in un qualsiasi momento
* Il cliente non ha uno storico ordini, nessun ordine visualizzato

**Special Requirements**:
Interfaccia Utente semplice ed intuitiva\
**Technology and Data Variation List**:\
**Frequency of Occurrence**: Continuo\
**Open Issues**:

***

# Caso d’uso CD5: Richiesta Assistenza
**Scope**: Sistema Gestione Prenotazione Aerospin\
**Level**: Obiettivo Utente\
**Primary Actor**: Cliente\
**Stakeholders and Interests**:
* _**Cliente**_: vuole ricevere assistenza su un determinato tema
* _**Sistema**_: elabora richieste utente

**Preconditions**:
* Il cliente dispone di connessione a internet
* Il cliente si trova nella pagina `Home`
* Il cliente è autenticato

**Success Guarantee (or Postconditions)**: Richiesta inviata al supporto Aerospin via email\
**Main Success Scenario (or Basic Flow)**:
1. Il cliente seleziona il pulsante `ACCOUNT`
1. Il cliente seleziona il pulsante `RICHIEDI ASSISTENZA`
1. Il cliente seleziona l’argomento del problema
1. Il cliente scrive un messaggio per il supporto nell’apposito campo 
1. Il cliente seleziona il pulsante `INVIA`
1. Il sistema, dopo il successo dell’operazione, avvisa il cliente
1. Il cliente viene reindirizzato alla pagina `Account`

**Extensions (or Alternative Flow)**:
Il cliente chiude l’applicazione in un qualsiasi momento\
**Special Requirements**:
Interfaccia Utente semplice ed intuitiva\
**Technology and Data Variation List**:
**Frequency of Occurrence**: Continuo\
**Open Issues**:

***

# Caso d’uso CD6: Aggiunta Dipendente
**Scope**: Sistema Amministratore\
**Level**: Obiettivo Utente\
**Primary Actor**: Amministratore\
**Stakeholders and Interests**:
* _**Amministratore**_: vuole aggiungere un nuovo dipendente
* _**Sistema**_: elabora richieste utente

**Preconditions**:
* L'amministratore dispone di connessione a internet
* L'amministratore si trova nella pagina `Account`
* L'amministratore è autenticato

**Success Guarantee (or Postconditions)**: Dipendente aggiunto\
**Main Success Scenario (or Basic Flow)**:
1. L'amministratore compila il campo `Email`
1. L'amministratore compila il campo `Password`
1. L'amministratore seleziona il tipo di dipendente da aggiungere
1. L'amministratore seleziona il pulsante `Aggiungi`

**Extensions (or Alternative Flow)**:
* L'amministratore chiude l’applicazione in un qualsiasi momento
* In caso di errore nei dati inseriti il sistema suggerisce l’errore
* Se viene inserita una email già in database, il sistema aggiorna la password relativa 

**Special Requirements**:
Interfaccia Utente semplice ed intuitiva\
**Technology and Data Variation List**:
**Frequency of Occurrence**: Continuo\
**Open Issues**:


***

# Caso d’uso CD7: Rimozione Dipendente
**Scope**: Sistema Amministratore\
**Level**: Obiettivo Utente\
**Primary Actor**: Amministratore\
**Stakeholders and Interests**:
* _**Amministratore**_: vuole rimuovere un dipendente
* _**Sistema**_: elabora richieste utente

**Preconditions**:
* L'amministratore dispone di connessione a internet
* L'amministratore si trova nella pagina `Account`
* L'amministratore è autenticato

**Success Guarantee (or Postconditions)**: Dipendente rimosso\
**Main Success Scenario (or Basic Flow)**:
1. L'amministratore seleziona l'utente da rimuovere dalla lista
1. L'amministratore seleziona il pulsante `Rimuovi`

**Extensions (or Alternative Flow)**:
* L'amministratore chiude l’applicazione in un qualsiasi momento
* L'amministratore tenta di eliminare il proprio utente

**Special Requirements**:
Interfaccia Utente semplice ed intuitiva\
**Technology and Data Variation List**:
**Frequency of Occurrence**: Continuo\
**Open Issues**:

***

# Caso d’uso CD8: Aggiunta di un volo
**Scope**: Sistema Amministratore\
**Level**: Obiettivo Utente\
**Primary Actor**: Dipendente addetto ai voli\
**Stakeholders and Interests**:
* _**Dipendente**_: vuole aggiungere un volo
* _**Sistema**_: elabora richieste utente

**Preconditions**:
* Il dipendente dispone di connessione a internet
* Il dipendente si trova nella pagina `Account`
* Il dipendente è autenticato

**Success Guarantee (or Postconditions)**: Volo Aggiunto\
**Main Success Scenario (or Basic Flow)**:
1. Il dipendente seleziona l'aeroporto di partenza
1. Il dipendente seleziona l'aeroporto di arrivo
1. Il dipendente seleziona la data
1. Il dipendente seleziona il pulsante `Aggiorna` per poter visualizzare i voli di quella giornata
1. Il dipendente compila i campi per l'ora di partenza
1. Il dipendente compila i campi per l'ora di arrivo
1. Il dipendente compila il campo per il prezzo del volo
1. Il dipendente compila il campo per i posti disponibili sul volo
1. Il dipendente compila il campo per il numero del volo
1. Il dipendente seleziona il pulsante `Aggiungi`

**Extensions (or Alternative Flow)**:
* Il dipendente chiude l’applicazione in un qualsiasi momento
* In caso di errore nei dati inseriti il sistema suggerisce l’errore 

**Special Requirements**:
Interfaccia Utente semplice ed intuitiva\
**Technology and Data Variation List**:
**Frequency of Occurrence**: Continuo\
**Open Issues**:
