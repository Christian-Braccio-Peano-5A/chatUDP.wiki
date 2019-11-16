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
[RICHIESTE]

Una volta raggiunto l'obiettivo principale è possibile aggiungere delle modifiche al codice in modo che:
- Ogni utente che invia un messaggio dovrà specificare il suo nome una sola volta (cosicché gli altri utenti capiscano chi ha inviato un determinato messaggio)
- Nel caso in cui un utente entri nella chat mentre gli altri utenti hanno già iniziato lo scambio di messaggi dev'essere possibile, sempre per quell'utente, vedere gli ultimi messaggi inviati
- Sia possibile interagire con tale programma attraverso un'interfaccia grafica (GUI) possibilmente user-friendly, ciò significa che l'interfaccia dev'essere facile da utilizzare (intuitiva e ben visibile)
