# Bevezetés

Egy mobilapplikáció elkészítését választottuk a lehetőségek közül. Az alkalmazás Flutter keretrendszerben készült. A keretrendszer egy multiplatform fejlesztési eszköz, amely segítségével mobil, asztali illetve webes felületre is készíthető alkalmazás egyazon kódbázis segítségével. Az egyszerűség kedvéért csak az Android platformra koncentráltunk. Állapotkezelésre egy fejlettebb technológiát, a mobx könyvtár használatát választottunk, amely az observer mintán alapszik. Az api kommunikációt pedig a dio könyvtárral valósítottuk meg.

# Alkalmazás felépítés

![image](https://user-images.githubusercontent.com/47359412/144765373-1b8f9e8c-1f9d-4184-b253-7307b58f64c0.png)

_Flutter projekt felépítése_

## Fő tartalmi elemek:
* android, ios : Ezek a mappák tartalmazzák a platformspecifikus natív kódot. (Jelen esetben nem kellett módosítani jelentősen)
* assets: Az erőforrásfájlok itt találhatóak, azaz a nyelvi fájl(ok), a képek illetve az api konfigurációs fájlja is.
* **lib: Az alkalmazás közös kódbázisa ebben a mappában található.**
* test: Különböző teszteket tartalmaz.
* pubspec.yaml: Ebben a fájlban találhatók meg az app különböző metainformációi (pl: függőségek importja, verzió, erőforrások importjai stb.)

## Közös kódbázis felépítése

![image](https://user-images.githubusercontent.com/47359412/144765798-65fceded-bccf-4db7-8166-4f23deca0461.png)

_Közös kódbázis felépítése_

### api
Az _api.dart_ fájl egy afféle összesítő fájl, melyből lekérhetők a specifikus apiosztályok. Ezek az osztályok a _caff_api.dart_ és a _user_api.dart_. A tényleges network kommunikáció ezekben a fájlokban található. Minden fügvény egy neki megfelelő végpontra van bekötve. Az _error_handler.dart_ az esetleges kivételek kezelése céljából egy függvényt tartalmaz, illetve az _api_util.dart_-ban különböző apival kapcsolatos értékek kerülnek eltárolásra. Az interceptors mappában foglalnak helyet az interceptorok. Ezek a konkrét hívások előtt, illetve után lefutó függvényeket implementálnak, lehetőséget biztosítva jelen esetben a bejelentkezéskor kapott adatok eltárolására és a megfelelő hívások bearer tokennel való felparaméterezésére.

### config
A felhasznált téma és a színkonstansok  fájlja található a mappában.

### exceptions
Az custom kivételek osztályai találhatók ebben a mappában.

### models
Az alkalmazásban használt különböző modellek mappája.

### routes
A navigációt elősegítő osztályok itt találhatóak.

### services
Szervizosztályok a különböző külső folyamatok kiszervezésére.

### stores
Ezekben az osztályokban történik az adatok kezelése, vezérlésére. A megjelenítés ezen osztályok tagjaihoz van kapcsolva.

### ui
Ezek pedig a megjelenítésért felelős osztályok.

# Biztonság

## Validáció
Minden form jellegű mezőnél kliensoldali validációt alkalmaztunk. A legtöbb esetben azt vizsgáltuk meg, hogy az adott mező tartalmaz-e értéket, viszont például az email mezőt tüzetesebben megvizsgáltuk, hogy érvényes email címet használt-e a felhasználó.

## Engedélyek
Két szerepkörre osztottuk a felhasználók csoportját. A sima felhasználónak kevesebb dologhoz van engedélye, mint az Admin felhasználónak. Ennek fényében az egyszerű felhasználó olykor nem lát különböző felületeket, vagy nem éri el az adott oldalakat.

# Felhasználói felület



