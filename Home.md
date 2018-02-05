![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/16.png)
Inizialmente è stato procurato dal catalogo ikea il pdf con le istruzioni di montaggio del tavolo Morbylanga, dalle cui immagini ho tratto spunto per la nostra modellazione.


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/Componenti%20e%20viti.png)
Con la modellazione sono partito dai piccoli componenti e viti varie.

![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/viti%20e%20contro%20viti.png)
Eccole su 3ds.


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/17.png)
Nel dettaglio vediamo ad esempio il blocco della vite, fatto da una spring con un solo giro su stessa, con sezione quadrata e con la faccia piatta rivolta verso l'alto. Essa ha inoltre una forma ottagonale se vista dall'alto (con 3 iterazioni di turbosmooth diventa circolare).


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/18.png)
O ancora le cosiddette in gergo 'spine di pesce' di due dimensioni diverse, fatte partendo da mezzo cilindro con la faccia sopra scalata per creare il restringimento in cima e con delle facce rientrate in dentro con il comando bevel, lungo la sua lunghezza. Infine è stata applicata la simmetria e il turbosmooth. 


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/Immagine.png) 
Ecco un altra vite, quella più usata nella costruzione di questo tavolo. Fatta partendo sempre da una spring con numerosi giri. Sopra è collegata e chiusa da due cilindri, il secondo dei quali con sei lati (visto dall'alto) opportunamente scalato e lavorato crea la testa della vite, compreso l'intaglio per avvitare. 


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/Immagine2.png)
Mentre sotto chiusa da un cilindro unito alla spring con bridge, che è diventato un cono con le apposite lavorazioni.


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/20.png)
Poi sono passato alla modellazione del ripiano del tavolo, formato da due metà identiche, quindi ovviamente ne ho modellata una sola e siccome la singola metà era simmetrica, ho in pratica modellato 1/4 del totale del ripiano.


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/19.png)
Come possiamo vedere il ripiano presenta dei fori (per il fissaggio dei piedi e dell'intelaiatura) nella faccia inferiore, di uguali dimensioni, di cui uno presente sull'asse di simmetria, per questo motivo ho modellato solo mezzo foro.


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/11.png)
Si passa al rinforzo sotto il ripiano anche qui essendo simmetrico, se ne è modellato solo metà.


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/14.png)
Esso presenta dei fori sia per il fissaggio al piano che per quello ai piedi del tavolo.

![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/12.png)
Ecco la procedura più volte in assoluto ripetuta in questa modellazione: creare un foro. Innanzitutto si crea un cilindro con faccie ottagonali sopra e sotto, ne teniamo una sola (cancelliamo il resto). L'ottagono rimasto lo posizioniamo sul piano di interesse e lo facciamo diventare un un unico elemento con esso con il comando attach. 


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/13.png) 
Creiamo parallelamente ai lati dell'ottagono sei loop quattro in orizzontale e due in verticale, in modo che lo inglobino. Cancelliamo le tre facce rettangolari che si vengono a creare, creando un buco pressochè quadrato il cui bordo lo andiamo a collegare con il bordo dell'ottagono (bridge). A questo punto cancelliamo la faccia ottagonale ed estudriamo il suo bordo in dentro rispetto al nostro ripiano, fino all'altro lato se il foro è passante o fino ad un certo punto chiudendo poi con cap se il foro non lo è.


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/7.png)
Questo è il primo dei quattro elementi costituenti i piedi del tavolo (sono tutti creati usando la simmetria). Esso poggia direttamente con il piano, tramite una sporgenza (parte convessa) della faccia interessata. 


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/8.png)
Presenta fori di varie dimensioni: otto per fissarsi al ripiano, quattro per i sostegni e quattro fori (2 ad ogni estremo) tra i dentelli, per unirsi agli altri pezzi dei piedi.


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/9.png)
Questo elemento è presente due volte per ogni piede (quindi quattro in totale), presenta in entrambi gli estremi simmetrici quattro dentelli, che si vanno a incastrare con i tre degli elementi superiore e inferiore (del singolo quartetto = un piede del tavolo) con due fori per parte nel mezzo dei dentelli, per il fissaggio.


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/5.png)
Qui abbiamo l'ultimo degli elementi piede, che a differenza del primo presenta, una rientranza (parte concava), sul suo lato che va a poggiare nella superficie (quando il tavolo è poggiato a terra).


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/6.png)
Presenta due fori per parte tra i dentelli per il fissaggio. E due da tappare alla fine del montaggio con la vite dalla testa stondata e molto grande.   


![](https://github.com/andreacorallo1/labmod17_ex2/blob/master/img/tutorial/22.png)
Ecco il risultato finale. Tutti i pezzi insieme, in un esploso del tavolo visto da sotto.