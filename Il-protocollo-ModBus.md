**Modbus** è un protocollo di comunicazione seriale sviluppato alla fine degli anni '70 da **Modicon**, ora parte di Schneider Electric, per l'automazione industriale e il controllo di processi. È diventato uno standard de facto nell'industria per la comunicazione tra dispositivi elettronici, come controllori logici programmabili (PLC), dispositivi di acquisizione dati (DAQ) e sensori. 
Sebbene piuttosto datato, è un protocollo semplice, robusto e facile da implementare, il che lo ha reso adatto per una vasta gamma di applicazioni, fino a diventare lo standard più usato per le applicazioni di domotica e controllo industriale.

Il protocollo Modbus supporta due modalità di trasmissione: **Modbus RTU** (Remote Terminal Unit) e Modbus TCP (Transmission Control Protocol).

1. **Modbus RTU**: Questa modalità utilizza la comunicazione seriale RS-232 o RS-485 per la trasmissione dei dati. Modbus RTU è una modalità basata su caratteri binari che utilizza una struttura **master/slave** per stabilire la comunicazione. Il master invia una richiesta di dati a uno slave, che risponde con le informazioni richieste. In una rete Modbus RTU, ci può essere **_un solo master_** e fino a **_247 dispositivi slave_**.

2. **Modbus TCP**: Modbus TCP è una versione del protocollo Modbus basata su Ethernet e TCP/IP. Questa modalità estende le funzionalità del protocollo, consentendo la comunicazione tra dispositivi su reti IP. Modbus TCP mantiene la struttura di base delle funzioni e dei registri del protocollo Modbus originale, ma aggiunge un'intestazione TCP/IP per facilitare la comunicazione su reti più ampie.

Il protocollo Modbus utilizza una struttura di dati basata su **registri**, che vengono utilizzati per memorizzare e recuperare informazioni dai dispositivi connessi. I due tipi principali di registri Modbus sono:

1. **Input Registers**: Sono registri di **sola lettura** utilizzati per memorizzare le informazioni provenienti dai dispositivi di input, come sensori e misuratori.

2. **Holding Registers**: Sono registri di **lettura/scrittura** utilizzati per memorizzare le informazioni di configurazione e controllo dei dispositivi, come setpoint e valori di controllo.

Oltre ai registri, il protocollo Modbus supporta anche l'accesso a elementi discreti chiamati "**coil**" e "**discrete input**". I "coil" sono elementi di lettura/scrittura utilizzati per controllare dispositivi di output, come relè e attuatori, mentre i "discrete input" sono elementi di sola lettura utilizzati per rilevare lo stato di dispositivi di input, come interruttori e pulsanti.

La terminologia usata in ModBus ricalca le applicazioni della Modicon che aveva definito il protocollo come standard per i suoi controller PLC, e oggi può essere leggermente fuorviante.

Nei dispositivi attuali, ogni costruttore decide liberamente come gestire i dati di interesse utilizzando inpute registers, holding registers, coil e discrete inputs senza una logica apparente.

Nel mondo ModBus esistono convenzioni e gergo specifico che possono rendere difficile ai meno esperti la comprensione di concetti che in realtà sono piuttosto semplici.