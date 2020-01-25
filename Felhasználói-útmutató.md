# Gyors beüzemelés
1. A rendszer elindításához szükség van egy áramforrásra, ezt USB micro kábelen keresztül elérhetjük.

2. A nedvesség érzékelőt szúrjuk a növény mellé a talajba.
3. A fényérzékelőt, hőmérséklet érzékelőt helyezzük közel a növényhez.
4. Rakjuk jó látható helyre a kijelzőt és jól megközelíthető helyre a gombot.
5. A szivattyú bevezető csövét tegyük egy vízzel teli tartályba, a kivezetőt pedig a cserépbe.

![Leírás](https://github.com/jonasbence/beadand-/blob/master/Kotes2.png)

A rendszer ezek után működő képes, kapcsoljuk be!
Az rendszer érzékeli ha a virágföld nedvessége túl alacsony és megnézi, nincs-e túl meleg vagy túl hideg az öntözéshez, ezután megfelelő viszonyokhoz mérten be- vagy kikapcsolja a locsolót.
Amennyiben szeretnénk ezt figyelmen kívül hagyni, a gombbal bármikor bekapcsolhatjuk mi is.

# Személyre szabás
Amennyiben változtatni akarunk a termék működésén, telepítenünk kell az [Arduino](https://www.arduino.cc/en/main/software) fejlesztő környezetet a számítógépünkre, majd csatlakozzunk rá USB kábelen keresztűl!

Keressük meg az alábbi sorokat:

`int kivantAlso = 15;`

`int kivantFelso = 25;`

`int kivantFeny = 200;`

`int kivantNedvesseg = 200;`


Itt a számok módosításával változtathatunk a rendszer működésén.

Például ha az `int kivantAlso = 15;` sort `int kivantAlso = 20;` módosítjuk, akkor a rendszer 15C° helyett 20C°-nál lesz aktív!

