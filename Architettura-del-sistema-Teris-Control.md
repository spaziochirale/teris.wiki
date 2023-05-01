
Un **impianto fotovoltaico** è costituito da una o più installazioni di **pannelli fotovoltaici** e da una serie di dispositivi che servono per la gestione della potenza elettrica erogata e prodotta.

I principali dispositivi presi in considerazione nel nostro progetto sono:

* Inverter Monofase
* Inverter Trifase
* Misuratori (meter)

Gli **inverter** sono responsabili della conversione della tensione continua, prodotta dalle celle fotovoltaiche, in tensione alternata, monofase o trifase, destinata agli usi industriali o domestici.

I meter sono **dispositivi**, solitamente installati nei quadri elettrici, che rilevano i parametri elettrici sulla rete di distribuzione dell'energia, che si trova a valle degli inverter. 

Tutti i tipi di dispositivi considerati nel nostro progetto dispongono di interfacce di comunicazione seriali, in grado di comunicare con un dispositivo di interrogazione su interfaccia **RS485**, secondo lo standard industriale noto come [ModBus](https://github.com/spaziochirale/teris/wiki/Il-protocollo-ModBus). 

L'interrogazione dei dispositivi avviene a cura di appositi _**device**_, dotati da un lato di interfaccia **ModBus RTU** (ModBus over RS485) e dall'altro di modem di comunicazione wireless compatibile con il protocollo **LoRa**.

Il sistema di controllo e monitoraggio è realizzato attraverso una _**web application**_ installata su un server raggiungibile via rete **Internet** e fruibile dagli utenti in modalità **cloud**.

I dati raggiungono l'applicazione in cloud attraverso una infrastruttura conforme al protocollo [LoRaWan](https://github.com/spaziochirale/teris/wiki/Il-protocollo-LoRaWan), costituita da una rete di **gateway** installati sul territorio e da un network server LoRaWan.



