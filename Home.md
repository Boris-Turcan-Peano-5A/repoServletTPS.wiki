# <h1><b>APPUNTI DI TPS</b></h1>
<h3>Servlet</h3>
<p>Servlet è un programma scritto in Java e residente su un server, in grado di gestire le richieste generate da uno o più client, attraverso uno scambio di messaggi tra il server ed i client stessi che hanno effettuato la richiesta. Tipicamente sono collocate all’interno di Application Server o Web Application Server come, ad esempio, Tomcat.
</p><br>
<p>
Una <b>Servlet</b> non rappresenta unicamente (come invece si è spesso portati a ritenere) applicazioni basate sul protocollo HTTP (ovvero, un’applicazione di tipo Web). Per gli scenari non Web, infatti, si può fare riferimento alla classe <i><b>javax.servlet.GenericServlet</b></i> che, appunto, è in grado di utilizzare un protocollo generico. D’altra parte è necessario ammettere che, quasi sempre, quando si parla di Servlet si fa riferimento implicitamente ad una estensione particolare della classe <b><i>GenericServlet</i></b> identificata, per la precisione, dalla classe <b>HttpServlet</b>. Entrambe queste classi (GenericServlet e HttpServlet), implementano l’interfaccia <b><i>javax.servlet.Servlet</b></i>.
</p>
<p>
<h4>Come lavora una HttpServlet avvalendoci dello schema seguente:</h4><br>

![servlet_flusso](https://github.com/Boris-Turcan-Peano-5A/repoServletTPS/blob/master/servlet_flusso.png)

</p>
<p>
<ol>
<li>Un client invia una richiesta (request) per una servlet ad un web application server.</li>
<li>Qualora si tratti della prima richiesta, il server istanzia e carica la servlet in questione avviando un thread che gestisca la comunicazione con la servlet stessa. Nel caso, invece, in cui la Servlet sia già stata caricata in precedenza (il che, normalmente, presuppone che un altro client abbia effettuato una richiesta antecedente quella attuale) allora verrà, più semplicemente, creato un ulteriore thread che sarà associato al nuovo client, senza la necessità di ricaricare ancora la Servlet.</li>
<li>Il server invia alla servlet la richiesta pervenutagli dal client</li>
<li>La servlet costruisce ed imposta la risposta (response) e la inoltra al server</li>
<li>Il server invia la risposta al client.</li>
</ol>
</p>
<h4>HttpServletRequest e HttpServletResponse</h4>
<p>il flusso di esecuzione di una servlet è incentrato su due componenti fondamentali: la richiesta (request, inviata dal client verso il server) e la risposta (response, inviata dal server verso il client). In Java, questi due componenti sono identificati, rispettivamente, dalle seguenti interfacce:<br>
<ul>
<li><i>javax.servlet.http.HttpServletRequest</i></li>
<li><i>javax.servlet.http.HttpServletResponse</i></li>
</ul>
<br>
Un oggetto di tipo <i>HttpServletRequest</i> consente ad una Servlet di ricavare svariate informazioni sul sistema e sull’ambiente relativo al client. L’oggetto di tipo <i>HttpServletResponse</i>, invece, costituisce la risposta da inviare al client e che, come si è detto, può essere dipendente da svariati data source.
<h4>I metodi principali di una Servlet</h4>
<ul>
<li><i>void doGet(HttpServletRequest req, HttpServletResponse resp)</i><br>Gestisce le richieste HTTP di tipo GET. Viene invocato da service()</li>
<li><i>void doPost(HttpServletRequest req, HttpServletResponse resp)</i> <br>Gestisce le richieste HTTP di tipo POST. Viene invocato da service()</li>
<li><i>void service(HttpServletRequest req, HttpServletResponse resp)</i><br>Viene invocato al termine del metodo <i>init</i>. Gestisce la richiesta contenuta nell’oggetto req, inviando poi la risposta attraverso l’oggetto resp. Il metodo service si occupa di smistare le chiamate ad altri metodi (come doGet() o doPost()), in funzione della tipologia di richiesta HTTP.</li>
<li><i>void doPut(HttpServletRequest req, HttpServletResponse resp)</i><br> Viene invocato attraverso il metodo service() per consentire di gestire una richiesta HTTP di tipo PUT. Tipicamente, una richiesta del genere consente ad un client di inserire un file su un server, similmente ad un trasferimento di tipo FTP.</li>
<li><i>void doDelete(HttpServletRequest req, HttpServletResponse resp)</i> <br>Viene invocato attraverso il metodo service() per consentire ad una Servlet di gestire una richiesta di tipo HTTP DELETE. Questo genere di richiesta viene utilizzata per rimuovere un file dal server.</li>
<li><i>void init()</i> <br>Viene invocato soltanto una volta dal Servlet Engine al termine del caricamento della servlet ed appena prima che la servlet stessa inizi ad esaudire le richieste che le pervengono.</li>
<li><i>void destroy()</i> È invocato direttamente dal Servlet Engine per scaricare una servlet dalla memoria.</li>
<li><i>String getServletInfo()</i> <br>È utilizzato per ricavare una stringa contenente informazioni di utilità sulla Servlet (ad es.: nome della Servlet, autore, copyright). La versione di default restituisce una stringa vuota.</li>
<li><i>ServletContext getServletContext()</i> <br>Viene usato per ottenere un riferimento all’oggetto di tipo ServletContext cui appartiene la Servlet.</li>
</ul>
<br><br>
<h4>APPUNTI:</h4>
<i>18/01/2020</i><br>
<b>Flussi con servlet file: EsempioBuffer</b>
    Materiale utilizzato:<br>
    Apache - il server
    Tomcat - web-container che eseguisce le servlet
      PrintWriter - flusso con interagire con il client
      String buffer - per costruire il body della risposta (pagina HTML rispedita)
<i>25/01/2020</i>
   <b>Esempio servlet:</b><br>
      Chiamata della servltet, utilizzando HTML (<a...>CLICK</a>) e javascript(window.open("link"));<br>
      Utilizzo dei Cookie<br>
<i>08/02/2020</i><br>
  <b>Esempio servlet:</b><br>
      Esempio di utilizzo delle servlet con textbox e GET (servlet6.html form2.html(codice sorgente))<br>
          È consigliato soprattutto in quelle richieste in cui è utile salvare nell’URL i parametri richiesti, oppure per rendersi più facile a riconoscere da parte del browser.<br>
      Esempio di utilizzo delle servlet con textbox e POST (servlet5.html form1.html(codice sorgente))<br>
          Il metodo POST si differenza da GET in quanto i parametri della richiesta non vengono passati in query string e quindi non possono essere tracciati nemmeno negli access log dei web server. Caso d'uso comune di una richiesta in POST è un form che invia dati personali, come in una registrazione.<br>
<i>13/02/2020</i><br>
  <b>Esempio servlet:</b><br>
      Esempio di utilizzo delle servlet come "form validator"(login.html login1.java(codice sorgente))<br>
</p>
