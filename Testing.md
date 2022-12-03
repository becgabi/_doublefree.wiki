# Tesztelés

Az alkalmazásunk három fő komponensből áll: egy Typescript / Angular alapú frontendből, egy C++ alapú parserből, és egy Kotlin / Spring Boot alapú backendből. Az egyes komponensekhez különféle tesztelési technikákat kellett alkalmaznunk, hogy megfelelően kezelve legyen minden probléma.

## Közös elemek

Mindegyik komponensnél figyeltünk arra, hogy az egymás által írt kódot átnézzük, a kódot tartalmazó Git branch merge-elése előtt legalább egyvalaki olyan átnézze a commitokat, aki a kódrészlet írásában nem vett részt. Ezt, mint statikus ellenőrző módszert, mindegyik fázisnál alkalmaztuk.

## Frontend

A frontendhez alapvetően nem készítettünk automata teszteket, az egyes funkciókat mindössze kézzel, manuálisan teszteltük - futtatáskor ellenőriztük, hogy a felhasználó számára tényleg csak az általa érvényesen elérhető funkciók látszanak-e, illetve hogy a grafikus felület kikerülésével sem lehet illetéktelenül hozzáférni azokhoz a funkciókhoz, amihez a felhasználó adott joggal kell rendelkezzen.

## Parser

`<todo>`

## Backend

A Springben írt backend réteget többféleképpen is ellenőriztük. `<todo>`

### Statikus ellenőrzés: `<todo>`

### Dinamikus ellenőrzés: unit tesztek

Annak érdekében, hogy biztonsággal állíthassuk, hogy a felhasználókezelést megfelelően oldottuk meg, és nem lehet a frontend logikát kikerülve illetéktelen kéréseket végrehajtani, teszteltük a backenden az egyes endpointok és service osztályok logikáját. Erre JUnit unit teszteket alkalmaztunk, a Spring kiegészítéseit használva, amikkel mind az üzleti logikai, mind a megjelenítési réteg függvényei remekül tesztelhetők.