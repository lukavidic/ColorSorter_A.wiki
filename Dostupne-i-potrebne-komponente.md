U okviru Intelligent Go Sorter paketa (https://ooliplay.com/product/intelligent-sorter/), pored konstrukcije uredjaja dobili smo i sledece komponente:
* Ace tracking senzor (IR senzor)
* The steering gear (Micro servo 9g SG90)
* HS-Key1B (dugme)
* Battery case

Posto je za nas projekat potrebno prepoznavanje razlicitih boja, a ne samo crne i bijele, bice nam potreban RGB senzor umjesto IR senzora. U zahtjevu projekta takodje je navedena funkcionalnost komuniciranja sa uredjajem pomocu aplikacije, tako da nam je potreban i wifi modul. Da bismo mogli upravljati svim ovim komponentama potreban nam je i mikrkontroler. Uzimajuci sve gore navedeno u obzir, ovo je spisak potrebnih komponenata koje nam nedostaju:

* Mikrokontroler (Trenutno nepoznato kakav mikrokontroler ispunjava zahtjeve)
* RGB senzor
* WiFi modul

## Servo motor

<img src="https://m.media-amazon.com/images/I/61yfIwAxe0L._SL1421_.jpg" width="250" alt="Slika servo motora nije dostupna">

### Opis
SG90 je mali, popularni servo motor koji se često koristi u robotici i drugim projektima koji zahtevaju preciznu kontrolu pokreta.
Njegov radni napon je 4.8V do 6V. Pruza rotaciju od 0 do 180 stepeni i u tom opsegu se moze precizno kretati. Za kontrolu pozicije koristi PWM(Pulse Width Modulation) signal. Potrebna mu je frekvencija od 50Hz(period = 20ms). Sirina impulsa odredjuje poziciju odnosno ugao. Za ugao od 0 stepeni sirina impulsa treba biti 1ms, za 90 stepeni 1.5ms i 180 stepeni 2ms.

<img src="https://i.pinimg.com/originals/1d/a3/98/1da3982a76b71e15eb31d6390f053082.png" width="250" alt="Slika pwm signala nije dostupna">

### Pinovi:
* Crvena - VCC (5V)
* Smedja - GROUND
* Zuta - PWM signal


## RGB senzor

## WiFi modul