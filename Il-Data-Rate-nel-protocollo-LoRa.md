Il data rate (DR) in LoRa è una misura della velocità di trasmissione dei dati nella comunicazione LoRaWAN. Esso rappresenta la quantità di dati che possono essere trasmessi in un'unità di tempo, solitamente espressa in bit per secondo (bps). In LoRaWAN, il data rate è determinato da due parametri principali: la larghezza di banda (BW) e il fattore di diffusione o spreading factor (SF).

La larghezza di banda (BW) si riferisce alla gamma di frequenze utilizzate per la trasmissione del segnale. In LoRaWAN, la larghezza di banda può essere configurata tra 125 kHz, 250 kHz e 500 kHz, a seconda della regione e delle esigenze specifiche dell'applicazione.

Il fattore di diffusione (SF) è un parametro che determina la durata del simbolo e, di conseguenza, la sensibilità del ricevitore e la robustezza del segnale. Il fattore di diffusione può variare da SF7 (simboli più brevi e velocità di trasmissione più alta) a SF12 (simboli più lunghi e velocità di trasmissione più bassa). Valori più alti di SF consentono una maggiore portata e una maggiore penetrazione degli ostacoli, ma richiedono più tempo per trasmettere lo stesso quantitativo di dati, aumentando il consumo energetico.

In LoRaWAN, il data rate è definito da una combinazione di larghezza di banda e fattore di diffusione, e viene solitamente indicato con un indice numerico, come DR0, DR1, DR2, ecc. Ogni indice corrisponde a una specifica combinazione di BW e SF. Ad esempio, in Europa, secondo la specifica LoRaWAN, DR0 corrisponde a una BW di 125 kHz e a un SF di 12, mentre DR5 corrisponde a una BW di 125 kHz e a un SF di 7.

Il data rate influisce direttamente sulla portata, sulla durata della batteria e sulla capacità di penetrazione degli ostacoli della comunicazione LoRaWAN. Un data rate più basso consente una maggiore portata e una migliore penetrazione degli ostacoli, ma richiede più tempo per trasmettere i dati e aumenta il consumo energetico. Al contrario, un data rate più alto consente una trasmissione più rapida dei dati e un minore consumo energetico, ma riduce la portata e la penetrazione degli ostacoli.

In alcune implementazioni di LoRaWAN, è possibile utilizzare l'Adaptive Data Rate (ADR), un meccanismo che permette alla rete di ottimizzare dinamicamente il data rate in base alle condizioni del canale radio e al carico di traffico, al fine di massimizzare l'efficienza energetica e la capacità della rete.

Nella tabella seguente è riportato il valore della velocità di trasmissione in base al valore del Data Rate e dei parametri che lo definiscono:
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:////Users/stefano/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip.htm">
<link rel=File-List
href="file:////Users/stefano/Library/Group%20Containers/UBF8T346G9.Office/TemporaryItems/msohtmlclip/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:12.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;}
.xl64
	{font-size:16.0pt;
	font-weight:700;
	text-align:center;
	vertical-align:middle;}
.xl65
	{font-size:14.0pt;
	text-align:center;
	border:.5pt solid windowtext;}
.xl66
	{font-size:14.0pt;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl67
	{font-size:14.0pt;
	mso-number-format:"\#\,\#\#0";
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl68
	{font-size:14.0pt;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl69
	{font-size:14.0pt;
	text-align:center;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl70
	{font-size:14.0pt;
	mso-number-format:"\#\,\#\#0";
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl71
	{font-size:14.0pt;
	text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl72
	{font-size:14.0pt;
	text-align:center;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl73
	{font-size:14.0pt;
	mso-number-format:"\#\,\#\#0";
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl74
	{font-size:16.0pt;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;
	background:#D9D9D9;
	mso-pattern:black none;}
.xl75
	{font-size:16.0pt;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#D9D9D9;
	mso-pattern:black none;}
.xl76
	{font-size:16.0pt;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;
	background:#D9D9D9;
	mso-pattern:black none;}
-->

</head>

<meta charset=utf-8>

<body link="#0563C1" vlink="#954F72">



DataRate | SF | Bandwidth KHz | bit/s
-- | -- | -- | --
0 | 12 | 125 | 250
1 | 11 | 125 | 440
2 | 10 | 125 | 980
3 | 9 | 125 | 1.760
4 | 8 | 125 | 3.125
5 | 7 | 125 | 5.470
6 | 7 | 250 | 11.000



</body>

</html>
