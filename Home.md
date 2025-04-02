# Upravljanje višestrukim prekidima s Arduinom 
Dobrodošli u projekt upravljanja višestrukim prekidima s Arduinom.<br>
Ovaj projekt koristi Arduino Uno za detekciju pritiska tipkala, pokreta pomoću PIR senzora i mjerenje temperature pomoću NTC termistora. LED dioda se koristi za vizualnu indikaciju detekcije pokreta.

## Sadržaj
* Komponente 
* Funkcionalnosti 
* Kod 

## Komponente 

Ovaj projekt koristi sljedeće komponente:

Arduino Uno: Glavna razvojna ploča. 
Tipkalo (Push Button): Generira prekid na pritisak. 
LED dioda: Vizualna indikacija detekcije pokreta. 
HC-SR04 Ultrasonic Distance Sensor: senzor za mjerenje udaljenosti.


## Funkcionalnosti 

* U sistemu postoji timer koji se okida svake sekunde te ima svoj indikator tj. žutu LED diodu.

* Detekcija pritiska gumba(postoje 3 gumba sa 3 odgovarajuća indikatora pritiska tj. LED diode, crvena, plava i zelena): Kada se pritisne tipkalo, generira se prekid koji postavlja zastavicu isButtonPressedX. U glavnoj petlji, kada je isButtonPressed true, LED dioda svijetli pola sekunde a zastavica se zatim resetira.

* Senzor za mjerenje udaljenosti: u slučaju kada senzor izmjeri udaljenost manju od 100cm, svijetlo plava LED dioda će početi trepteriti svakih 200ms.

* Prioriteti po redu su: 1. tajmer, 2. led diode (po brojevima od 1-3), 3. senzor udaljenosti


### Link za projekt na wokwi stranici je: https://wokwi.com/projects/427150239314128897