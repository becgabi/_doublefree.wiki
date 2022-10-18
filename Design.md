# Felhasználási szcenáriók

![Use case-ek](https://user-images.githubusercontent.com/43002846/195886921-597363ff-e8e1-407e-9a5d-a791526b9827.png)

A fenti ábrán láthatóak a felahasználók és adminisztrátok által végezhető funkciók.

# Biztonsági követelmények és célok

A biztonsági követelményeket a CIA és AAA betűszavak elemei mentén vizsgáltuk meg, és soroltuk fel. A rendszerben felhasználónak nevezünk mindenkit, aki a rendszerrel interaktálni tud, akár be van jelentkezve, akár nem.

- Confidentiality:
    - A felhasználó az összes CAFF-ot láthatja, bejelentkezéstől függetlenül.
    - A felhasználó egy adott CAFF feltöltésnél az összes kommentet láthatja, azok létrehozójának nevével együtt.
    - A felhasználó egy adott CAFF feltöltésnél láthatja a fájl feltöltőjének a nevét.
- Integrity:
    - A felhasználó csak a saját nevében tölthet fel CAFF fájlokat.
    - A felhasználó csak a saját nevében írhat kommenteket.
    - Csak adminisztrátor törölhet megjegyzést.
    - Csak adminisztrátor módosíthat, illetve törölhet CAFF-ot.
- Elérhetőség:
    - Bármikor fel lehet tölteni CAFF fájlokat.
    - Bármikor lehet feltöltött fájlokhoz megjegyzést fűzni.
    - Az adminisztrátorok számára a rendszer mindig elérhető kell legyen. Ez megvalósulhat akár fizikailag is, hogy hozzáférnek a szervert futtató géphez.

- Authentikáció
    - A felhasználó bizonyos funkciókat csak bejelentkezés után érhet el, ezen funkciók az authorizációnál vannak részletezve.
    - Felhasználói fiókot bármelyik felhasználó létrehozhat.
    - Adminisztátori fiókot a szerverhez való fizikai hozzáféréssel lehet csak létrehozni.
- Authorizáció
    - A felhasználó csak bejelentkezés után tölthet fel fájlt, és kommentelhet.
    - A felhasználó bejelentkezés nélkül kereshet a CAFF-ok között.
    - A felhasználó csak bejelentkezés után fizethet, és tölthet le CAFF fájlokat.
    - Az adminisztrátorok csak bejelentkezés után tudnak adatokat módosítani és törölni.
- Auditálás
    - A felhasználók tevékenységét naplózni kell.
    - Az adminisztátorok tevékenységét is naplózni kell.
    - A naplót távolról nem lehet módosítani. A fizikai hozzáféréssel jelen projektben nem foglalkozunk - ha valaki a szervernél hozzáfér a fájlrendszerhez, a naplót bármikor át tudja írni.


A követelmények ismeretében meghatározhatjuk a megvalósítandó biztonsági célokat. Ilyen cél például a biztonságos adattárolás, a naplózás, a szerepkör alapú hozzáférés védelem (esetünkben bejelentkezés nélküli felhasználó, bejelentkezett felhasználó, valamint adminisztrátor), valamint a felhasználói fiókok menedzsmentje.

# Threat assessment

## Asset-ek megállapítása

* **Fizikai asset**:
A rendszer üzemeltetéséhez szükség van fizikai hardware-re, melyen az *Adatfolyam diagram ábra* szoftver- és adatbázis elemei futnak. Szükségesek továbbá a felhasználókkal való kapcsolat kiépítéséhez hálózati eszközök (HTTP protokollt továbbító TCP/IP protokoll stack-kel rendelkező eszközök). Valós rendszer esetében ezek egy dedikált rendszeren vagy felhőben futnának. Az előbbinek a fizikai védelmét is biztosítani kéne, míg az utóbbi esetben ezt a felelősséget a felhő szolgáltatóra hárítjuk. Az általunk készített rendszer esetén a rendszerkomponensek egy felhasználói számítógépen fognak futni, a hálózati kommunikációt pedig LAN hálózat fogja biztosítani, melyen tőlünk független komponensek is lesznek feltehetőleg.

* **Emberi asset**:
A use-case diagramok alapján a *Felhasználót* valamint az *Adminisztrátort*, mint speciális *Felhasználót* tudjuk emberi asset-ként azonosítani.

* **Logikai asset**:
A logikai asset-ek megállapításához a biztonsági követelmények figyelembevételével iteratívan vizsgáltuk a rendszer egyes use-case-eit, valamint a hozzájuk szükséges adatfolyamot. A Felhasználók kétfajta szinten tudnak kapcsolatba lépni a rendszerrel.
  * Bejelentkezés nélkül CAFF fájlokat tudnak megtekinteni és keresni. Logikai asset-nek számítanak a CAFF fájlok, hogy a felhasználók ezek előnézetét eredeti, támadás által nem módosított állapotukban meg tudják tekinteni. Az előnézet, letöltés, keresés funkciókat a **Webszerver komponens** a **CAFF-kezelő komponenssel** közösen tölti be.
  * A többi funkció (megjegyzés írása, CAFF feltöltése, CAFF letöltése Fizetéssel együtt) bejelentkezéshez kötött. Az első bejelentkezést regisztráció előzi meg, melyet a Webszerver a **Felhasználói adatkezelővel** bonyolít le. A regisztráció során felhasználói adatok keletkeznek, melyeket az *Adminisztrátor* később törölhet. Ezen funkciókra külön logikai komponensek szükségesek. A Webszerver kéréssel fordul az **Autentikációs komponens** felé, mely a Felhasználói adatkezelővel együttműködve végzi a felhasználó bejelentkeztetését. A Felhasználói adatkezelő a **Felhasználói adatok adatbázisából** való olvasással azonosítja a felhasználót, illetve ezen végez írási (módosító) műveleteket új felhasználó regisztrációjához, illetve törléséhez.
  * CAFF-ok fájlok letöltéséhez a Felhasználónak először fizetnie kell. A Fizetés funkció bejelentkezéshez kötött (ezáltal maga a letöltés is). A letöltés során a CAFF-kezelő komponens a **Fizetési komponenshez** irányítja a Felhasználót. A fizetés végeztével a CAFF-kezelő visszaadja a letöltendő fájlt. Logikai assetnek számít a folyamatban a termék (CAFF-fájl) ára.
  * A szintén logikai asset-nek számító CAFF fájlok a **Fájlrendszeren** kerülnek tárolásra. A hozzájuk való hozzáférést a CAFF-kezelő komponens, valamint az előnézet céljából a **CAFF-parser** biztosítja. Utóbbi a CAFF feltöltésnél a fájl helyességének ellenőrzését is végzi.
  * Az Adminisztrátor olyan speciális felhasználó, mely külön jogosultsági körrel rendelkezik. Így logikailag szükség van egy **Hozzáférésvédelmi komponensre** is. Ez a komponens együttműködik a Felhasználói adatkezelővel (*Felhasználó törlése* funkció) és a CAFF-kezelővel (*CAFF névmódosítás*, *Megjegyzés törlés*, *CAFF törlés* funkciók). Utóbbi 2 kéréseket intéz a Hozzáférésvédelmi komponenshez, hogy az adott tevékenység engedélyezhető-e. A Hozzáférésvédelmi komponens az aktuális felhasználó jogosultsági körét a Felhasználói adatkezelőtől kérdezi le.
  * Minden felhasználó minden tevékenységét naplózni kell az Auditálási követelmények miatt, így a tevékenységeket dokumentáló naplófájlra is logikai asset-ként kell tekintenünk.




Rendszer adatfolyam ábrája:

![Doublefree Diagram-Rendszer adatfolyam ábra](https://user-images.githubusercontent.com/53569284/195892677-8e6d9ceb-931a-4234-b33a-0360a1fa888a.png)

## Támadó modell kidolgozása és ezek kezelése

### Potenciális támadók

- Script kiddie (alacsony tudású és türelmű, automatizált eszközök)
    - Cél felhasználók némelyike
    - Ismeretlenek/botnetek a tágabb internetről
- Disgruntled employee
    - Az adminisztrátor
    - A szerver fizikai környezetéhez (jogosultan) hozzáférők => ő velük nem foglalkozunk.
- Resourceful attackers
    - A rendszerben nem tervezünk számukra értékes adatot tárolni, így a támadás valószínűségét *alacsonynak* ítéljük.
    - A tárolt adatok értékéhez mérten *alacsony kockázatot* jelentenek.

Az első 2 kategórával foglalkozunk: az adminisztrátor rosszindulatú tevékénységével, vagy a felhasználóink (és a tágabb internet) alacsony erőfeszítésű támadásaival.

### Abuse cases

- Spoofing:
    - Felhasználó egy másik felhasználónak vagy adminisztrátornak adja ki magát.
    - Feltöltéskor / kommentnél más felhasználónak adja ki magát.
    - Védekezés => Kötelező authentikáció minden bejelentkezett kérésnél, minden session véges élettartamú.
- Tampering:
    - Más által feltöltött CAFF vagy komment módosítása (akár rosszindaltú tartalom injektálása).
        - Védekezés => minden kérés validálása, kötelező authorizáció a módosító műveletek előtt.
    - Rosszándékú CAFF feltöltése.
        - Védekezés => Parser megfelelően hibát dob.
    - CAFF árának módosítása.
        - Védekezés => minden kérés validálása, kötelező authorizáció a módosító műveletek előtt.
- Repudiation:
    - Felhasználó le tudja tagadni, hogy valamilyen tevékenységet végzett => olyan logolási módszer, ami nem módosítható, még admin által sem.
- Information disclosure:
    - Titkos adat a felhasználók jelszava
        - Az adminisztrátor jelszava kiemelten fontos, mert a rendszerhez teljes hozzáférést tesz lehetővé.
        - Védekezés => A szerver sosem küldhet ki jelszót. Az authentikációnál a kliens küldi el a szervernek az azonosításhoz szükséges adatokat, és a szerver egy azonosító JWT-t küld válaszul.
   - CAFF fájl letöltése fizetés vagy bejelentkezés nélkül
       - Védekezés => minden kérés validálása, kötelező authorizáció a művelet előtt.
- Denial of service:
    - A rendszer határán kívül van, nem foglalkozunk azzal, hogy esetleg célzott terheléses támadásnak leszünk kitéve.
    - Size limitet szabunk a maximum CAFF méretre, és a timeout-ot felhasználó által indított kérésekre. 
- Elevation of privilege:
    - Felhasználó megkerülheti a hozzáférés-szabályozást és adminisztrátor jogkörébe eső (vagy neki is tiltott) műveleteket végezhet.
- Fizikai támadás:
    - Bár a fizikai asset-ek kritikusak is lehetnek a rendszer szempontjából, a rendszer prototípus jellege miatt a fizikai asset-ek védelmével a továbbiakban nem foglalkozunk, elfogadjuk annak a kockázatát, hogy ezekben a komponensekben hiba alakulhat ki, amit támadó kihasználhat, azokat fizikai támadás érheti.

### Attack vectors

- Rosszul formázott kérések küldése
    - (tartalom, struktúra vagy időzítés szerint rossz)
    - más felhasználó munkamenetének eltérítése
    - authentikáció vagy authorizáció megkerülése
    - szerver oldali logika megakasztása, ezzel a rendszer használhatalanná tétele
    - CAFF letöltése fizetés nélkül
    - valószínűség: *közepes*, okozott kár: *nagy*
- Rosszul formázott CAFF feltöltése
    - parancs injektálás, memóriakorrupció
    - szerver oldali működés eltérítése, hozzáférés a teljes rendszerhez
    - valószínűség: *közepes*, okozott kár: *kritikus*
- Rosszul formázott komment küldése
    - XSS, session hijacking, credential theft
    - valószínűség: *közepes*, okozott kár: *nagy*

Az adminisztátor nem módosíthatja felhasználók kommentjeit vagy adatait, illetve a CAFF fájlok árait sem. Ezt a backend megfelelő endpointjainak hiányával oldjuk meg, ezek a funkciók távolról nem elérhetőek.


# Architektúra tervek

![Doublefree Diagram-Komponens diagram](https://user-images.githubusercontent.com/53569284/195896288-d24da3f6-e6f5-40e8-a2fa-994d47f42a82.png)

A Webszerver és az Autentikációs komponens proxy funkciót töltenek be, ezért az ábrán való feltüntetésüket hanyagoltuk.

- **Bejelentkezés nélküli funkciók**: 
    - Felhasználói fiók létrehozása
    - CAFF keresés
    - CAFF megjelenítés
- **Felhasználói bejelentkezést igénylő funkciók**: 
    - CAFF feltöltés
    - CAFF letöltés
    - Megjegyzés írása
- **Adminisztrátori bejelentkezést igénylő funkciók**: 
    - CAFF törlés
    - CAFF módosítás
    - Felhasználó törlés
    - Megjegyzés törlés

## A rendszer viselkedése

Ebben a részben először az alap felhasználói use case-ekre mutatunk lehetséges lefolyásokat (informális) szekvenciadiagramok formájában, majd bemutatjuk az adminisztrátori funkciókat is. A lent látható diagramokon az átláthatóság kedvéért nem jelenítettük meg a rendszer interfészét képező webszervert, mint proxyt.

A rendszerben több funkció csak regisztráció, illetve bejelentkezés után érhető el. Ezen két folyamat lehetséges módja látható a következő kettő ábrán:

![Regisztráció](https://user-images.githubusercontent.com/43002846/195920686-07d81c7c-85cd-4ca7-a99f-829910ed70e8.png)
![Bejelentkezés](https://user-images.githubusercontent.com/43002846/195920810-9fba36cd-a208-4002-9eb3-0ef00b12ece8.png)

A CAFF-ok megtekintésére és böngészésére egészen sok lehetősége van a felhasználónak. Bejelentkezés nélkül elérhető például egy adott CAFF előnézetének és kommentjeinek megtekintése:

![Előnézet](https://user-images.githubusercontent.com/43002846/195920961-139c2f7d-de86-4d96-aad5-49ecee0b6e3f.png)

Illetve a CAFF-ok közötti böngészés, illetve keresés:

![Keresés](https://user-images.githubusercontent.com/43002846/195921131-47b9f2eb-c7ae-4cae-86b6-40f2b9728092.png)

Ezeknél a funkcióknál, mivel a rendszerben állapotváltozás nem történik, illetve a felhasználónak be sem kell jelentkeznie, a kérések végbemenetele anonim felhasználó névvel kerül naplózásra.

Több funkció viszont csak bejelentkezés után érhető el, nagyrészt azért, mert a szerver állapotát módosítani lehet velük. Így ezeknél a funkcióknál kifejezetten fontos a releváns események naplózása.

Az egyszerűség kedvéért az alábbi ábrákon szimpla feltételként jelenítjük meg azt, hogy a felhasználó jelenleg authentikált-e, vagy sem. Nyilván az authentikáció a fentebb bemutatott módon tud megtörténni.

![Feltöltés](https://user-images.githubusercontent.com/43002846/195921233-ddb472e9-37cd-4f52-abfe-4a5287a704fe.png)
![Kommentelés](https://user-images.githubusercontent.com/43002846/195921434-a2cd0fbc-6835-4c27-815a-ee3ca191ab7c.png)

A CAFF-ok letöltése a vásárlási lépés miatt kötelezően authentikációhoz kötött. A különféle esetek az alábbi diagramon láthatóak:

![Letöltés](https://user-images.githubusercontent.com/43002846/195923649-d53b7b41-056c-42da-b1ee-f2c60be2237c.png)

A fenti funkciókon felül az adminisztrátor képes néhány egyéb cselekvésre, ezek láthatóak alább.

![CAFF törlés](https://user-images.githubusercontent.com/43002846/195921584-7a837e9f-480f-4ebb-a8b6-0c96d52a630d.png)
![CAFF név módosítás](https://user-images.githubusercontent.com/43002846/195921697-b02f964b-a195-4e5c-b37d-d7e10f5bfe92.png)
![Komment törlése](https://user-images.githubusercontent.com/43002846/195921835-76ac08ed-e311-48d4-a41f-862faa6a1c77.png)
![Felhasználó törlése](https://user-images.githubusercontent.com/43002846/195921959-0aa2a50b-f7da-4c4a-bf04-0cca32ca63f0.png)

# Tesztelési tervek

## Funkcionális Tesztelés

A funkcionális követelmények ellenőrzését egyszerűen kézzel fogjuk végezni, a webes felületen keresztül.

Ellenőrizni fogjuk, hogy a dokumentumban fentebb felsorolt use case-ek és funkcionális követelmények megfelelően meg vannak-e valósítva az alkalmazásban, ezeket a felhasználó megfelelően el tudja-e érni, és pontosan csak ezeket tudja elérni (vagyis ellenőrizni fogjuk, hogy a jogosultságok kezelése megfelelően van-e beállítva, illetéktelenül nem lehet hozzáférni adott jogot igénylő funkcióhoz).

## Biztonsági tesztelés

Az alkalmazás egyes részeit fejlesztés közben is különféle módokon ellenőrizni fogjuk, legyen ez statikus ellenőrzés, dinamikus ellenőrzés, vagy változatos best practice-ek követése.

### Coding Standard

A projektben több programozási nyelvet is felhasználunk: a backend egy kotlin alapú Spring Boot alkalmazás, a parser C++-ban íródik, a frontend pedig egy TypeScript alapú Angularra épülő app, így fontos, hogy mindegyik nyelvnél figyeljünk a megfelelő best practice-ek és formázási javaslatok követésére.

Annak érdekében, hogy minél több hibalehetőséget elkerüljünk, és a hibákat észrevegyük, a [CWE](https://cwe.mitre.org/index.html) által alkotott biztonsági rések listáját fogjuk használni, az alkalmazást az ebben felsorolt szempontok szerint is át fogjuk vizsgálni.

### Statikus elemzés

A statikus elemzést manuálisan, és automatikusan, megfelelő eszközök segítségével is rendszeresen végrehajtjuk.

Minden kódrészletnél egymást fogjuk reviewelni, azaz kommit esetén minden kódot át fog vizsgálni legalább egy olyan ember, aki az adott kódrészlettel nem foglalkozott.

Ezen felül a SonarQube eszközkészletét fogjuk alkalmazni az automatikus kódátvizsgálásra. Azért döntöttünk emellett, mert rendkívül sok hibát lefed a CWE által felsorolt fő sebezhetőségek közül, így a coding standard követésének kikényszerítését nagyrészt automatikus eszközökre tudjuk bízni.

### CAFF parser dinamikus tesztelése

A C++, mint nyelv, használatával rendkívül sok módon tudunk különféle súlyosságú hibákat véteni, így a fenti statikus elemzésen felül fontos a különböző valid és invalid inputokon való tesztelése is a kész alkalmazásnak.

A fejlesztés során folyamatosan alkalmazni fogjuk a Valgrind eszközt a hibás memóriaelérések és memóriaszivárgások elkerülésére.

Az inputok tesztelésére pedig a Google AFL eszközét (American Fuzzy Lop) fogjuk használni, ami különféle inputok fuzzolásával képes változatos hibás inputokat generálni, és azzal az alkalmazást dinamikusan tesztelni.

Ezen felül különféle inputokkal manuálisan is tesztelni fogjuk a parsert a fejlesztés közben, így ellenőrizve az egyes funkciókat.





