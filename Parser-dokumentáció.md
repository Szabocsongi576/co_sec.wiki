## Általános
A parser egy command line program, aminek argumentumként kell megadni a CAFF fájl elérési útvonalát. A szoftver pontosan 2 argumentumot vár (magát a szoftvert és a parsolni kívánt fájlt). A parser kimenete egy bemenetből generált GIF fájl, amit a bemenetet tartalmazó könyvtárba ment ki a program.

## Futás és struktúra
A szoftver a fájl beolvasása előtt ellenőrzéseket végez a bemeneten. A beolvasás és feldolgozás során ha valamelyik ellenőrzésen nem megy át a program, akkor hibaüzenettel megszakítja futását és kilép. 
Először ellenőrzi, hogy megfelelő-e a bemenet kiterjesztése, nem üres-e a fájl, valamint hogy létezik-e, meg lehet-e nyitni. Sikeres megnyitás után a fájl tartalmát beolvassa egy bufferbe, ahonnan mindig a következő mező feldolgozásához szükséges bájtokat kimásolja, majd feldolgozza. 

Feldolgozás során minden blokk esetén vannak formátum ellenőrzések, például a blokkoknak egy megadott sorrendben kell egymás után következniük (Header, Credits, majd Animations).

Azért, hogy a parser strukturált legyen (ne pedig csak egy hosszú main függvény), minden blokktípushoz készítettünk egy osztályt, ami tartalmazza egy tagfüggvényben a blokk feldolgozásához szükséges logikát és a blokk fontosabb mezőit adattagokban. 

## Kimenet generálása
A kimenet mentéséhez a szoftver egy [GitHub-on talált C-s könyvtárat](https://github.com/charlietangora/gif-h) használ. A könyvtár tartalmaz egy GifWriter osztályt, ezt kell először felparaméterezni a magasság, szélesség és késleltetés megadásával, majd az animációkon végighaladva meg kell adni neki a pixeleket RGBA formátumban. A pixel RGB tagjait a bemenetből kapjuk, az A tagot pedig egyszerűen csak 0 értékkel tölti ki. 