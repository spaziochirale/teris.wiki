Nelle telecomunicazioni digitali, l'informazione è costituita da sequenze di "bit", definite simboli, che vengono trasmessi da una sorgente radio (trasmettitore) ad un ricevitore utilizzando un segnale radio "portante" opportunamente "modulato", cioè modificato nelle sue caratteristiche di onda in base al simbolo da trasmettere.

Il segnale portante è in genere un'onda elettromagnetica sinusoidale di opportuna frequenza, a seconda del tipo di applicazione. In Europa, come nella maggior parte del mondo, le frequenze radio che possono essere utilizzate come portanti sono strettamente regolamentate per garantire la non interferenza tra applicazioni diverse, ad esempio TV, Radio, comunicazioni cellulari, reti wi-fi, ecc...

Alcune frequenze richiedono specifiche concessioni statali e altre autorizzazioni per essere usate, mentre altre frequenze, come ad esempio in Europa le frequenze attorno a 433 MHz e 868 MHz possono essere utilizzate liberamente a patto di rispettare limiti di impegno (duty cycle) e di potenza.

L'informazione da trasmettere viene codificata nel segnale portante utilizzando varie tecniche, denominate modulazione. Le tecniche di modulazione più diffuse sono la Modulazione d'Ampiezza, in cui è l'intensità del segnale portante che viene variata, la Modulazione in Frequenza, in cui la frequenza del segnale portante viene variata all'interno di un certo intervallo o la Modulazione di Fase, in cui è la fase dell'onda sinusoidale portante ad essere variata.

Le tecniche di modulazione in frequenza o in fase per la trasmissione di segnali digitali sono abbastanza complesse da descrivere con precisione ed esistono molti standard per ciascun tipo di modulazione. In questa sede ci limiteremo ad osservare che solitamente non vengono codificati i singoli bit, ma viene definito un alfabeto di più simboli, ciascuno dei quali rappresenta più bit. Ad esempio con un alfabeto di 4 simboli è possibile rappresentare tutte le combinazioni di 2 bit: ad esempio A=00, B=01, C=10, D=11. La tecnica di modulazione stabilisce come modificare le caratteristiche dell'onda portante in modo da rappresentare ciascuno dei 4 simboli.

Ad esempio, utilizzando la banda di frequenza portante 868 Mhz, potremmo definire uno standard molto elementare che codifichi i 4 simboli attraverso variazioni, in più o in meno, della frequenza ad intervalli di 2 Mhz.

In questo esempio potremmo definire che A corrisponde a 868 - 2 = 866 Mhz, B corrisponde a 868 Mhz, C corrisponde a 868 + 2 = 870 Mhz e D a 872 Mhz.
Ovviamente lo standard dovrà specificare per quanto tempo la frequenza portante dovrà essere mantenuta modificata per poter essere considerata valida la codifica del simbolo.

Se volessimo trasmettere la sequenza di bit 1101101100, dovremmo per prima cosa strutturare il messaggio in simboli, nel nostro caso sarebbe DBCDA (D=11 B=01 C=10 D=11 A=00) e a questo punto inviare un segnale modulato in frequenza (Frequence Shift Key) codificante la sequenza di 5 simboli DBCDA.

Nel caso di LoRa viene utilizzata una tecnica di modulazione molto diversa da quelle comunemente utilizzate.

Si tratta di uno standard nuovo, complesso da comprendere, e piuttosto geniale, che ha consentito il raggiungimento di performance in termini di economicità, sicurezza e affidabilità estremamente elevate.

La modulazione LoRa (Long Range) è una tecnologia di modulazione proprietaria sviluppata da Semtech per la comunicazione a lunga distanza a bassa potenza. LoRa utilizza una forma di modulazione chiamata "Chirp Spread Spectrum" (CSS) per offrire una combinazione unica di lunga portata, basso consumo energetico e resistenza agli interferenti, il che la rende ideale per applicazioni di Internet delle Cose (IoT) e Machine-to-Machine (M2M).

La modulazione LoRa funziona nel seguente modo:

1. Chirp Spread Spectrum (CSS): A differenza delle tecniche di modulazione convenzionali come FSK (Frequency Shift Keying) o PSK (Phase Shift Keying), LoRa utilizza CSS, una tecnica di modulazione in cui il segnale trasmesso varia linearmente in frequenza nel tempo. Questi segnali a variazione di frequenza, chiamati "chirps", sono altamente resistenti agli interferenti e consentono una migliore penetrazione degli ostacoli e una maggiore portata rispetto ad altre forme di modulazione.

2. Spreading Factor (SF): Lo Spreading Factor è un parametro chiave nella modulazione LoRa che determina la durata del simbolo e, di conseguenza, la velocità di trasmissione dei dati, la portata del segnale e la sensibilità del ricevitore. Valori più alti di SF consentono una maggiore portata e una maggiore penetrazione degli ostacoli, ma richiedono più tempo per trasmettere lo stesso quantitativo di dati, aumentando il consumo energetico. Al contrario, valori più bassi di SF consentono una trasmissione più rapida dei dati e un minore consumo energetico, ma riducono la portata e la penetrazione degli ostacoli.

3. Codifica Forward Error Correction (FEC): LoRa utilizza una codifica FEC per migliorare la robustezza del segnale e la resistenza agli errori. La codifica FEC aggiunge dati ridondanti al segnale trasmesso, consentendo al ricevitore di correggere eventuali errori di trasmissione senza richiedere una ritrasmissione. Questo aumenta l'affidabilità della comunicazione, soprattutto in condizioni di canale sfavorevoli.

4. Adattività del data rate: In alcune implementazioni di LoRaWAN, è possibile utilizzare l'Adaptive Data Rate (ADR), un meccanismo che permette alla rete di ottimizzare dinamicamente il data rate in base alle condizioni del canale radio e al carico di traffico, al fine di massimizzare l'efficienza energetica e la capacità della rete.

In sintesi, la modulazione LoRa utilizza una combinazione di Chirp Spread Spectrum, Spreading Factor variabile e codifica Forward Error Correction per offrire una comunicazione a lunga distanza a bassa potenza con elevata resistenza agli interferenti e basso consumo energetico, ideale per applicazioni IoT e M2M.