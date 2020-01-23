# A projekt:
Egy automata és akár manuálisan is vezérelhető locsoló rendszer, ami megfelelő hőmérsékleten, ideális fényviszonyok mellet öntözi a növényeinket.

## Funkciók:
* Hőmérséklet érzékelés és kijelzés 0-tól 50C°-ig
* Talajnedvesség érzékelés
* Fényerősség érzékelés
* Szivattyú vezérlés
* Manuális öntözés

## Használt alkatrészek:
->[**Arduino Starter Kit**](https://www.elecfreaks.com/estore/arduino-starter-kit-absolute-beginner.html)
* Hőmérséklet szenzor
* Szegmentált kijező
* Nyomógomb
* Fényérzékelő
* Talajnedvesség érzékelő

## Áramköri rajz
![asd](Külső.jpg)

## Használt könyvtárak:
dth.h
dht.ccp
TM1637.h
TM1637.ccp

## Telepítendő szoftver:
Arduino IDE

## Program leírása:

`int fenyerzekelo = A2;`
`int gomb = A5;`
`int nedvesseg = A1;`
Megadjuk a bemeneteket

`int motor = 6;`
Kimenet

`dht.begin();`
Elindul a hőmérséklet figyelés

`int temp = dht.readTemperature();`
`int digitoneT = temp / 10;`
`int digittwoT = temp % 10;`
Kiírjuk az első majd a második számjegyét a hőmérsékletnek

` if((digitalRead(gomb)==HIGH) || ((temp>15 && temp<25) && (analogRead(nedvesseg)<200) && (analogRead(fenyerzekelo)<200)) ){
  digitalWrite(motor, HIGH); }`
A gomb lenyomására **VAGY** 15 és 25 közötti hőmérséklet, száraz talaj, gyenge fény mellet beindítja a motort

`else{
  digitalWrite(motor, LOW); }`
Minden más esetben a motor kikapcsol
