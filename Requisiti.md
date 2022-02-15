# Requisiti Funzionali
## Requisiti Utente
> * **L'utente cliente deve poter cercare voli e effettuarne l’acquisto**
> * **L’utente deve potersi loggare (o registrare, se cliente) e visualizzare la pagina opportuna, se si tratta di cliente oppure dipendente**
> * **L’utente cliente deve poter visualizzare i viaggi precedenti e futuri, con la possibilità di effettuare modifiche su questi ultimi**
> * **L’utente dipendente deve poter accedere alla gestione di personale, flotta o rotte ed effettuare le relative operazioni**
> * **L’utente con permessi di dipendente viene registrato da un altro dipendente, attraverso la pagina di gestione personale. Il primo utente sarà Admin, che potrà registrare i primi dipendenti**
> * **L’utente cliente deve poter usare il form di assistenza ed inviare una richiesta**
## Requisiti di Sistema
> * **Il sistema permette di cercare soluzioni volo esclusivamente per date future**
> * **Il sistema permette di selezionare aeroporto di partenza e arrivo (tra quelli nella base di dati), l’opzione “Solo Andata” oppure “A/R” e le relative date**
> * **Il sistema permette l’acquisto di biglietti unicamente per l’utente registrato**
> * **Ad ogni acquisto deve essere associato un identificatore univoco che viene visualizzato una volta completato**
> * **Il sistema deve inviare una mail contenente i dettagli dell’acquisto all’indirizzo del determinato utente**
> * **In base ai dati di login inseriti il sistema deve essere in grado di distinguere tra cliente e dipendente, per poi indirizzare alla pagina adatta**

***

# Requisiti Non Funzionali
## Requisiti del Prodotto
> * **Disponibilità: il sistema deve essere fruibile 24/7**
> * **Tollerante ai guasti: il sistema deve essere in grado di gestire fallimenti**
> * **L’interfaccia utente deve essere accessibile in maniera semplice ed intuibile**
> * **L’interazione con l’utente deve essere garantita in tempi brevi**
## Requisiti Organizzativi
> * **Il progetto verrà realizzato in linguaggio Java**
> * **L’interfaccia grafica verrà realizzata con JavaFX**
> * **Verrà utilizzato MySQL per la storicizzazione dei dati**
## Requisiti Esterni
> * **Il sistema non deve rivelare agli operatori nessun dato dell'utente oltre al nome ed al numero identificativo, o eventuali info prettamente necessarie**
## Requisiti di Dominio
> * **I prezzi vengono espressi in Euro**
> * **Gli identificativi degli Aeroporti seguono Standard IATA (lato Cliente) e ICAO (lato Dipendente)**
> * **Ogni volo ha un Indice di Costo che varia in base alla distanza da percorrere: ciò serve per stabilire la durata di voli a lunga o breve distanza. Un volo di 300 Miglia Nautiche non viene effettuato alla stessa velocità di un volo da 1000 Miglia Nautiche**
> * **La distanza di volo, lato Dipendente (per la Gestione Rotte), viene espressa in Miglia Nautiche**
> * **La velocità di un velivolo viene espressa in Nodi**
> * **La durata di un volo è espressa in Ore**

