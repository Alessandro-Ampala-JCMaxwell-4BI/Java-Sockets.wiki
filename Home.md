**Richiesta del cliente**
Siamo un'azienda molto grande che richiede un programma per la comunicazione a distanza all'interno della nostra sede.
Ci piacerebbe poter comunicare in modo rapido al nostro capo quando è stato eseguito un lavoro. Il programma deve essere composto da due parti, la parte di programma per i dipendenti, dove possiamo inviare le informazioni al capo e la parte di programma solo per il capo che deve almeno ricevere ciò che abbiamo inviato, sarebbe anche utile la possibilità  di poter inviare comandi al programma del capo per ottenere diverse informazione che ci possono tornare utili, un esempio può essere un comando che dica che dipendenti sono nel programma.
Un altra funzione che può tornarci utile è la visualizzazione del nome di chi ha mandato il messaggio, pensavamo inizialmente di usare dei nickname, in questo modo il capo poteva identificarci tutti senza nessuno sforzo.
Infine, ma solo se non costa molto ed è fattibile, ci piacerebbe poter creare delle chat di gruppo all'interno della rete in modo da poter sparlare del boss "in privato" con la possibilità di aggiungere dei nuovi dipendenti al gruppo e la possibilità di fissare un argomento di discussione (Esempio: lo stipendio basso).

### Versione 1: Sarà composta da due programmi, uno per i dipendenti, uno per il capo con funzioni di comunicazione base. Darà inoltre la possibilità al client di scegliere un nickname.
### Versione 2: Avrà la possibilità di inviare comandi al server e potrà visualizzare il nome del dipendente che trasmette.
### Versione 3: (Opzionale) Avrà la possibilità di creare gruppi con un argomento di discussione e si potrà anche uscire.
  
  

# **Domande poste al cliente:**
- Si vuole una richiesta in cui ogni dipendente prima di iniziare a usare questo programma scelga un suo nick name? Risposta: si, sarebbe comodo.
- Si vuole anche inoltre che questo nickname si possa magari cambiare in futuro? Risposta: si, non sarebbe male.
- Si vuole che ci sia la possibilità di mantenere il gruppo intatto se tutti si scollegano? si, ci interesserebbe.
- Si vuole inoltre che ci sia un amministratore (o più) che gestisca lui il gruppo e si occupa di aggiungere o eliminare dipendenti dal gruppo? Risposta: no, ci piacerebbe che tutti possano gestire il gruppo come meglio credono anche per non scaricare il lavoro tutto su una persona.

# **Specifiche ESTERNE**

### Versione 1
- I due software informeranno l'utente attraverso dei messaggi stampati a schermo (Esempio: Collegamento effettuato con successo)
- I due software dovranno essere in grado di gestire degli eventuali errori stampando a schermo l'eventuale errore

### Versione 2
- I due software informeranno l'utente dell'azione richiesta (Esempio: Server: l'utente xxx ha richiesto la lista degli utenti. Client: visualizzazione lista utenti)

### Versione 3
- Gestire chat di gruppo, anche multiple, ognuna con un soggetto della discussione.
- Invitare un utente ad una chat di gruppo già esistente.
- Dare all'utente la possibilità di uscire dalle chat di gruppo.

# **Specifiche INTERNE**

- I due software verranno sviluppati con il linguaggio JAVA
- Si useranno dei **Thread** per permettere al server di ascoltare contemporaneamente più dipendenti
- Si useranno diverse classi, minimo due (Server e Client), per realizzare il progetto
- Per i gruppi si useranno degli **ArrayList** di oggetti GroupClass come struttura dati, quest'ultimo scomposto in un ArrayList di **SocketWorker** e due stringhe: NomeGruppo e argomento.

# **Architettura**

## Macroblocchi
- Server
- Client

## Scomposizione in componenti più semplici

Server: 
- Ascolto Client
- Inoltro messaggi dei gruppi
- Fornire la funzione richiesta con comandi speciali (es. listaUtenti)
- Visualizzazione su schermo del messaggio ricevuto

Client:
- Collegamento al server
- Inoltro del messaggio ottenuto da input