General Information...

Per il momento il software è diviso in due branche principali: 1 per le misure del rateo di dose e 1 per i dati dell'INGV. 

**Cominciamo con la traduzione in root dei dati dell'INGV**: I dati raw sono contenuti nel file earth1.txt, essi sono letti e convertiti in file root (risultato finale è earth1.root, contenente la tree che verra' usata per fare il merging con gli altri dati) dal codice earthquakeDB.cpp. Esso gira tranquillamente con il comando root -l earthquakeDB.root
**Dati rateo di dose: Versione breve:** Il software che fa il fit finale è RSanalisys.cpp che legge il file RS_histo.root, contenente i due istogrammi con le serie storiche del dose rate mediato sul giorno e sul mese. Il fit è fatto sul mensile. Trucco usato: gli istogrammi sono binnati in modo che il numero del giorno a partire dalla data della prima misura coincida col numero del bin... quindi bin 241 equivale a241 giorno di misura a partire dall'11 Novembre 2013. La scelta è stata dettata dal non voler usare i TGraph che a mio parere hanno meno opzioni per lavorarci sopra rispetto i TH1F. Se fai girare il .cpp produci il file RS_final_result.root che contiene la tree con tutti i dati necessari.

A questo punto devi fare il merging delle tree ottenute per dose e terremoti tramite il codice merger_dose_earth.cpp. Esso legge i file di uscita dei codici sopra, ovvero earth1.root ed RS_final_result.root creando il file merged_V2.root. 

Tale ultimo file viene letto da un piccolo programma di analisi che ho abbozzato ieri che si chiama SemiFin.cpp. 

Per quanto riguarda il rateo di dose - versione lunga: partire da RSanalysis.cpp significa partire dalla fine della catena. La catena si struttura cosi: file.txt -> Letti da dataReaderNF.cpp -> file.txt.root -> CompAnalysis.cpp -> RS_histo.root che è quello che legge il programma RSanalysis.cpp dell'inizio.
A tutto questo devo aggiungere la terza branca, la metereologia, che spero di ultimare la settimana che entra...
