# Upravljanje višestrukim prekidima s Arduinom 
Dobrodošli u projekt upravljanja višestrukim prekidima s Arduinom.<br>
Ovaj projekt koristi Arduino Uno za detekciju pritiska tipkala, pokreta pomoću PIR senzora i mjerenje temperature pomoću NTC termistora. LED dioda se koristi za vizualnu indikaciju detekcije pokreta.

## Sadržaj
* Komponente 
* Spoj 
* Funkcionalnosti 
* Kod 

## Komponente 

Ovaj projekt koristi sljedeće komponente:

Arduino Uno: Glavna razvojna ploča. 
NTC Termistor: Koristi se za mjerenje temperature. 
PIR Senzor pokreta: Detektira kretanje. 
Tipkalo (Push Button): Generira prekid na pritisak. 
LED dioda: Vizualna indikacija detekcije pokreta. 
Otpornik (10kΩ): Koristi se s NTC termistorom za naponski djelitelj. 

## Spoj 

NTC Termistor: Spojen na analogni pin A0. 
PIR Senzor: VCC na 5V, GND na GND, OUT na digitalni pin 3. 
Tipkalo: Jedan kraj na digitalni pin 2, drugi kraj na GND. 
LED dioda: Anoda na digitalni pin 13, katoda na GND. 
Otpornik (10kΩ) spojen između tipkala i GND. 


## Funkcionalnosti 

* Detekcija pritiska tipkala: Kada se pritisne tipkalo, generira se prekid koji postavlja zastavicu buttonPressed. U glavnoj petlji, kada je buttonPressed true, ispisuje se poruka "Button pressed!" i zastavica se resetira. 

* Detekcija pokreta: PIR senzor generira prekid kada detektira pokret, postavljajući zastavicu motionDetected. U glavnoj petlji, kada je motionDetected true, ispisuje se poruka "Motion detected!", LED dioda svijetli 3 sekunde, a zastavica se resetira. 

* Mjerenje temperature: NTC termistor se koristi za očitavanje temperature. Temperatura se izračunava i ispisuje na serijski monitor svakih 1 sekundu.


### Link za projekt na wokwi stranici je: https://wokwi.com/projects/426514318953497601