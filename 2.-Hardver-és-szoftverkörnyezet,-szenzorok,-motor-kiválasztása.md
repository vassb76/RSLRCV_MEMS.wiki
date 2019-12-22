### Hardver és szoftverkörnyezet, szenzorok, motor kiválasztása

A projekt kivitelezéséhez Raspberry Pi 4 Model B egykártyás számítógépet választottam, a rendszert működtető programot Python3 nyelven szerkesztettem. A modellhez forrasztás nélküli próbapanelt választottam, amit a Pi 40 tűs GPIO-jához egy T-csatlakozóval illesztettem.

#### Az elgondolás megvalósításához szükséges elemek kiválasztása
* Termodinamikai szenzor

A macska testhőjének érzékelését egy PIR passzív infra hőérzékelővel oldottam meg.

![](https://github.com/vassb76/RSLRCV_MEMS/blob/kepek/PIRMINI3.jpg)

* Mechanikai szenzor

A macska testtömegét egy 5kg terhelhetőségű mérlegcellával mértem.

![](https://github.com/vassb76/RSLRCV_MEMS/blob/kepek/Merleg5kg.jpg)

A mért érték egy HX711 alapú I2C interfészes 24 bites ADC-n keresztül jut el a Raspberry-hez.

![](https://github.com/vassb76/RSLRCV_MEMS/blob/kepek/HX711.jpg)

* Aktuátor

A lapátkerék mozgatását egy 4 fázisú unipolár léptetőmotorral valósítottam meg.

![](https://github.com/vassb76/RSLRCV_MEMS/blob/kepek/Stepper.jpg)

A motor vezérlését egy ULN2003 alapú meghajtó PCB végzi.

![](https://github.com/vassb76/RSLRCV_MEMS/blob/kepek/ULN2003.jpg)
