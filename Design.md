Felhasználási szcenáriók - Gábor:

< insert use case diagram here >

< insert szöveges megfogalmazás here >

A feltöltött CAFF-nak neve van, ami alapján lehet keresni.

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
    - Az adminisztrációk számára a rendszer mindig elérhető kell legyen. Ez megvalósulhat akár fizikailag is, hogy hozzáférnek a szervert futtató géphez.

- Authentikáció
    - A felhasználó bizonyos funkciókat csak bejelentkezés után érhet el, ezen funkciók az authorizációnál vannak részletezve.
    - Felhasználói fiókot bármelyik felhasználó létrehozhat.
    - Adminisztátori fiókot a szerverhez való fizikai hozzáféréssel lehet csak létrehozni.
- Authorizáció
    - A felhasználó csak bejelentkezés után tölthet fel fájlt, és kommentelhet.
    - A felhasználó bejelentkezés nélkül is tölthet le fájlt, illetve kereshet a CAFF-ok között.
    - Az adminisztrátorok csak bejelentkezés után tudnak adatokat módosítani és törölni.
- Auditálás
    - A felhasználók tevékenységét naplózni kell.
    - Az adminisztátorok tevékenységét is naplózni kell.
    - A naplót távolról nem lehet módosítani. A fizikai hozzáféréssel jelen projektben nem foglalkozunk - ha valaki a szervernél hozzáfér a fájlrendszerhez, a naplót bármikor át tudja írni.


A követelmények ismeretében meghatározhatjuk a megvalósítandó biztonsági célokat. Ilyen cél például a biztonságos adattárolás, a naplózás, a szerepkör alapú hozzáférés védelem (esetünkben bejelentkezés nélküli felhasználó, bejelentkezett felhasználó, valamint adminisztrátor), valamint a felhasználói fiókok menedzsmentje.

# Threat assessment

## Asset-ek megállapítása

* **Fizikai asset**:
A rendszer üzemeltetéséhez szükség van fizikai hardware-re, melyen a **adatfolyam diagram ábra** szoftver- és adatbázis elemei futnak. Szükségesek továbbá a felhasználókkal való kapcsolat kiépítéséhez hálózati eszközök (HTTP protokollt továbbító TCP/IP protokoll stack-kel rendelkező eszközök). Valós rendszer esetében ezek egy dedikált rendszeren vagy felhőben futnának. Az előbbinek a fizikai védelmét is biztosítani kéne, míg az utóbbi esetben ezt a felelősséget a felhő szolgáltatóra hárítjuk. Az általunk készített rendszer esetén a rendszerkomponensek egy felhasználói számítógépen fognak futni, a hálózati kommunikációt pedig LAN hálózat fogja biztosítani, melyen tőlünk független komponensek is lesznek feltehetőleg. Bár a fizikai asset-ek kritikusak is lehetnek a rendszer szempontjából, a rendszer prototípus jellege miatt a fizikai asset-ek védelmével a továbbiakban nem foglalkozunk, elfogadjuk annak a kockázatát, hogy ezekben a komponensekben hiba alakulhat ki, azokat fizikai támadás érheti. **Ez ide vagy inkább a threat assessment-hez?** ==> /// threat-ekhez ///

* **Emberi asset**:
A use-case diagramok alapján a *Felhasználót* valamint az *Adminisztrátort*, mint speciális *Felhasználót* tudjuk emberi asset-ként azonosítani.

