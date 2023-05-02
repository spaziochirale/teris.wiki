Il data rate (DR) in LoRa è una misura della velocità di trasmissione dei dati nella comunicazione LoRaWAN. Esso rappresenta la quantità di dati che possono essere trasmessi in un'unità di tempo, solitamente espressa in bit per secondo (bps). In LoRaWAN, il data rate è determinato da due parametri principali: la larghezza di banda (BW) e il fattore di diffusione o spreading factor (SF).

La larghezza di banda (BW) si riferisce alla gamma di frequenze utilizzate per la trasmissione del segnale. In LoRaWAN, la larghezza di banda può essere configurata tra 125 kHz, 250 kHz e 500 kHz, a seconda della regione e delle esigenze specifiche dell'applicazione.

Il fattore di diffusione (SF) è un parametro che determina la durata del simbolo e, di conseguenza, la sensibilità del ricevitore e la robustezza del segnale. Il fattore di diffusione può variare da SF7 (simboli più brevi e velocità di trasmissione più alta) a SF12 (simboli più lunghi e velocità di trasmissione più bassa). Valori più alti di SF consentono una maggiore portata e una maggiore penetrazione degli ostacoli, ma richiedono più tempo per trasmettere lo stesso quantitativo di dati, aumentando il consumo energetico.

In LoRaWAN, il data rate è definito da una combinazione di larghezza di banda e fattore di diffusione, e viene solitamente indicato con un indice numerico, come DR0, DR1, DR2, ecc. Ogni indice corrisponde a una specifica combinazione di BW e SF. Ad esempio, in Europa, secondo la specifica LoRaWAN, DR0 corrisponde a una BW di 125 kHz e a un SF di 12, mentre DR5 corrisponde a una BW di 125 kHz e a un SF di 7.

Il data rate influisce direttamente sulla portata, sulla durata della batteria e sulla capacità di penetrazione degli ostacoli della comunicazione LoRaWAN. Un data rate più basso consente una maggiore portata e una migliore penetrazione degli ostacoli, ma richiede più tempo per trasmettere i dati e aumenta il consumo energetico. Al contrario, un data rate più alto consente una trasmissione più rapida dei dati e un minore consumo energetico, ma riduce la portata e la penetrazione degli ostacoli.

In alcune implementazioni di LoRaWAN, è possibile utilizzare l'Adaptive Data Rate (ADR), un meccanismo che permette alla rete di ottimizzare dinamicamente il data rate in base alle condizioni del canale radio e al carico di traffico, al fine di massimizzare l'efficienza energetica e la capacità della rete.

Nella tabella seguente è riportato il valore della velocità di trasmissione in base al valore del Data Rate e dei parametri che lo definiscono:

DataRate  	SF 	BandWidth 	bit/s
       0        12         125           250
       1        11         125           440
       2        10         125           980
       3         9         125         1.760
       4         8         125         3.125
       5         7         125         5.470
       6         7         250        11.000
