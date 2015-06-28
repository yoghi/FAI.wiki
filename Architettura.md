# Idee funzionamento 

## caso import

Tutto inizia attraverso l'upload di un file SQLITE con i dati dei censimenti. 

1. Upload file sqlite 
2. Creazione job in coda di conversione db => JOB_STATE:CREATE
3. Conferma manuale della richiesta di import ? (magari va prima messo offline i servizi che usano l'infrastruttura) 
4. Avvio import => JOB_STATE:READY
5. crontab -> cron.php detect job e lancio del job corretto
6. il Job di import Sqlite comincerà per ogni riga di ogni tabella a inviare dei messaggi in coda con un particolare exchange (?) 


I messaggi nella coda potranno essere letti da tutti i sottoscrittori (pub/sub) e ognuno potrà in questo modo operare in maniera indipendente. 

i sottoscrittori possono essere tranquillamente essere dei demoni gestiti via _supervisord_  

Sarebbe anche interessante usare dei webhook per poter eseguire operazioni sui sistemi correlati (Es: sendy) in cui a fronte di un nuovo censito venga automaticamente messo nella lista X dell'utente Y 


## caso check invio mail 

Usando ad esempio mailgun o rifacendolo in casa con phpmailer direttamente è possibile a fronte di determinati eventi (Es: mail bounce N-esimo) invocare dei webhook particolari (Es: rimozione da sendy) 

## funzionalità : history

Sarebbe carino avere lo storico di tutte le azioni "macro" di un utente su tutto il sistema. 
Oltre ad avere uno storico rieleggibile di tutte i messaggi che hanno causato dei cambiamento per avere un sistema sempre ripetibile da zero. 

## comunicazioni 

Creare un UUID di identificazione delle chiamate di una certa "sessione" utente. In modo da trovare velocemente tutta la storia di quella sessione di lavoro. 