# A projekt:
Egy automata és akár manuálisan is vezérelhető locsoló rendszer, ami megfelelő hőmérsékleten, ideális fényviszonyok mellet öntözi a növényeinket.

## Funkciók:
* Hőmérséklet érzékelés és kijelzés 0C°-tól 50C°-ig
* Talajnedvesség érzékelés
* Fényerősség érzékelés
* Szivattyú vezérlés
* Manuális öntözés

## Használt alkatrészek:
--->[**Arduino Starter Kit**](https://www.elecfreaks.com/estore/arduino-starter-kit-absolute-beginner.html)
* Arduino UNO [LINK](https://www.elecfreaks.com/estore/freaduino-uno.html)
* Hőmérséklet szenzor [LINK](https://www.elecfreaks.com/estore/octopus-temperature-and-humidity-sensor.html)
* Szegmentált kijelző [LINK](https://www.elecfreaks.com/estore/segment-led-brick.html)
* Nyomógomb [LINK](https://www.elecfreaks.com/estore/octopus-digital-pushbutton-brick-obpushbutton.html)
* Fényérzékelő [LINK](https://www.elecfreaks.com/estore/octopus-analog-photocell-brick-obphotocell.html)
* Talajnedvesség érzékelő [LINK](https://www.elecfreaks.com/estore/octopus-soil-moisture-sensor-brick.html)
* Jumper kábelek

## Áramköri rajz
![asd](https://github.com/jonasbence/beadand-/blob/master/K%C3%B6t%C3%A9s.jpg)

## Használt könyvtárak:
`dth.h`
`dht.ccp`
`TM1637.h`
`TM1637.ccp`
Megtalálhatóak [ITT](https://github.com/jonasbence/beadand-/tree/verzio1)
## Telepítendő szoftver:
[Arduino IDE](https://www.arduino.cc/en/main/software)

![Arduino](https://www.arduino.cc/en/pub/skins/arduinoWide/img/ArduinoAPP-01.svg)

## Program leírása:

`int kivantAlso = 15;`
Megadjuk az alsó határértékét a hőmérsékletnek ami alatt nem kapcsol be a motor.

`int kivantFelso = 25;`
Felső határértéke a hősmérsékletnek ami felett nem kapcsol be a motor.

`int kivantFeny = 200;`
Kívánt fényérzékenység ami felett nem kapcsol be a motor.

`int kivantNedvesseg = 200;`
Kívánt nedvesség ami felett nem kapcsol be a motor.
 
`int fenyerzekelo = A2;`
`int gomb = A5;`
`int nedvesseg = A1;`
Az érzékelőket hozzárendeljük egy-egy bemenethez.

`int motor = 6;`
A motort vezérlő kimenet.

`delay(1500);` 
Időt adunk hogy betöltődjön a program.

`dht.begin();`
Elindul a hőmérséklet figyelés.

`int temp = dht.readTemperature();`
`int digitoneT = temp / 10;`
`int digittwoT = temp % 10;`
Kiírjuk az első majd a második számjegyét a hőmérsékletnek.

`if((digitalRead(gomb)==HIGH) || (temp>kivantAlso && temp<kivantFelso) && (analogRead(nedvesseg)<kivantNedvesseg) && (analogRead(fenyerzekelo)<kivantFeny) ){
  digitalWrite(motor, HIGH); }`
A gomb lenyomására **VAGY** 15 és 25 közötti hőmérséklet, száraz talaj, gyenge fény mellet beindítja a motort.

`delay(2000);`
Két másodpercig működik a motor, majd újra megvizsgálja a bejövő értékeket újra.

`else{
  digitalWrite(motor, LOW); }`
Minden más esetben a motor kikapcsol.
