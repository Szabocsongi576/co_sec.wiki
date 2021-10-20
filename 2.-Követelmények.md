A webshop fejlesztésének első lépése a funkcionális és biztonsági követelmények meghatározása. A követelményeket UML use case diagramokkal dokumentáljuk. A biztonsági követelmények meghatározásához a Threat, Risk, Vulnerability Analysis módszert használjuk.

# 1. Funkcionális követelmények

Mivel a rendszernek többféle felhasználója (alap felhasználó és adminisztrátor) is lesz, ezért azt több felhasználási szcenárióra kell felkészíteni. A főbb use-case-eket az alábbi diagram tartalmazza.
* felhasználóknak elérhetővé kell tenni a regisztrációt és a belépést
* felhasználóknak elérhetővé kell tenni CAFF fájlok feltöltését, letöltését, keresését
* felhasználóknak elérhetővé kell tenni CAFF fájlokhoz a megjegyzések hozzáfűzését
* az adminisztrátorok számára elérhetővé kell tenni mind a felhasználók adatainak módosítását, törlését, illetve a CAFF fájlok törlését
A rendszernek távolról is elérhetőnek kell lennie.

---
1. Ábra A rendszer felhasználási szcenáriói

# 2. Biztonsági követelmények és célok

A funkcionális követelmények ismeretében hozzávetőlegesen felvázolható a rendszer és annak környezete, ez az első ábrán látható. Az alkalmazást a felhasználók és adminisztrátorok használják, velük kerülhet interakcióba az alkalmazás. Mivel a tőlük érkező kéréseket, a viselkedésüket nem tudjuk kontrollálni, ezért a velük történő interakció bizalmi kérdéseket vet fel. ?Az ábrán ezt szaggatott piros vonallal jelezzük? A rendszer működéséhez szükség lesz a felhasználók (alap felhasználó és adminisztrátor) adatainak tárolására, valamint az általuk feltöltött CAFF/CIFF állományok tárolására. A tárolt adatok között kapcsolatot is kell létesítenünk, a felhasználókat össze kell tudnunk kötni az általuk feltöltött állományokkal.
A CAFF webáruház, mint szoftver biztonsági követelményeit hat nagy kategóriába sorolhatjuk: CIA és AAA. Az egyes kategóriákhoz az alábbi követelményeket határozhatjuk meg.

---
2. Ábra Webshop és környezete

Bizalmasság (Confidentiality)
> * Az egyes felhasználók adatait (felhasználónév, jelszó) csak ők maguk, illetve az adminisztrátorok ismerhetik meg. Az adminisztrátorok számára biztosítani kell a hozzáférést, mivel az adatok módosítására csak ők jogosultak. (pl elfelejtett jelszó módosítása)

Integritás (Integrity)
> * Csak az adminisztrátorok tudnak felhasználói adatokat módosítani.
> * Csak az adminisztrátorok tudnak fájlt törölni.

Elérhetőség (Availability)
> * Adminisztrátorok kérésre bármikor módosíthatják a felhasználók adatait.

Autentikáció (Authentication)
> * A felhasználók csak bejelentkezést követően használhatják a webshopot.
> * A felhasználói fiókokat maguknak a felhasználóknak kell létrehozniuk.
> * Adminisztrátori jogosultságot csak adminisztrátorok adhatnak.

Autorizáció (Authorization)
> * Az adatok törlése szerepkörhöz kötött tevékenység

Auditálás (Auditing)
> * A felhasználók tevékenységét naplózni kell.

A követelmények ismeretében meghatározhatjuk a megvalósítandó biztonsági célokat, ilyen cél például a biztonságos adattárolás, a naplózás, a szerepkör alapú hozzáférés védelem, valamint a felhasználói fiókok menedzsmentje.

---
3. Ábra. A felhasználóhoz köthető use case-ek

# 3. Threat assessment

A threat assesmentet két lépésben végezzük el. Először azonosítjuk az asseteket, ezután az ezekre nézve lehetséges veszélyeket.

---
4. ábra A rendszer adatfolyam ábrája

## 3.1. Assetek megállapítása

