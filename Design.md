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



