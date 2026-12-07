# 18/11/2026

10:12 ha appena finito di parlare di una roba sulle final state machine che ci servira' per il secondo assignment

> [!NOTE]
> La libreria `enableInterrupt` ci servirà per usare i 3 (o 4?) bottoni visto che altrimenti potresti usare solo i pin 2 o 3.

* Servira' timer 1 e 2 (ci servira' anche il 2 perche' l'1 sara' gia' in uso)

* Useremo FSM sincrone: Vedi led blinking e button-led (il periodo è troppo grande, il MEST è molto minore) dal lab 7.
    nell'esempio improved invece assegna il valore di `button->isPressed()` a una variabile: l'idea è che durante la computazione il bottone idealmente
    dovrebbe rimanere premuto per tutta la sua durata (quindi assegno il suo valore ad una variabile che rimane sempre quella ad ogni periodo).
