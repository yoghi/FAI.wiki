# Architettura 

Tutto inizia attraverso l'upload di un file MDB/SQLITE con i dati dei censimenti. 

1. Upload file.mdb o sqlite 
2. Creazione job in coda di conversione db => JOB_STATE:CREATE
3. Conferma manuale della richiesta di import ? (magari va prima messo offline i servizi che usano l'infrastruttura) 
4. Avvio import => JOB_STATE:READY
5. crontab -> cron.php detect job e lancio del job corretto
6. il Job di import MDB => creerà un sqlite 
7. il Job di import Sqlite comincerà per ogni riga di ogni tabella a inviare dei messaggi in coda con un particolare exchange (?) 


I messaggi nella coda potranno essere letti da tutti i sottoscrittori (pub/sub) e ognuno potrà in questo modo operare in maniera indipendente. 

i sottoscrittori possono essere tranquillamente essere dei demoni gestiti via _supervisord_  
