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

![01 Regisztráció](https://user-images.githubusercontent.com/43002846/195826643-e86b6823-a44b-433f-bfe8-cea433e3e3b0.png)
![02 Bejelentkezés](https://user-images.githubusercontent.com/43002846/195826764-7ea507a8-4dcd-42b1-8de9-be6f66ef2cfa.png)

A CAFF-ok megtekintésére és böngészésére egészen sok lehetősége van a felhasználónak. Bejelentkezés nélkül elérhető például egy adott CAFF előnézetének és kommentjeinek megtekintése:

![03 Előnézet](https://user-images.githubusercontent.com/43002846/195920159-73a63004-d918-4ef1-84bd-19e84d4c301e.png)

Egy adott CAFF letöltése:

![04 Letöltés](https://user-images.githubusercontent.com/43002846/195826857-a68a388c-0210-41d1-aa98-617e45dcc179.png)

Illetve a CAFF-ok közötti böngészés, illetve keresés:

![05 Keresés](https://user-images.githubusercontent.com/43002846/195919879-b9963649-2be5-4ef0-b3ca-c2faa08a90ad.png)

Ezeknél a funkcióknál, mivel a rendszerben állapotváltozás nem történik, illetve a felhasználónak be sem kell jelentkeznie, a kérések végbemenetele anonim felhasználó névvel kerül naplózásra.

Több funkció viszont csak bejelentkezés után érhető el, nagyrészt azért, mert a szerver állapotát módosítani lehet velük. Így ezeknél a funkcióknál kifejezetten fontos a releváns események naplózása.

Az egyszerűség kedvéért az alábbi ábrákon szimpla feltételként jelenítjük meg azt, hogy a felhasználó jelenleg authentikált-e, vagy sem. Nyilván az authentikáció a fentebb bemutatott módon tud megtörténni.

![06 Feltöltés](https://user-images.githubusercontent.com/43002846/195826923-7c0d9dbe-70d9-4459-a484-34fd7cd0eae6.png)
![07 Kommentelés](https://user-images.githubusercontent.com/43002846/195826940-67d19bee-9f10-43b2-a72c-f34a4272523e.png)


A fenti funkciókon felül az adminisztrátor képes néhány egyéb cselekvésre, ezek láthatóak alább.

![08 CAFF törlés](https://user-images.githubusercontent.com/43002846/195828621-f362cd67-bd76-426a-b7c3-56d8b1647be9.png)
![09 CAFF módosítás](https://user-images.githubusercontent.com/43002846/195828627-41d079c6-c734-4ea2-85f7-92d083d65c99.png)
![10 Komment törlés](https://user-images.githubusercontent.com/43002846/195828641-7d445f5c-ae92-4f4a-b57b-f359598c39f7.png)
![11 Felhasználó törlés](https://user-images.githubusercontent.com/43002846/195828655-c0fd9f24-c8fb-4458-aeb8-8ec31b4649da.png)





