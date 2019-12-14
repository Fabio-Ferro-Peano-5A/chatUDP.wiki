##  Cosa si vuole realizzare?
***
La realizzazione di una Chat UDP permette la simulazione di una chat di gruppo che potrà essere visualizzata tramite un interfaccia grafica, attraverso il collegamento su un server, i cui utenti, possono scambiarsi i messaggi.
## Modifiche richieste allo studente:
***
1. Modificare Client per richiedere all'utente un "user name" affinché possa essere inviato al server insieme ai messaggi.
2. Modificare il Client per dare una interfaccia grafica all'utente.
3. Modificare il Server per inviare gli ultimi 10 messaggi della CHAT e quindi la lista degli utenti collegati alla chat quando un nuovo utente si collega per la prima volta.
## Funzionamento
***
La connessione tra client e server verrà stabilita attraverso l'utilizzo di un socket, cioè un canale che permette la comunicazione su una rete, quindi avverrà subito la creazione del server, successivamente utilizzando il metodo **multi-threading** più utenti potranno accedere al server, dove essi saranno di grado di comunicare e scambiarsi i messaggi fra di loro.
Per visualizzare gli ultimi 10 messaggi che sono stati inviati tempo prima dai vari utenti ho creato una **arraylist** che li salva.
Abbiamo utilizzato la porta 1077 per il trasferimento dei file con il protocollo UDP.
### CLIENT
***
Il client si connette alla porta di un server tramite un indirizzo IP, dopo la connessione, altri client inviano al server dei messaggi che verranno poi ricevuti dal client mettendosi in ascolto.
La ricezione dei messaggi avviene,grazie ad un DatagramPacket(con all'interno un buffer di byte), che permette l'invio di essi. Utilizzando anche due Thread( **SendUserInputServer** e **ReceiveFromServerAndPrint** )
### SERVER
***
Il server accetta la richiesta di connessione inviata tempo prima dal client e appena riceve un messaggio lo emette in output.
## CLASSI UTILIZZATE
***
* InetAddress - è una classe necessaria per la rappresentazione di un indirizzo IP.
* DatagramSocket - è una classe che permette la creazione di un Socket, necessario per creare un canale di comunicazione 
  in cui inviare e ricevere pacchetti.
* Thread - è una classe che permette di gestire contemporaneamente più processi.
* DatagramPacket - è una classe che permette la creazione di pacchetti da inviare o ricevere.
* Scanner - è una classe per prendere gli input da tastiera inseriti dagli utenti.
* HashMap - è una Tabella, Struttura dati che viene utilizzata in questo caso, per salvare la coppia indirizzo IP, Porta 
  di ciascun client connesso.
* LinkedList - è una struttura dati utilizzata per salvare gli ultimi 10 messaggi della chat.
* Clients - è una classe per la gestione semplificata degli indirizzi IP e delle porte dei clients. Viene utilizzata per 
  la creazione dei ClientID necessari per spedire i pacchetti a tutti i client connessi e per essere a conoscenza di quali 
  sono i clients connessi al server.
## Teoria
***
Un **client** è una componente hardware o software che permette lo scambio di dati attraverso una connessione con un server.
Un **server** è una componente hardware o software che fornisce i dati al client attraverso la connessione ad una rete, quando riceve un messaggio,esso viene inoltrato a tutti gli utenti presenti nella chat.
Il **protocollo UDP**(User Datagram Protocol) permette la trasmissione di messaggi denominati **datagram** tra applicazioni software in esecuzione su computer diversi interconnessi in una rete internet.
Insieme ad esso esiste un altro protocollo denominato **TCP**(Trasmission Control Protocol) entrambi di livello trasporto, questo protocollo permette una connessione di un processo client ad un processo server in esecuzione su computer diversi interconnessi in una rete internet.
Il **Datagram** è un pacchetto le cui informazioni sono indipendenti dagli altri pacchetti di uno stesso computer di provenienza, ed è lungo 65535 byte.
Si utilizza il **DatagramSocket** per i socket e, si utilizza il **DatagramPacket** per i pacchetti.
Il **Socket** è un oggetto software che permette la comunicazione, l'invio e la ricezione di dati tra un programma client e un programma server su una rete. Di solito quando ne apriamo uno, nel socket sono memorizzati i dati ne del destinatario ne del mittente e successivamente invia una richiesta al sistema operativo che lo gestisce.
Un **Thread** è un sotto processo che viene suddiviso in due o in più parti, i vari Thread vengono poi eseguiti contemporaneamente.
Un **Interfaccia Grafica** acronimo di Graphical User Interface, indica una qualsiasi interfaccia utente che utilizzi elementi grafici per permettere l'accesso ai servizi forniti da un'applicazione o da un sistema operativo e la comunicazione di dati.
Una **Variabile** rappresenta un'area di memoria, in essa viene memorizzato qualsiasi valore acquisito dall'utente per mezzo della tastiera.
Nella dichiarazione delle variabili o costanti si procederà ad assegnare:
* un nome alla variabile.
* un tipo di dato, il quale permetterà al sistema di conoscere se la variabile memorizza una stringa o un numero.

Le variabili possono essere **statiche**(o di classe).
Per indicare che una variabile è statica nella dichiarazione si deve usare **static**.

