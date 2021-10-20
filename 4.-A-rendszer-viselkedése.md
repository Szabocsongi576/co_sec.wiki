Ebben a szekcióban ismertetjük a rendszer funkcióinak viselkedését. Minden egyes use-case-hez tartozik egy szekvencia diagram, valamint egy rövid szöveges leírás, hogy hogyan hajtódnak végre a felhasználói kérések a rendszerben.


## Regisztráció
A regisztráció kérés a felhasználói adatkezelőhöz fut be, majd ezután a felhasználói adatkezelő végrehajtja a regisztrációt.

![A regisztráció szekvencia diagramja](https://user-images.githubusercontent.com/47784667/138155579-02d29d91-4a77-4fbe-a589-51ab63ac0e03.png)

## Bejelentkezés
A bejelentkezés kérés a felhasználói adatkezelőhöz fut be. Ezután a felhasználói adatkezelő ellenőrzi, hogy a megadott felhasználói adatokhoz tartozik-e regisztrált felhasználó. Ha nem, akkor a kérés elutasításra kerül. Ha létezik a felhasználó, a felhasználói adatkezelő végrehajtja a bejelentkezést.

![A bejelentkezés szekvencia diagramja](https://user-images.githubusercontent.com/47784667/138155594-0e894eec-7a0b-475b-8da6-6ee32c389255.png)

## CAFF fájl feltöltése
A fájl feltöltése kérés a fájlkezelőhöz fut be. Csak a bejelentkezett felhasználók tölthetnek fel fájlokat, így ezt a feltételt meg kell vizsgálni. Ha ez nem valósul meg, akkor a kérés elutasításra kerül. A fájlkezelő ezután végrehajtja a fájl feltöltését.

![A CAFF fájl feltöltés szekvencia diagramja](https://user-images.githubusercontent.com/47784667/138155484-99e98032-7694-422d-a734-dffd9d1a2c03.png)

## CAFF fájl letöltése
A fájlok letöltéséhez nincs szükség bejelentkezésre. A fájl letöltése kérés a fájlkezelőhöz fut be, majd ezután a fájlkezelő végrehajtja a fájl letöltését.

![A CAFF fájl letöltés szekvencia diagramja](https://user-images.githubusercontent.com/47784667/138155468-50a4508c-bb23-459b-9481-e52656b06509.png)

## CAFF fájl keresése
A fájlok kereséséhez nincs szükség bejelentkezésre. A kérés a fájlkezelőhöz érkezik, a függvény belsejében történik a tényleges keresés, majd a visszakapott fájllistát visszaadja a felhasználónak.

![A CAFF fájl keresés szekvencia diagramja](https://user-images.githubusercontent.com/47784667/138155513-d8090f05-d582-4bd9-ba3c-4b9bb55e9a13.png)

## Megjegyzés hozzáfűzése
A megjegyzés hozzáfűzése kérés a fájlkezelőhöz fut be. Csak bejelentkezett felhasználók fűzhetnek a képekhez megjegyzést, így ezt a feltételt meg kell vizsgálni. Ha ez nem valósul meg, akkor a kérés elutasításra kerül. A fájlkezelő ezután ellenőrzi, hogy a kapott azonosítóval létezik-e fájl és ha igen, akkor végrehajtja a komment hozzáadását. Ha viszont nem akkor egy Nem található fájl hibával tér vissza.

![A kommentelés szekvencia diagramja](https://user-images.githubusercontent.com/47784667/138155282-a6a229a7-45e1-4424-8119-45843c4b0d12.png)

## CAFF fájl törlése
A CAFF fájlok törléséhez bejelentkezés és adminisztrátori szerepkör szükséges. A fájl törlésének kérése a fájlkezelőhöz érkezik be, ami először ellenőrzi a felhasználói adatkezelő segítségével, hogy a kérést indító felhasználó be van-e jelentkezve a rendszerbe. Ha nem volt bejelentkezve, a kérés elutasításra kerül. Ha be volt jelentkezve, akkor le kell még ellenőrizni, hogy adminisztrátor szerepkörrel rendelkezik-e a felhasználó. Ha igen, akkor a fájlkezelő elvégzi a CAFF fájl törlését, majd az eredményt közli a kérést indító felhasználóval.

![A fájl törlés szekvencia diagramja](https://user-images.githubusercontent.com/47784667/138155069-fdd1ff58-82c9-49be-9d67-960c36feee82.png)

## Felhasználói adatok módosítása
A felhasználói adatok módosításához bejelentkezés és adminisztrátori szerepkör szükséges. A kérés a felhasználói adatkezelőhöz érkezik be, ami először ellenőrzi, hogy a felhasználó be van-e jelentkezve és van-e adminisztrátori szerepköre. Valamelyik ellenőrzés sikertelensége esetén a kérést elutasítja az adatkezelő. A sikeres ellenőrzések után a felhasználói adatkezelő módosítja a felhasználó adatait, majd az eredményről tájékoztatja a kérést indító felhasználót.

![A felhasználói adatok módosításának szekvencia diagramja](https://user-images.githubusercontent.com/47784667/138155089-5f2853a3-9bf2-4f04-9c6f-922181edcbec.png)

## Felhasználó törlése
A felhasználó törléséhez bejelentkezés és adminisztrátori szerepkör szükséges. A kérés a felhasználói adatkezelőhöz érkezik be, ami először ellenőrzi, hogy a felhasználó be van-e jelentkezve és van-e adminisztrátori szerepköre. Valamelyik ellenőrzés sikertelensége esetén a kérést elutasítja az adatkezelő. A sikeres ellenőrzések után a felhasználói adatkezelő törli a felhasználót, majd az eredményről tájékoztatja a kérést indító felhasználót.

![A felhasználó törlésének szekvencia diagramja](https://user-images.githubusercontent.com/47784667/138154692-8086950a-3133-4206-afa3-c05c655f0558.png)