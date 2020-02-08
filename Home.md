# <h1><b>APPUNTI DI TPS</b></h1>
<h3>Servlet</h3>
<p>Servlet è un programma scritto in Java e residente su un server, in grado di gestire le richieste generate da uno o più client, attraverso uno scambio di messaggi tra il server ed i client stessi che hanno effettuato la richiesta. Tipicamente sono collocate all’interno di Application Server o Web Application Server come, ad esempio, Tomcat.
</p><br>
<p>
Ana <b>Servlet</b> non rappresenta unicamente (come invece si è spesso portati a ritenere) applicazioni basate sul protocollo HTTP (ovvero, un’applicazione di tipo Web). Per gli scenari non Web, infatti, si può fare riferimento alla classe _javax.servlet.GenericServlet_ che, appunto, è in grado di utilizzare un protocollo generico. D’altra parte è necessario ammettere che, quasi sempre, quando si parla di Servlet si fa riferimento implicitamente ad una estensione particolare della classe GenericServlet identificata, per la precisione, dalla classe **HttpServlet**. Entrambe queste classi (GenericServlet e HttpServlet), implementano l’interfaccia _javax.servlet.Servlet_.
</p>
<p>
Come lavora una HttpServlet avvalendoci dello schema seguente:<br>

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
