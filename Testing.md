# Tesztelés

<p align="justify">Az alkalmazásunk három fő komponensből áll: egy Typescript / Angular alapú frontendből, egy C++ alapú parserből, és egy Kotlin / Spring Boot alapú backendből. Az egyes komponensekhez különféle tesztelési technikákat kellett alkalmaznunk, hogy megfelelően kezelve legyen minden probléma.</p>

## Közös elemek

<p align="justify">Mindegyik komponensnél figyeltünk arra, hogy az egymás által írt kódot átnézzük, a kódot tartalmazó Git branch merge-elése előtt legalább egyvalaki olyan átnézze a commitokat, aki a kódrészlet írásában nem vett részt. Ezt, mint statikus ellenőrző módszert, mindegyik fázisnál alkalmaztuk.</p>

## Frontend

<p align="justify">A frontendhez alapvetően nem készítettünk automata teszteket, az egyes funkciókat mindössze kézzel, manuálisan teszteltük - futtatáskor ellenőriztük, hogy a felhasználó számára tényleg csak az általa érvényesen elérhető funkciók látszanak-e, illetve, hogy a grafikus felület kikerülésével sem lehet illetéktelenül hozzáférni azokhoz a funkciókhoz, amihez a felhasználó adott joggal kell rendelkezzen.</p>

## Parser

<p align="justify">A parsert, mivel C++-ban írtuk, rendkívül alaposan kellett tesztelnünk. Erre több különféle tesztelési technikát is alkalmaztunk.</p>

### Valgrind

<p align="justify">Azt, hogy normál működés közben minden eset le van-e megfelelően kezelve, nem futunk-e memóriahibára, illetve mindent felszabadítunk-e, a valgrinddal teszteltük különféle CAFF fájl bemeneteken. Az eszközzel a futás alatti érvénytelen memória elérések számát, a fel nem szabadított memória méretét, és az egyéb esetleges hibák számát is látjuk. Mire a parsert beadtuk, az eszköz az általunk használt bemenetekre nem talált semmiféle hibát.</p>

### Dinamikus ellenőrzés:

<p align="justify">A parser dimanikus teszteléséhez bementi fájlként egy rövid minta CAFF fájlt készítettünk. A CAFF két 10×10 pixelből álló CIFF-ből állt, melyek csak fekete és fehér pixeleket tartalmaztak.</p>

<p align="justify">Az általunk végzett dinamikus tesztelés egyik módja manuális tesztelés volt. Ebben a bemenet kézzel való módosításával, bitflipekkel, érvénytelen értékek megadásával teszteltük, hogy a parser megfelelően viselkedik-e, jól kezeli-e a hibákat. Egy olyan fájlt is előállítottunk, melyben a feladatkiírók által megadott mintafájllal ellentétes bájtorrendben szerepelnek az értékek. Tesztjeink azt mutatták, hogy a parser program megfelelően kezeli le az érvénytelen értékeket, és big valamint little endian bementeken is jól működik.</p>

<p align="justify">A dinamikus tesztelés másik útja fuzzing volt. Az automatikus fuzz-oláshoz az Amrican Fuzzy Lop (AFL) eszközt használtuk, bemenetként a fenti CAFF fájlt használva. A teszt segítségével sikerült azonosítanunk és javítanunk extrém értékekből származó hibákat, melyeket a CAFF egyes blokkméreteire vonatkozó limitekkel orvosoltunk. A végleges parser-en végzett fuzzing teszt 21 napos kumulatív futtatás után (23 fuzzer instance-t használva) nem azonosított további crash-eket, problémákat az alkalmazásban.</p>

## Backend

A Springben írt backend réteget többféleképpen is ellenőriztük.

### Statikus ellenőrzés: SonarQube

<p align="justify">A backend statikus ellenőrzését a SonarQube eszközzel végeztük, mely a forráskód megbízhatóságát, minőségét fenntarthatóságát és sérülékenységét automatikusan ellenőrzi. A biztonsági ellenőrzés során a Common Weakness Enumeration (CWE™), a SANS Top 25 és a Open Web Application Security Project (OWASP) Top 10 leggyakoribb biztonsági sérülékenységeket összeszedő listákat használja fel.</p>

<p align="justify">A statikus teszt segítségével sikerült a kódban maradt code-smell javítása. A szoftver végleges változatára a teszt nem talált semmilyen megbízhatóságra, fenntarthatóságra utaló problémát, és egy sérülékenységet sem. Mint a négy vizsgált kategóriából (Reliability, Security, Security Review, Maintanability) „A” értékelést ért el. A teszt eredményeit az alábbi ábra is mutatja.</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/53569284/205514219-bbc4598f-03bb-4a36-b7d7-f7816b0b7ab1.png">
</p>

### Dinamikus ellenőrzés: unit tesztek

<p align="justify"> Annak érdekében, hogy biztonsággal állíthassuk, hogy a felhasználókezelést megfelelően oldottuk meg, és nem lehet a frontend logikát kikerülve illetéktelen kéréseket végrehajtani, teszteltük a backenden az egyes endpointok és service osztályok logikáját. Erre JUnit unit teszteket alkalmaztunk, a Spring kiegészítéseit használva, amikkel mind az üzleti logikai, mind a megjelenítési réteg függvényei remekül tesztelhetők. Összesen 12 db unit teszt készült, melyből mindegyik sikeresen lefutott. A teszteseteket beszédes névvel láttuk el, nevük az általuk lefedett, tesztelni célzott viselkedésre utal. A tesztesetek listáját az alábbi ábra mutatja.</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/53569284/205514722-076fd052-5a65-4f60-8c95-0e895f207764.png">
</p>



### Dinamikus ellenőrzés: integrációs tesztek

<p align="justify">Az alkalmazás logikáját a megjelenítési réteggel együtt, a rendszert egyben vizsgálva is ellenőriztük. A Spring által biztosított MockMvc nyújtotta lehetőségek egyszerűvé tették a különféle endpointok hívását, tesztelését, illetve könnyen meg tudtuk oldani azt is, hogy az egyes tesztekhez sample mock usereket használjon a rendszer, ezzel szimulálva a bejelentkezett felhasználót, illetve adminisztrátort. Az integrációs tesztekből összesen 25 teszteset készült, melyek kivétel nélkül sikeresek voltak. A teszteseteket beszédes névvel láttuk el, nevük az általuk lefedett, tesztelni célzott viselkedésre utal. A tesztesetek listáját az alábbi ábra mutatja.</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/53569284/205514820-8d5d7170-1241-467f-a41c-3b54ec56b398.png">
</p>

