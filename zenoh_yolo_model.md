# Áttekintés

A **YOLOv11 (You Only Look Once, Version 11)** egy valós idejű objektumdetektáló algoritmus, amely a számítógépes látás területén kiemelkedő teljesítményt nyújt sebességben és pontosságban. A YOLO család tizenegyedik generációjaként került kifejlesztésre, és a PyTorch keretrendszeren alapul. Gyorsaságát és hatékonyságát a könnyű súlyú architektúrájának és optimalizált kódstruktúrájának köszönheti.

# Projekt működése

## 1. `train.py`

* ###   Célja: 
    * YOLOv11 modell feltanítása egyedi adatkészlet alapján

* ###   Működése:
    * Paraméterek:
      * `model`
      * `data`
      * `hyp`
      * `epochs`
      * `batch`
      * `imgsz`
      * `format`
      * `save_dir`
      * `optimizer`

* ###   Használat:
  ``` bash
  python src/train.py <model> <data> <hyp> <epochs> <batch> <imgsz> <format> <save_dir> <optimizer>
  ```

## 2. `detect.py`

* ###   Célja: 
    * A script célja, hogy különböző forrásokból (kamera, kép, videó) objektumokat detektáljon egy YOLOv11 modell segítségével, és a detektált eredményeket ```zenoh```-n keresztül publikálja vagy fájlokba menti további felhasználásra.

* ###   Működése:
    * Paraméterek:
      * `config`
      * `weights` 
      * `source_type`
      * `video_path`
      * `image_path`
      * `camera_id`
      * `camera_ip`
      * `save_results`
      * `save_dir`
      * `show`

    * Források támogatása:
      * Kamera: Lokális (nem lett tesztelve) vagy IP alapú kamera adatainak feldolgozása.
      * Kép: Egy adott kép gyors elemzése.
      * Videó: Folyamatos feldolgozás előre rögzített videók esetén.
      >**WSL**-ben `device id` beállítása (pl.: /dev/video0 ) a `usbipd` package segítségével valósulhat meg, natív Linux rendszereken erre nincs szükség. A package elérhetősége: **https://github.com/dorssel/usbipd-win/wiki/WSL-support**

* ###   Főbb funkciók:

    * Objektumok detektálása:
      * Kép elemzése
      * Videó elemzése
      * Kameraképek feldolgozása

    * Eredmények kezelése és publikálása

    * Kimeneti struktúra: Az eredményeket a mentett `predict` mappák alapján dolgozza fel, és azonosítja a legutóbb frissített eredményeket.
---------
* ###   Használat:

IP-s kamera használata esetén először el kell indítani a streamet, majd a ```zenoh_pubsub.py```-t, utána a ```detect.py```-t, végül a ```http_to_zenoh.py```-t.

  A script indítása:

  Példa:
  ``` r
  python src/detect.py --weights models/train2/weights/best.pt --source_type video --video_path <path> --save_results --show
  ```

## 3. `card_gen.cpp`

* ###   Célja: 
    * Dummy hallgatói- és alkalmazotti kártyák generálása

* ###   Működése:
    * Bemeneti adatok és sablonok kezelése:
      A script indulásakor betölti a szükséges adatokat és fájlokat, például:
        * Kártyák sablonjai (hallgatói- és alkalmazotti sablonok)
        * Igazolvénykép és vonalkód képek
        * Attribútumok, mint nevek, ID-k és egyedi kódok

    * Kombinációk generálása:
      * A node nem használ hagyományos beágyazott ciklusokat, hanem a kombinációk számítását indexelési logika alapján oldja meg. Ez lehetővé teszi:
        * Az összes lehetséges kombináció gyors generálását a sablonok és attribútumok között
        * A kód egyszerűsítését és a skálázhatóság növelését

    * Attribútumok pozicionálása és megjelenítése:
      A `cv::Mat` és a `cv::freetype` könyvtárak segítségével a következő elemek kerülnek megjelenítésre a kártyákon:
        * **Név:** A megfelelő helyen jelenik meg a sablon típusától függően
        * **Kártya- és ID-szám:** Egyedi azonosítók a sablon típusához igazított pozíciókban
        * **Igazolványkép:** A sablon típusának megfelelő elhelyezéssel hallgatói- vagy alkalmazotti kártyákon
        * **Vonalkód:** Előre generált vonalkód képek pozicionálva

      A sablon és attribútum típusának ellenőrzése feltételes logikával történik, például a `find("student")` metódus segítségével

    * Kimenet mentése:
      A generált kártyákat a megadott kimeneti könyvtárba menti:
        * A kártyák neve `card<number>.png` formátumban kerül elmentésre, ahol `<number>` egy növekvő index
        * A kimeneti könyvtárat a rendszer automatikusan létrehozza, ha az nem létezik

    * Felhasználói értesítések:
      A script folyamatosan tájékoztatja a felhasználót a következőkről:
        * A generálás állapota és hibák (például hiányzó fájlok)
        * A generált kártyák elérési útjai