* **Logikai asset**:
A logikai asset-ek megállapításához a biztonsági követelmények figyelembevételével iteratívan vizsgáltuk a rendszer egyes use-case-eit, valamint a hozzájuk szükséges adatfolyamot. A Felhasználók kétfajta szinten tudnak kapcsolatba lépni a rendszerrel.
  * Bejelentkezés nélkül CAFF fájlokat tudnak megtekinteni, keresni, letölteni. Logikai asset-nek számítanak a CAFF fájlok, hogy a felhasználók ezeket eredeti, támadás által nem módosított állapotukban meg tudják tekinteni. Az előnézet, letöltés, keresés funkciókat a **Webszerver komponens** a **CAFF-kezelő komponenssel** közösen tölti be.
  * A többi funkció (megjegyzés írása, CAFF feltöltése) bejelentkezéshez kötött. Az első bejelentkezést regisztráció előzi meg, melyet a Webszerver a **Felhasználói adatkezelővel** bonyolít le. A regisztráció során felhasználói adatok keletkeznek, melyeket az *Adminisztrátor* később törölhet. Ezen funkciókra külön logikai komponensek szükségesek. A Webszerver kéréssel fordul az Autentikációs komponens felé, mely a Felhasználói adatkezelővel együttműködve végzi a felhasználó bejelentkeztetését. A Felhasználói adatkezelő a **Felhasználói adatok adatbázisából** való olvasással azonosítja a felhasználót, illetve ezen végez írási (módosító) műveleteket új felhasználó regisztrációjához, illetve törléséhez.
  * Az Adminisztrátor olyan speciális felhasználó, mely külön jogosultsági körrel rendelkezik. Így logikailag szükség van egy **Hozzáférésvédelmi komponensre** is. Ez a komponens együttműködik a Felhasználói adatkezelővel (*Felhasználó törlése* funkció) és a CAFF-kezelővel (*CAFF névmódosítás*, *Megjegyzés törlés*, *CAFF törlés* funkciók). Utóbbi 2 kéréseket intéz a Hozzáférésvédelmi komponenshez, hogy az adott tevékenység engedélyezhető-e. A Hozzáférésvédelmi komponens az aktuális felhasználó jogosultsági körét a Felhasználói adatkezelőtől kérdezi le.
  * **Minden felhasználó minden tevékenységét naplózni kell az Auditálási követelmények miatt, így egy Auditálási komponensre, és az ez által kezelt naplófájlra is logikai asset-ként kell tekintenünk.** ==> ///ez csak mondatként///




Rendszer adatfolyam ábrája:

< 4. ábra 1:1-ben, csak tárgyak helyett CAFF-ok vannak, és az idő itt nem kell - Gábor >

< egyes komponensek leírása pár mondatban >  ==> **Már megtörtént feljebb**
/// Piros vonalak ///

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
- Repudiation:
    - Felhasználó le tudja tagadni, hogy valamilyen tevékenységet végzett => olyan logolási módszer, ami nem módosítható, még admin által sem.
- Information disclosure:
    - Titkos adat a felhasználók jelszava
        - Az adminisztrátor jelszava kiemelten fontos, mert a rendszerhez teljes hozzáférést tesz lehetővé.
        - Védekezés => A szerver sosem küldhet ki jelszót. Az authentikációnál a kliens küldi el a szervernek az azonosításhoz szükséges adatokat, és a szerver egy azonosító JWT-t küld válaszul.
- Denial of service:
    - A rendszer határán kívül van, nem foglalkozunk azzal, hogy esetleg célzott terheléses támadásnak leszünk kitéve.
    - Size limitet szabunk a maximum CAFF méretre, és a timeout-ot felhasználó által indított kérésekre. 
- Elevation of privilege:
    - Felhasználó megkerülheti a hozzáférés-szabályozást és adminisztrátor jogkörébe eső (vagy neki is tiltott) műveleteket végezhet.

### Attack vectors

- Rosszul formázott kérések küldése
    - (tartalom, struktúra vagy időzítés szerint rossz)
    - más felhasználó munkamenetének eltérítése
    - authentikáció vagy authorizáció megkerülése
    - szerver oldali logika megakasztása, ezzel a rendszer használhatalanná tétele
    - valószínűség: *közepes*, okozott kár: *nagy*
- Rosszul formázott CAFF feltöltése
    - parancs injektálás, memóriakorrupció
    - szerver oldali működés eltérítése, hozzáférés a teljes rendszerhez
    - valószínűség: *közepes*, okozott kár: *kritikus*
- Rosszul formázott komment küldése
    - XSS, session hijacking, credential theft
    - valószínűség: *közepes*, okozott kár: *nagy*

Az adminisztátor nem módosíthatja felhasználók kommentjeit vagy adatait. Ezt a backend megfelelő endpointjainak hiányával oldjuk meg, ezek a funkciók távolról nem elérhetőek.


# Architektúra tervek - ???

< komponens diagram tök hasonló >

< egyes funkciók leírása egy-két mondatban, lásd gyak >



