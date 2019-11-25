[OBIETTIVO]

L'obiettivo del progetto ci porta a creare la simulazione di una chat di gruppo. Tale chat dovrà essere ispirata alla seguente applicazione di messaggistica più popolare, ovvero "WhatsApp".
![](https://i0.wp.com/okandroid.net/wp-content/uploads/2015/01/whatsapp_web_mensajes.jpg)
***
[SVILUPPO]

Per raggiungere tale scopo sono state usate cinque classi, di cui tre per il client (ChatUDPclient, ReceiveFromServerAndPrint e SendUserInputToServer) e due per il server (ServerUDPEcho, UDPEcho). Ogni classe è stata adattata al sistema multi-threading che permette la comunicazione di più client in un solo server ed ha una funzione particolare:
- ChatUDPclient [MAIN]: crea i threads necessari per inviare i messaggi e mostrarli all'utente, e si appoggia alle classi ReceiveFromServerAndPrint e SendUserInputToServer
- ReceiveFromServerAndPrint : si occupa di ricevere i messaggi da parte del server e di convertirli in modo tale da renderli leggibili (quindi li converte da byte a string)
- SendUserInputToServer: permette all'utente di scrivere il messaggio, una volta scritto converte quella stringa in un array di byte dove lo andrà a mettere in un datagramma specificando indirizzo, messaggio da inviare e la porta del server a cui ci si vuole collegare 
- ServerUDPEcho [MAIN]: gestisce l'apertura e la chiusura della stanza virtuale aperta dell'host, nella quale vengono visualizzati i messaggi
- UDPEcho: alla ricezione del messaggio memorizza il mittente creandogli un clientID, dove verrà immesso nella lista dei client connessi.

***
[TEORIA DEI PROTOCOLLI UDP/TCP]

Il protocollo UDP permette il trasferimento di dati tra uno o più client ed un server. Ciò è possibile perché sfrutta i metodi socket e datagram. Il metodo socket in questo protocollo apre la connessione tra un client ed un server, e in esso non vi sono memorizzati i dati ne del destinatario ne del mittente. Mentre nel metodo datagram vi sono memorizzati i dati del pacchetto di messaggi e i dati del destinatario. Il destinatario, una volta che riceve i dati da qualcuno, conosce già i dati del mittente e questo accade per opera di un'operazione automatica del sistema operativo dello stesso mittente. Ma questo protocollo è inaffidabile poiché non vi sono presenti dei controlli, ciò significa che non possiamo sapere se i dati verranno persi, duplicati o altro durante il trasferimento.
Il protocollo TCP invece è detto più affidabile del protocollo UDP perché, appunto, è in grado di effettuare dei controlli. Tra le differenze più sostanziali c'è anche il fatto che esso è in grado di stabilire una connessione con un solo client verso un solo server utilizzando i flussi invece dei datagram. Il motivo è l'inizializzazione della socket, ovvero, mentre nel UDP i dati del destinatario venivano memorizzati nei datagram nel TCP vengono memorizzati nella socket. Perciò se si volesse far comunicare più di un client verso un solo server sarebbe necessario creare più socket ma questa operazione non sarebbe comunque in grado di far comunicare tutti i clients contemporaneamente con il server, bensì uno alla volta.

***
[RICHIESTE]

Una volta raggiunto l'obiettivo principale è possibile aggiungere delle modifiche al codice in modo che:
- Ogni utente che invia un messaggio dovrà specificare il suo nome una sola volta (cosicché gli altri utenti capiscano chi ha inviato un determinato messaggio)
- Nel caso in cui un utente entri nella chat mentre gli altri utenti hanno già iniziato lo scambio di messaggi dev'essere possibile, sempre per quell'utente, vedere gli ultimi messaggi inviati
- Sia possibile interagire con tale programma attraverso un'interfaccia grafica (GUI) possibilmente user-friendly, ciò significa che l'interfaccia dev'essere facile da utilizzare (intuitiva e ben visibile)