A Threat, Risk, Vulnerability Analysis során három féle assetet tudunk megkülönböztetni:
* fizikai assetek (hardver elemek)
* emberi assetek (felhasználók és adminiszrátorok
* logikai assetek (adatok tárolása és azok feldolgozása)

A webshopban a felhasználók több féle use case-ben jelennek meg. A biztonsági követelmények kielégítéséhez azonban újabb use case-ek merülnek fel: A regisztráció és a bejelentkezés. A felhasználókkal kapcsolatos use case-eket a 3. ábra mutatja. Az ábrán a tevékenységek közötti megkötéseket is ábrázoljuk: a CAFF fájlok feltöltése, és a megjegyzések hozzáfűzése előtt szükség van arra hogy a felhasználó bejelentkezzen.
A use case-ek alapján meghatározhatjuk a megvalósításukhoz szükséges asseteket. A rendszer üzemeltetéséhez szükségünk lesz fizikai assetekre.Szükségünk lesz szerverekre, fizikai gépekre amin a szoftverünket futtathatjuk. A távoli elérést biztosítandó hálózati eszközökre is szükségünk lesz. A use case-ek alapján két emberi asset-ünk lesz: a felhasználó és az adminisztrátor.
Mivel a biztosítanunk kell a távoli elérést a felhasználók számára, ezért a webshopot egy mobil alkalmazás formájában tesszük elérhetővé. Mivel van olyan tevékenység, amely bejelentkezéshez kötött, ezért szükségünk lesz egy autentikációs komponensre. Ennek a komponensnek szüksége van a felhasználó adataira, ezeket egy adatbázisban fogjuk tárolni. A felhasználóknak biztosítani kell lehetőséget a CAFF állományok feltöltésére, letöltésére, és  megjegyzések hozzáfűzésére, az adminisztrátoroknak adatok módosítására, felhasználók és fájlok törlésére. Ehhez szükség van egy fájlkezelő komponensre. Ahhoz hogy el tudjuk dönteni, hogy az adott felhasználó jogosult egy műveletre a fájlkezelőnek szüksége van egy hozzáférés védelmi komponensre is. A fájlok feltöltéséhez és törléséhez két assetre van szükségünk: tárolnunk kell a fájlok adatait, és össze kell kötnünk az azt feltöltő felhasználóval illetve egy adminisztrátorral. 

## 3.2. Támadó modell kidolgozása

A veszélyforrásokat a STRIDE keretrendszer segítségével elemezzük. A támadó modell összeállításához különböző abuse case-eket sorolunk fel.

* Megszemélyesítés (spoofing): Külső szereplőtől érkező támadások, aki felhasználónak vagy adminisztrátornak adja ki magát. Lehetséges támadás például ha egy felhasználó megpróbálja módosítani saját vagy más adatait, fájlt törölni, amit egyébként csak adminisztrátor tehet meg. Előfordulhat, hogy valaki más nevében tölt fel fájlokat, hagy megjegyzéseket.
* Hamisítás (tampering): Hamisítással kapcsolatos veszélyek előfordulhatnak adattárak, adatfolyamok megvalósítása során. Előfordulhat, hogy valaki módosítja az adatbázisokat, például valakinek jogtalanul ad adminisztrátori jogokat. Új kommenteket, fájlokat ad hozzá az adatbázishoz, módosítja a felhasználókról tárolt adatokat. Ha távol helyezkednek el egymástól a komponensek hálózaton keresztül módosíthatja a csomagokban továbbított adatokat. Például megpróbálhat sikertelen authentikációt sikeresre módosítani. 
* Tevékenységek letagadása (repudiation): Magát adminisztrátornak kiadó támadó letagadhatja a fájlok, adatok, felhasználók törlését és módosítását. A felhasználók letagadhatják a kommentek írását és a fájlok le- és feltöltését.
* Információ szivárgás (information disclosure): Az adatbázishoz való jogosulatlan hozzáférés illetve a hálózati kommunikáció figyelésével hozzájuthatnak más felhasználók is illetve külső támadók is jogosulatlan adatokhoz. Ilyenek lehetnek személyes adatok, jelszavak, esetleg képek kódolt adatai. A naplófájlok kiszivárgása szolgáltathat a támadóknak plusz információkat a rendszer működéséről is, ezzel könnyítve a további sérülékenységek felfedezését és a további támadások kivitelezését.
* Szolgáltatás-megtagadás (denial of service): Elosztott rendszerben egy lehetséges támadás a komponensek közötti kommunikáció megbénítása. Ekkor használhatatlanná válhatnak a rendszer bizonyos részei vagy teljes egésze is. Egy másik módja lehet a szolgáltatások megbénításának a rendszer túlterhelése, mely során a támadók nagyszámú kérést indítanak a webszerver felé.
* Jogosultsági szintek emelése (elevation of privilege): Előfordulhat, hogy egy felhasználói jogosultsággal rendelkező személy próbál meg adminisztrátori jogköröket szerezni. Ezzel ő képes lesz olyan adatokhoz hozzáférni valamint módosítani és törölni is, melyekhez alap esetben nem férne hozzá.

# 4 Szükséges biztonsági funkcionalitások

