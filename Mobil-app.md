# Manuális tesztelési terv

## Regisztráció ellenőrzése
* Regisztráció adatbázisban nem szereplő felhasználónévvel, adatbázisban nem szereplő email címmel, jelszóval, valamint ezzel megegyező jelszó megerősítéssel
* Regisztráció adatbázisban nem szereplő felhasználónévvel, adatbázisban nem szereplő email címmel, jelszóval, valamint ettől eltérő jelszó megerősítéssel
* Regisztráció adatbázisban szereplő felhasználónévvel, adatbázisban nem szereplő email címmel, jelszóval, valamint ezzel megegyező jelszó megerősítéssel
* Regisztráció adatbázisban nem szereplő felhasználónévvel, adatbázisban szereplő email címmel, jelszóval, valamint ezzel megegyező jelszó megerősítéssel
* Regisztráció adatbázisban szereplő felhasználónévvel, adatbázisban szereplő email címmel, jelszóval, valamint ezzel megegyező jelszó megerősítéssel
* Regisztráció üres felhasználónévvel, adatbázisban nem szereplő email címmel, jelszóval, valamint ettől eltérő jelszó megerősítéssel
* Regisztráció adatbázisban nem szereplő felhasználónévvel, üres email címmel, jelszóval, valamint ettől eltérő jelszó megerősítéssel
* Regisztráció adatbázisban nem szereplő felhasználónévvel, adatbázisban nem szereplő email címmel, üres jelszóval, valamint ettől eltérő jelszó megerősítéssel
* Regisztráció adatbázisban nem szereplő felhasználónévvel, adatbázisban nem szereplő email címmel, jelszóval, valamint üres jelszó megerősítéssel


## Bejelentkezés ellenőrzése
* Bejelentkezés adatbázisban szereplő felhasználónévvel és érvényes jelszóval.
  * Felhasználói jogokkal a felhasználói felület jelenik meg
  * Admin jogokkal az admin felület jelenik meg
* Bejelentkezés adatbázisban nem szereplő felhasználónévvel és jelszóval.
* Bejelentkezés adatbázisban szereplő felhasználónévvel és érvénytelen jelszóval.
* Bejelentkezés adatbázisban szereplő felhasználónévvel és üres jelszóval.
* Bejelentkezés üres felhasználónévvel és jelszóval.
* Bejelentkezés üres felhasználónévvel és üres jelszóval.

## CAFF fájlok listázása
* CAFF fájlok megjelennek

## CAFF fájl keresése
* Keresett CAFF fájlok megjelennek
* Csak a keresett elemek jelennek meg, egy másik fájl sem

## CAFF fájl adatainak megtekintése
* CAFF fájl látszik
* CAFF fájlhoz fűzött megjegyzések látszanak

## Megjegyzés írása
* A bejelentkezett felhasználó megjegyzést tud fűzni a fájlhoz
* Be nem jelentkezett felhasználó nem tud megjegyzést fűzni a fájlhoz
* Az adminisztrátor nem tud megjegyzést fűzni a fájlhoz

## Megjegyzés törlése
* Felhasználó nem tud megjegyzést törölni
* Adminisztrátor bármelyik megjegyzést tudja törölni

## CAFF fájl feltöltése
* Bejelentkezett felhasználó fel tud tölteni CAFF fájlt
* Bármilyen más kiterjesztésű fájl feltöltése nem lehetséges
* Adminisztrátor nem tud fájlt feltölteni

## CAFF fájl törlése
* Felhasználó nem tud fájlt törölni
* Adminisztrátor tud fájlt törölni

## Felhasználói adatok megtekintése
* Felhasználó megtekintheti saját adatait, más felhasználóét nem
* Felhasználó nem módosíthatja sem saját, sem más felhasználók adatait
* Adminisztrátor megtekintheti bármely felhasználó adatait
* Adminisztrátor módosíthatja bármely felhasználó adatait

## Felhasználók listázása
* Adminisztrátor meg tudja nézni a felhasználókat
* Tud felhasználót keresni név alapján

## Felhasználói adatok szerkesztése
* Adminisztrátor meg tudja változtatni bármely felhasználó adatait
* A felhasználók nem tudják sem saját, sem mások adatait megváltoztatni

## Felhasználók törlése
* Adminisztrátor ki tudja törölni bármely felhasználót
* A felhasználók nem tudják sem saját magukat, sem másokat törölni

## Kijelentkezés
* Kijelentkezéskor a felhasználói adatok törlésre kerülnek

# Unit tesztek futtatása
Teszt mappából: `flutter test [file_name].dart`