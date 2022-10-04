Felhasználási szcenáriók - Gábor:

< insert use case diagram here >

< insert szöveges megfogalmazás here >

A feltöltött CAFF-nak neve van, ami alapján lehet keresni.

Biztonsági követelmények és célok - Attila

- Confidentiality:
    - Felhasználó összes CAFF-ot láthatja
    - Felhasználó összes kommentet láthatja
    - Felhasználó látja azt, hogy egy CAFF-ot ki töltötte fel
- Integrity:
    - Felhasználó csak a saját nevében tölthet fel CAFF-ot
    - Felhasználó csak a saját nevében kommentelhet
    - Csak adminisztrátor törölhet megjegyzést
    - Csak adminisztrátor módosíthat / törölhet CAFF-ot
- Elérhetőség:
    - Bármikor fel lehet tölteni CAFF-okat
    - Bármikor lehet feltöltött fájlokhoz megjegyzést fűzni
    - A rendszer az admin számára mindig elérhető kell legyen (akár fizikailag).

- Authentikáció
    - Felhasználók csak bejelentkezés után érhetnek el bizonyos funkciókat.
    - Bárki hozhat létre felhasználói fiókot.
    - Az adminisztátor fiókok a rendszer létrejöttekor, vagy fizikai hozzáféréssel módosíthatóak.
- Authorizáció
    - Felhasználók csak bejelentkezés után tölthetnek fel fájlt, és kommentelhetnek.
    - Felhasználók bejelentkezés nélkül is tölthetnek le és kereshetnek a fájlok között.
    - Adminisztrátorok csak bejelentkezés után tudnak adatokat módosítani és törölni.
- Auditálás
    - Felhasználók tevékenységét naplózni kell.
    - Az adminok tevékenységét is naplózni kell.

A k ̈ovetelm ́enyek ismeret ́eben meghat ́arozhatjuk a megval ́os ́ıtand ́o biztons ́agi c ́elokat. Ilyen
c ́el p ́eld ́aul a biztons ́agos adatt ́arol ́as, a napl ́oz ́as, a szerepk ̈or alap ́u hozz ́af ́er ́es-v ́edelem,
valamint a felhaszn ́al ́oi fi ́okok menedzsmentje.

Threat assessment - Bálint

Assetek megállapítása

- Fizikai asset:
    - Szerver
        - Fizikai védelemmel nem foglalkozunk
    - Emberi:
        - Felhasználó
        - Adminisztrátor
    - Logikai:
        - CAFF-ok
        - kommentek
        - Felhasználói adatok

Rendszer adatfolyam ábrája:

< 4. ábra 1:1-ben, csak tárgyak helyett CAFF-ok vannak, és az idő itt nem kell - Gábor >

< egyes komponensek leírása pár mondatban >

Támadó modell kidolgozása és ezek kezelése - Péter:

- Spoofing:
    - Felhasználó egy másik felhasználónak vagy adminisztrátornak adja ki magát.
    - Feltöltéskor / kommentnél más felhasználónak adja ki magát.
    - A frontend megkerülésével küld kérést => kötelező authentikáció a backenden.
- Tampering:
    - Rosszándékú CAFF feltöltése => parser megfelelően hibát dob
    - CAFF-ok módosítása
- Repudiation:
    - Felhasználó le tudja tagadni, hogy valamilyen tevékenységet végzett => olyan logolási módszer, ami nem módosítható, még admin által sem.
- Information disclosure:
    - Titkos adat a felhasználók jelszava => a szerver sosem küldhet ki jelszót, az authentikációnál a kliens küldi el a szervernek az azonosításhoz szükséges adatokat, és a szerver egy azonosító JWT-t küld válaszul.
- Denial of service:
    - A rendszer határán kívül van, nem foglalkozunk azzal, hogy esetleg célzott terheléses támadásnak leszünk kitéve.
    - Size limitet szabunk a maximum CAFF méretre.
- Elevation of privilege:

Az adminisztátor nem módosíthatja felhasználók kommentjeit vagy adatait. Ezt a backend megfelelő endpointjainak hiányával oldjuk meg, ezek a funkciók távolról nem elérhetőek.


Architektúra tervek - ???

< komponens diagram tök hasonló >

< egyes funkciók leírása egy-két mondatban, lásd gyak >



