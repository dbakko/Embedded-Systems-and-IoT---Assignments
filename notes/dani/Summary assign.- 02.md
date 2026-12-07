# Summary  

Synchronous state machine
  
**Componenti:**  
  
- Display  
- 2 Bottoni -> [START] e [RESET] quando in ALARM_STATE / [STOP] quando in WORKING_STATE
- 2 led (1 verde e 1 rosso) 
- Potenziometro  
- Resistenze (per i led) 
- Sensore temperatura TMP36
- Motore servo
- Condensatore da 100 uF
- Sensore distanza (audio)
  
**STATI**  
  
1. *IDLE* : All'accensione, deep sleep;
2. *WORKING* : Dopo aver risvegliato il sistema dal deep sleep tramite bottone [START]. Led [ON] acceso, il [RADAR] parte a 0° e poi comincia a girare a destra e sinistra per 180° a una velocità S1. I gradi sono divisi in settori **Da rivedere in dettaglio**, il radar rileva oggetti e ne decreta la distanza. Il sensore di temperatura [TMP36] serve per calibrare il sensore (**OSSERVAZIONE** Aggiornare il valore della temperatura costantemente! Verificare il tempo di misurazione del sensore!) Le info su oggetti rilevati vengono visualizzate sul [DISPLAY] e mandate al [CSU_System]. Se si vuole spegnere il sistema, si preme il bottone [STOP].
3. *PRE-ALARM* : Dopo che il [RADAR] ha identificato un oggetto tra la distanze D1 e D2 -> la velocità di scansione aumenta e diventa S2 -> il led [ALARM] viene acceso. Il sistema esce da questa fase se non viene identificato nessun oggetto oltre la distanza D2.   
4. *ALARM* : Dopo che un oggetto viene rilevato ad una distanza minore di D1 -> led [ALARM] blink a una certa frequenza -> posizione del [RADAR] guidata manualmente tramite [POT]. Si esce da questo stato e si torna in *WORKING* solo dopo aver premnuto il bottone [RESET] -> posizione del [RADAR] resettata (in realtà avviene già ogni volta che si entra nel WORKING_STATE). 

**UTILITA'**

Codice per pilotare il servo tramite potenziometro (fa un semplice map):
https://docs.arduino.cc/learn/electronics/servo-motors/

Sembra che le uniche lab activities di cui abbiamo bisogno sono la #7 e la 8#, ho messo gli esempi più significativi che
"ricicleremo"



**DUBBI**

- In che senso la parte del CSU di controllo è opzionale? Ma perchè senza la parte opzionale direi che fa solo da lettura dello stato del radar e le sue info. **DA CHIEDERE AL PROF**
- Si passa direttamente da WORKING ad ALARM se "objectDistance < D1" quindi si salta direttamente.
