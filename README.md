# Ottimizzazione-della-raccolta-rifiuti-tramite-modelli-VRP
Ottimizzazione della raccolta rifiuti urbani tramite modelli di Vehicle Routing Problem (VRP) e CPLEX, con focus su riduzione dei costi e miglioramento dell’efficienza logistica.


In questo lavoro si vuole affrontare il problema della raccolta dei rifiuti stradali nella metropoli di Roma, gestita dalla società Azienda Municipale Ambiente AMA S.p.A. La stessa viene definita come "una società in house che gestisce per conto
dell’ente Roma Capitale, suo socio unico, la raccolta, il trattamento e lo smaltimento
dei rifiuti solidi urbani, l’espletamento dei servizi cimiteriali e la nettezza urbana nel
territorio di Roma".
L’elaborato si sviluppa in 5 capitoli, partendo da una definizione iniziale del rifiuto e
la sua storia, fino ad arrivare alla formulazione di modelli di ottimizzazione alternativi
per l’analisi della situazione attuale e l’individuazione di problemi di raccolta dei
rifiuti stradali nella città di Roma.
Nel primo capitolo si descrive lo sviluppo dei metodi di raccolta dei rifiuti stradali,
partendo dalle tecniche usate nei primi agglomerati urbani, per poi passare all’Antica
Roma e alla costruzione delle prime discariche. Successivamente si descrivono le
tecniche usate dal Medioevo all’età Contemporanea, con particolare attenzione ai
liberi Comuni italiani e ai diversi avvenimenti storici, come la Rivoluzione Industriale
del XIX secolo. Si conclude con l’introduzione dei primi cassonetti domestici in
Francia e a Londra, alla fine del XIX secolo.
L’elaborato prosegue con la descrizione delle varie fasi storiche e i vari emendamenti
che hanno portato all’attuale situazione a Roma, con il controllo della raccolta dei
rifiuti stradali interamente affidato alla società AMA S.p.A.
Successivamente si descrive la percezione degli abitanti di Roma riguardo la pulizia
stradale e la raccolta dei rifiuti, in base ai dati raccolti nell’Indagine sulla qualità
della vita e dei servizi pubblici locali a Roma. I dati mostrano come i due servizi
trattati in questo elaborato siano gli unici due con una percezione e una soddisfazione
generale inferiore alla media, con una valutazione di 4.9/10.
Sulla base di quanto raccolto dall’Indagine e dagli Indici di valutazione del servizio
per l’operato della società AMA S.p.A., nel secondo capitolo si propongono 4 modelli
di ottimizzazione alternativi per affrontare il problema e giungere a conclusioni che
potrebbero portare a miglioramenti significativi nella gestione della raccolta.
In particolare si ritiene opportuno utilizzare 4 diverse varianti del problema di
Programmazione Lineare Intera definito come Vehicle Routing Problem.
Le 4 varianti prese in analisi si focalizzano ognuna su aspetti diversi della raccolta
dei rifiuti stradali effettuata da AMA S.p.A. e nello specifico sono:
Il Multi Depot Capacitated Vehicle Routing Problem è una variante del VRP che
considera la capacità massima dei veicoli usati nella raccolta e si focalizza principalmente
sulla presenza di più depositi da cui partono e tornano i veicoli utilizzati.
Il Capacitated Vehicle Routing Problem è una variante molto semplice del VRP,
che si concentra sulla capacità massima dei veicoli usati, che partono e tornano allo
stesso deposito.
Il Time Window Vehicle Routing Problem ha come scopo quello di ottimizzare il
tempo di raccolta dei rifiuti per ogni veicolo usato.
Il Green Vehicle Routing Problem ha come obiettivo quello di ottimizzare la raccolta
dei rifiuti andando a minimizzare l’emissione di CO_2 da parte dei veicoli utilizzati.
Nel terzo capitolo si implementano i vari modelli nel software di ottimizzazione
CPleX, utilizzando i dati più recenti reperibili online e relativi all’anno 2022.
Infine, nel quarto capitolo e nelle conclusioni si valutano i risultati, in modo da
stabilire se qualcuna di queste varianti di modelli di ottimizzazione sottolinea carenze
o errori nella pianificazione, portando ad una percezione del servizio insufficiente.
