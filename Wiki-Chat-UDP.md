##  Cosa si vuole realizzare? 
La realizzazione di una Chat UDP permette la simulare una chat di gruppo attraverso il collegamento su un server, i cui utenti, possono scambiarsi messaggi.
## Modifiche richieste allo studente:
1. Modificare Client per richiedere all'utente un "user name" affinche' possa essere inviato al server insieme ai messaggi.
2. Modificare il Client per dare una interfaccia grafica all'utente.
3. Modificare il Server per inviare gli ultimi 10 messaggi della CHAT e quindi la lista degli utenti collegati alla chat quando un nuovo utente si collega per la prima volta.
## Funzionamento
La connessione tra client e server viene stabilita attraverso l'utilizzo di un socket, cioè un canale che permette la comunicazione su una rete.
### CLIENT
Il client si connette alla porta di un server tramite un indirizzo IP, dopo la connessione, altri client inviano al server dei messaggi che verranno poi ricevuti dal client mettendosi in ascolto.
La ricezione dei messaggi avviene,grazie ad un DatagramPacket(con all'interno un buffer di byte), che permette l'invio di essi.
### SERVER
Il server accetta la richiesta di connessione inviata tempo prima dal client.
## Teoria
Un **client** è una componente hardware o software che permette lo scambio di dati attraverso una connessione con un server.

Un **server** è una componente hardware o software che fornisce i dati al client attraverso la connessione ad una rete.

