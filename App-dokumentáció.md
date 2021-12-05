# Bevezetés

Egy mobilapplikáció elkészítését választottuk a lehetőségek közül. Az alkalmazás Flutter keretrendszerben készült. A keretrendszer egy multiplatform fejlesztési eszköz, amely segítségével mobil, asztali illetve webes felületre is készíthető alkalmazás egyazon kódbázis segítségével. Az egyszerűség kedvéért csak az Android platformra koncentráltunk.

# Alkalmazás felépítés

![image](https://user-images.githubusercontent.com/47359412/144765373-1b8f9e8c-1f9d-4184-b253-7307b58f64c0.png)

_Flutter projekt felépítése_

## Fő tartalmi elemek:
* android, ios : Ezek a mappák tartalmazzák a platformspecifikus natív kódot. (Jelen esetben nem kellett módosítani jelentősen)
* assets: Az erőforrásfájlok itt találhatóak, azaz a nyelvi fájl(ok), a képek illetve az api konfigurációs fájlja is.
* **lib**: Az alkalmazás közös kódbázisa ebben a mappában található.
* test: Különböző teszteket tartalmaz.
* pubspec.yaml: Ebben a fájlban találhatók meg az app különböző metainformációi (pl: függőségek importja, verzió, erőforrások importjai stb.)

## lib



# Működés