* ###   Főbb funkciók:

    * Dinamikus kombinációkezelés:
      * Egyedi algoritmus gondoskodik arról, hogy minden lehetséges attribútumkombináció kártyára kerüljön

    * Sablonok kezelése:
      * Külön diák- és dolgozói kártya elrendezések támogatottak

    * Skálázhatóság:
      * Új attribútumok vagy sablonok hozzáadása könnyedén bővíti a generált kártyák számát

    * Hibakezelés:
      * Hiányzó fájlok esetén a rendszer értesíti a felhasználót, és megakadályozza az érvénytelen kártyák generálását

* ###   Használat:
  
  A script indítása:
  ``` r
  g++ -o card_gen card_gen.cpp pkg-config --cflags --libs opencv4 freetype2
  ```
  
## 4. `card_augmenter.cpp`

* ###   Célja: 
    *  Egy automatizált rendszer kialakítása, amely kártyaképeket kombinál véletlenszerű háttérképekkel

* ###   Fő feladatai:
    * Kártyaképek és háttérképek betöltése adott mappákból (A használt hátterek az `img/background_samples` mappában találhatóak.)
    * Kártyák átméretezése, elforgatása és véletlenszerű elhelyezése a háttéren
    * Az eredmény mentése új képfájlokba

* ###   Osztály fő elemei:

    * Konstruktor:
      * **Paraméterek**: `cards_dir` (kártyaképek mappa) és `output_dir` (kimeneti mappa)
      * A kártya- és háttérképek betöltése a megadott mappákból
      * Input mappa ürességének ellenőrzése

    * `getter` és `setter` metódusok:
      * Getterek a kártyák, hátterek és az output mappa eléréséhez.
      * `setCardsDir`: Kártyaképek újr betöltése, átalakítása RGBA formátumba, ha szükséges.
      * `setOutputDir`: Az output mappa frissítése.

    * Augmentáció:
      * `augmentCard`: Egy kártyakép véletlenszerű átméretezése, elforgatása, és egy háttérkép véletlenszerű pontjára helyezése.
        * Átlátszósági csatornával dolgozik, így csak a nem átlátszó pixelek kerülnek rá a háttérre
      * A kártyák és hátterek arányainak dinamikus kezelése, hogy minden generált kép egyedi legyen

    * Mentés:
      * `saveGeneratedImage`: A generált képeket JPEG formátumban történe mentése az output mappába, `generated_image_new_X.jpg` formátumú névvel

* ###   Több kártya kezelése:

    * A kártya augmentálása kiterjesztve: minden háttérre véletlenszerűen két kártya elhelyezése (csak egy is lehetséges)
    * A második kártya véletlenszerű kiválasztása a kártyák listájából

* ###   Főprogram:

    * Az input mappák érvényességének és létezésének ellenőrzése
    * Egyed példányosítás és a `processAllCards` függvény meghívása
    * Generált képek mentése az `output` mappába

* ###   Hibakezelés:

    * Az üres képek vagy hibás útvonalak esetén figyelmeztetések kiírása
    * Bármelyik szükséges mappa üressége esetén a program leállítása

* ###   Használat:

  A node indítása:
  ``` r
  g++ -o card_augmenter card_augmenter.cpp pkg-config --cflags --libs opencv2
  ```

# Tanítási eredmények, tapasztalatok
## Dataset
  A `ros_yolo_model` nevezetű projektben használttal megegyező dataset-et használtunk. 
  Az eredmények és a diagramok megtalálhatóak a `\models` mappában.
  
  Az első tanítás az egész dataset-en történt, viszont kizárólag teszt jelleggel, ebből kifolyólag nem tekinthető használható modelnek.
  A második tanítás szintén az egész dataset-en történt, 16 batch-el, 50 epoch-al. Ez volt az első ténylegesen használható model.
  A harmadik-, negyedik- és ötödik tanításokat kizárólag a `cards` dataset-en végeztük, különböző `optimizer`-ek használatával: `wadam`, `adam`, `nadam`.
  A hatodik, avagy a végleges model tanítása a teljes dataset-en történt, 16 batch-el, 50 epoch-al és `SGD` optimizer-rel.