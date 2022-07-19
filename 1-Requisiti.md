# Requisiti Funzionali
## Requisiti Utente
> * **L'utente deve poter cercare voli e effettuarne l’acquisto**
> * **L’utente deve poter scegliere tra voli di solo andata oppure di andata e ritorno**
> * **L’utente deve poter scegliere tra diverse tariffe, in base ai vantaggi desiderati**
> * **L’utente deve potersi loggare (o registrare se è il primo utilizzo)**
> * **L’utente deve poter visualizzare i viaggi precedenti e futuri, mostrandone particolari dettagli**
> * **L’utente deve poter usare il form di assistenza dal quale può inviare una richiesta di supporto relativa a particolari problematiche**
> * **L'utente amministratore deve poter loggare e aggiungere o modificare i dipendenti dell'azienda
> * **L'utente dipendente addetto ai voli deve poter aggiungere un volo ai voli acquistabili
## Requisiti di Sistema
> * **Il sistema permette di cercare soluzioni volo esclusivamente per date future**
> * **Il sistema permette di selezionare aeroporto di partenza e arrivo (tra quelli nella base di dati), l’opzione “Solo Andata” oppure “A/R” e le relative date**
> * **Il sistema permette l’acquisto di biglietti unicamente per l’utente autenticato, un passeggero alla volta**
> * **Una volta che l’acquisto è confermato il sistema deve inviare una mail contenente i biglietti all’indirizzo email dell’utente**
> * **Il sistema deve essere in grado di trovare gli ordini effettuati dall’utente autenticato**
> * **Il sistema deve mostrare in tempo reale le modifiche effettuate dai dipendenti
> * **Il sistema deve saper indirizzare alla pagina giusta l'utente in base al tipo di credenziali inserite

***

# Requisiti Non Funzionali
## Requisiti del Prodotto
> * **Disponibilità: il sistema deve essere fruibile 24/7**
> * **Tollerante ai guasti: il sistema deve essere in grado di gestire fallimenti**
> * **Il sistema deve garantire la disponibilità dei risultati entro brevi tempistiche**
> * **L’interfaccia utente deve essere accessibile in maniera semplice ed intuibile**
> * **L’interazione con l’utente deve essere garantita in tempi brevi**
## Requisiti Organizzativi
> * **Il progetto verrà realizzato in linguaggio Java**
> * **L’architettura del progetto segue il pattern MVC**
> * **L’interfaccia grafica verrà realizzata con JavaFX**
> * **La base dati viene ospitata su Google Cloud Platform per garantire la disponibilità globale dei dati**
> * **Verrà utilizzato MySQL per gestire la persistenza dei dati e Hibernate per l’Object-relational mapping**
> * **Il pagamento non viene gestito internamente**
## Requisiti Esterni
> * **Il sistema non deve visualizzare informazioni relative a ordini di altri utenti**
> * **Il sistema deve impedire tecniche di SQL injection**
> * **Le informazioni sensibili contenute in database non devono essere mantenuti nella Cache dopo eventuali query**
## Requisiti di Dominio
> * **I prezzi vengono espressi in Euro**
> * **Ogni volo dispone di 220 posti visto che la flotta della compagnia è composta da un unico tipo di Aeromobile**
> * **Gli identificativi degli Aeroporti seguono Standard IATA**
> * **I voli partono tra le ore 06:00 e le ore 23:00 (policy low-cost)**
> * **Non è possibile acquistare voli di Andata Ritorno in giornata (policy low-cost)**
> * **I dipendenti vengono identificati con numeri da 0 a 3