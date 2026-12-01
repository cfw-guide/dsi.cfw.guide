# SD kártya telepítés

Ez az oldal az SD kártyád előkészítéséről szól az eszközödhöz. A folyamat során formázzuk az SD kártyát, majd ellenőrizzük hibákra.

::: danger

Legyél biztos abban, hogy lementetted az SD kártyád tartalmát MIELŐTT követnéd a lépéseket. Az SD kártya WIPEOLVA lesz a folyamat során.

:::

::::::::: tabs

:::::::: tab default Windows

### I. rész - Az SD kártya formázása

::: warning

**Nem** ajánlott a Windows beépített formáző eszközének használata, mert kompatibilitási problémákat okozhat a homebrew-okkal, mivel az SD kártyát nem a megfelelő (SD Association) specifikáció szerint formázza.

:::

Válassz ki egy formázási módszert, majd folytasd a II. résszel, hogy ellenőrizd, nincs-e hiba a kártyádon.

::::::: tabs id="windows-formatter"

:::::: tab default sdFormatWindows

#### I. rész - Az SD kártya formázása az sdFormatWindows-szal

::: tip

A víruskereső szoftvered lehet, hogy vírusként jelzi ezt az alkalmazást. Ez hamis pozitív, az alkalmazás használata biztonságos.

:::

1. Töltsd le az [sdFormatWindows](https://github.com/flashcarts/sdFormatWindows/releases/latest/download/sdFormatWindows.exe) legutolsó verzióját
2. Futtasd az `sdFormatWindows` -ot (az `.exe` fájlt) a letöltési helyén, adminisztrátori joggal ha szükséges
3. Válaszd ki az SD kártya meghajtód
   - Ha az SD kártyád 32 GB vagy kevesebb használhatod az alapértelmezett beállításokat
   - Ha az SD kártyád **64 GB vagy több** engedélyezd a **"Format as FAT32"** és a **"Force 32KiB Cluster Size"** opciókat
4. Nyomd meg a `Format` gombot a formázás elindításához

::::::

:::::: tab SD Memory Card Formatter + GUIFormat

#### I. rész (Alternatív) - SD Memory Card Formatter és GUIFormat

::: warning

Ügyelj arra, hogy az SD-kártyád méretének megfelelő fület válaszd. Ez nagyon fontos, mert ha rossz fület választasz, előfordulhat, hogy a kártyát a nem megfelelő fájlrendszerre formázod!

:::

::::: tabs id="windows-card-size"

:::: tab default 32 GB vagy kevesebb

1. Töltsd le az [SD Memory Card Formatter](https://www.sdcard.org/downloads/formatter/sd-memory-card-formatter-for-windows-download/). legutolsó verzióját.
2. Helyezd be az SD kártyád a számítógépbe.
3. Futtasd az `SD Card Formatter Setup`-ot (az `.exe` fájlt) a letöltött `.zip` fájlból rendszergazda joggal a program telepítéséhez.
4. Futtasd az `SD Card Formatter`-t a Start menüből.
5. Válaszd ki az SD kártyád betűjelét a `Select card`-nál.
   - Legyél biztos abban, hogy a jó meghajtó betűt választod, egyébként rossz merevlemezt törölhetsz!
6. Ügyelj rá, hogy a `Quick Format` ki legyen választva.
7. Kattints a `Format`-ra.
8. Kattints az `OK`-ra.
9. Várd meg amíg a formázás befejeződik.
10. Kattints az `OK`-ra.
11. Zárd be az SD Card Formatter programot.

::::

:::: tab 64 GB vagy nagyobb

1. Töltsd le az [SD Memory Card Formatter](https://www.sdcard.org/downloads/formatter/sd-memory-card-formatter-for-windows-download/). legutolsó verzióját.
2. Helyezd be az SD kártyád a számítógépbe.
3. Futtasd az `SD Card Formatter Setup`-ot (az `.exe` fájlt) a letöltött `.zip` fájlból rendszergazda joggal a program telepítéséhez.
4. Futtasd az `SD Card Formatter`-t a Start menüből.
5. Válaszd ki az SD kártyád betűjelét a `Select card`-nál.
   - Legyél biztos abban, hogy a jó meghajtó betűt választod, egyébként rossz merevlemezt törölhetsz!
6. Ügyelj rá, hogy a `Quick Format` ki legyen választva.
7. Kattints a `Format`-ra.
8. Kattints az `OK`-ra.
9. Várd meg amíg a formázás befejeződik.
10. Kattints az `OK`-ra.
11. Zárd be az SD Card Formatter programot.

:::warning Megjegyzés

**Még nem vagy kész!** A SD kártyád exFAT-ra lesz formázva ezen a ponton. A következő lépések formázzák FAT32-re.

:::

12. Töltsd le a [GUIFormatot.](https://ridgecrop.co.uk/guiformat.htm)-ot
13. Futtasd a `guiformat.exe`-t.
14. Válaszd ki az SD kártyád betűjelét a `Drive` alatt.
    - Legyél biztos abban, hogy a jó meghajtó betűt választod, egyébként rossz merevlemezt törölhetsz!
15. Állítsd be az `Allocation size unit`-ot `32768`-ra.
16. Ügyelj rá, hogy a `Quick Format` ki legyen választva.
17. Kattints a `Start`-ra.
18. Kattints az `OK`-ra.

:::info Hibák a GUIFormat-ban

A GUIFormat használata során hibaüzenetbe futhatsz. Az alábbiakban megtalálhatók a lehetséges hibakódok és megoldások:

**Failed to open device: GetLastError()=32**

- Csukj le mindent, ami esetleg használhatja az SD kártyát, mint például bármelyik Fájlkezelő ablak.

**GetLastError()=1117**

- Lehet, hogy az SD-kártyád írásvédelmi kapcsolója be van kapcsolva. Az SD kártya írásához a tolókapcsolót felfelé kell állítani. (beleértve a formázást is)

:::

19. Várd meg amíg a formázás befejeződik.
20. Kattints a `Close`-ra.

::::

:::::

::::::

:::::::

### II. rész - Az SD kártya írás/olvasás ellenőrzése

1. Töltsd le és csomagold ki [a h2testw archívot](http://www.heise.de/ct/Redaktion/bo/downloads/h2testw_1.4.zip) bárhova a számítógépeden
   - Ha a fenti link nem működik, töltsd le az [archive.org-ról](https://web.archive.org/web/20210912045431/http://www.heise.de/ct/Redaktion/bo/downloads/h2testw_1.4.zip-ról)
   - Külső eszközre is kicsomagolhatod, amíg az a külső eszköz nem az SD kártyád
2. Az SD kártyád legyen beillesztve a gépbe, majd futtasd a `h2testw.exe` fájlt\`
3. Válaszd ki milyen nyelven szeretnéd a h2testw-t látni
4. Válaszd ki az SD kártyád betűjelét, mint célt
5. Bizonyosodj meg róla, hogy az `all available space` van kiválasztva
6. Kattints a `Write + Verify`-re (Ha ez az opció ki van szürkítve, biztosítsd, hogy formáztad az SD kártyát az I. részben írt lépések szerint

- Várj, amíg a folyamat befejeződik

::: tip

Ha a teszt eredménye `Test finished without errors`, az SD kártyád hibátlan, és törölheted a `.h2w` fájlokat az SD kártyádról.

:::

::: danger

Ha a teszt bármi más eredményt mutat, akkor az SD kártyád valószínűleg hibás, vagy sérült, és le kell cserélned!

:::

::::::::

:::::::: tab Linux

::: tip

Ez a rész leformázza az SD kártyát az SD Card Association előírásai szerint. Ez javíthat számtalan problémát, ami homebrew alkalmazások futtatásakor előfordulhat.

:::

::: danger

Bármilyen 64GB vagy nagyobb SD exFAT-ra lesz formázva ebben a folyamatban. Követned _kell az I. és II. részt egyaránt a `FAT32`-re újra formázáshoz.

:::

### I. rész - Az SD kártya formázása az sdFormatLinux-szal

1. Ellenőrizd, hogy az SD kártyád **nincs** bedugva a Linux gépedbe
2. Töltsd le az [sdFormatLinux](https://github.com/profi200/sdFormatLinux/releases/download/v0.2.0/sdFormatLinux_v0.2.0.7z) legutolsó verzióját a számítógépedre
3. Indítsd el a Linux Terminal-t
4. Írd be, hogy `watch "lsblk"`
5. Helyezd az SD kártyád a Linux számítógépbe
6. Figyeld a kimenetet. Valami hasonlót kell kapj:

```
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
mmcblk0     179:0    0   3,8G  0 disk
└─mmcblk0p1 179:1    0   3,7G  0 part /run/media/user/FFFF-FFFF
```

1. Jegyezd fel az eszköz nevét. A fenti példánkban ez `mmcblk0` volt
   - - Ha az `RO` 1-re állított, ellenőrizd, hogy a zároló csúszka nincs-e lehúzva
   - Legyél biztos benne, hogy a megcélzott **eszköz** az az `mmcblk0`eszköz, nem pedig az `mmcblk0p1` partíció
2. Nyomj CTRL + C-t a menüből kilépéshez
3. Navigálj oda, ahova kicsomagoltad az sdFormatLinux-ot
4. Futtasd a `sudo ./sdFormatLinux -f -e trim /dev/(eszköz neve fentről)` parancsot az SD kártyád formázásához

::: tip

Ha egy hibaüzentet kapsz ezzel a tartalommal: `Error: Device is mounted` akkor futtatnod kell a `sudo umount /dev/(partíció neve fentről)` parancsot annak érdekében, hogy végre tudd hajtani a fenti lépést.

:::

### II. rész - Az SD kártya formázása az mkdosfs-sel

Ez a rész 64 GB-nál nagyobb SD kártyák FAT32-re formázását írja le.

::: tip

Ha az SD kártyád 32GB vagy kevesebb ugorj a III. részhez.

:::

1. Ellenőrizd, hogy az SD kártyád **nincs** bedugva a Linux gépedbe
2. Indítsd el a Linux Terminal-t
3. Írd be, hogy `watch "lsblk"`
4. Helyezd az SD kártyád a Linux számítógépbe
5. Figyeld a kimenetet. Valami hasonlót kell kapj:

```
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINT
mmcblk0     179:0    0   3,8G  0 disk
└─mmcblk0p1 179:1    0   3,7G  0 part /run/media/user/FFFF-FFFF
```

1. Jegyezd fel a partíció nevét. A fenti példánkban ez `mmcblk0p1` volt
   - - Ha az `RO` 1-re állított, ellenőrizd, hogy a zároló csúszka nincs-e lehúzva
   - Legyél biztos benne, hogy a megcélzott **partíció**, az `mmcblk0p1` nem pedig az `mmcblk0` eszköz
2. Nyomj CTRL + C-t a menüből kilépéshez
3. Futtasd a `sudo mkdosfs /dev/(partíció neve fentről) -s 64 -F 32` parancsot az SD kártyád FAT32-re formázásához

### III. rész - Az F3 használata

1. Töltsd le és csomagold ki [az F3 archívot](https://github.com/AltraMayor/f3/archive/v10.0.zip) bárhova a számítógépeden.
2. Indítsd el a terminált az F3 könyvtárában
3. Futtasd a `make`-et az F3 fordításához
4. Futtasd `cd build` parancsot, hogy belépj a `build` mappába, ahova az F3 fordításra került
5. Bedugott és csatolt SD kártya mellett futtasd az `./f3write <your sd card mount point>` parancsot
   - Várj, amíg a folyamat befejeződik. Alább egy példa kimenet látható:
   ```
   $ ./f3write /media/michel/6135-3363/
   Free space: 29.71 GB
   Creating file 1.h2w ... OK!
   ...
   Creating file 30.h2w ... OK!
   Free space: 0.00 Byte
   Average Writing speed: 4.90 MB/s
   ```
6. Futtasd a `./f3read <your sd card mount point>` parancsot

- Várj, amíg a folyamat befejeződik. Alább egy példa kimenet látható:
  ```
  $ ./f3read /media/michel/6135-3363/
                    SECTORS      ok/corrupted/changed/overwritten
  Validating file 1.h2w ... 2097152/        0/      0/      0
  ...
  Validating file 30.h2w ... 1491904/        0/      0/      0

     Data OK: 29.71 GB (62309312 sectors)
  Data LOST: 0.00 Byte (0 sectors)
              Corrupted: 0.00 Byte (0 sectors)
     Slightly changed: 0.00 Byte (0 sectors)
           Overwritten: 0.00 Byte (0 sectors)
  Average Reading speed: 9.42 MB/s
  ```

___

::: tip

Ha a teszt eredménye `Data LOST: 0.00 Byte (0 sectors)`, az SD kártyád rendben van és most már törölheted az összes `.h2w` fájlt róla.

:::

::: danger

Ha a teszt bármi más eredményt mutat, akkor az SD kártyád valószínűleg hibás, vagy sérült, és le kell cserélned!

:::

::::::::

:::::::: tab macOS

### I. rész - Az SD kártya formázása az SD Formatter-rel

::: tip

Ez a rész leformázza az SD kártyát az SD Card Association előírásai szerint. Ez javíthat számtalan problémát, ami homebrew alkalmazások futtatásakor előfordulhat.

:::

::: danger

Bármilyen 64GB vagy nagyobb SD exFAT-ra lesz formázva ebben a folyamatban. Követned _kell_ a II. részt a `FAT32`-re újra formázáshoz.

:::

1. Töltsd le az [SD Formatter](https://www.sdcard.org/downloads/formatter/sd-memory-card-formatter-for-mac-download/) legutolsó verzióját
   - Fogadd el a Végfelhasználói licencszerződést a letöltés indításához
2. Futtasd az `Install SD Card Formatter`-t (az `.mpkg` fájlt) a letöltött `.zip` fájlból
3. Futtasd az `SD Card Formatter`-t
4. Válaszd ki az SD kártyád
5. Ellenőrizd, hogy a `Quick Format` opció be van-e pipálva
6. Indíts el a formázást

### II. rész - Az SD kártyád formázása Disk Utility-vel

Ez a rész 32 GB-nál nagyobb kártyák FAT32-re formázását írja le.

::: tip

Ha az SD kártyád 32GB vagy kevesebb ugorj a III. részhez.

:::

#### OS X El Capitan (10.11) és későbbi

1. Indítsd el a Disk Utility alkalmazást
2. Válaszd a `Show All Devices` opciót a bal felső `View` panelen
3. Válaszd ki az SD kártyád az oldalpanelen
   - Legyél biztos abban, hogy a jó meghajtót választod, egyébként rossz merevlemezt törölhetsz!
4. Kattints az `Erase`-re felül
5. Ellenőrizd, hogy a `Format` beállítása `MS-DOS (FAT32)`
   - El Capitan (10.11)-tól Catalina (10.15)-ig válaszd az `MS-DOS (FAT)` opciót
6. Ellenőrizd, hogy a `Scheme` beállítása `Master Boot Record`
   - Ha a `Scheme` nem jelenik meg, nyomj `Cancel`-t és ellenőrizd, hogy az eszközt választottad-e ki egy kötet helyett
7. Kattints az `Erase`-re, majd a `Close`-ra

#### OS X Yosemite (10.10) és korábbi

1. Indítsd el a Disk Utility alkalmazást
2. Válaszd ki az SD kártyád az oldalpanelen
   - Legyél biztos abban, hogy a jó meghajtót választod, egyébként rossz merevlemezt törölhetsz!
3. Kattints az `Partition`-re felül
   - Ha a `Partition` nem jelenik meg, ellenőrizd, hogy az eszközt választottad-e ki egy kötet helyett
4. Ellenőrizd, hogy a `Partition Layout` beállított `1 Partition`-re
5. Ellenőrizd, hogy a `Format` beállítása `MS-DOS (FAT)`
6. Az Options gombnál (a partíciós tábla alatt), válaszd a `Master Boot Record` opciót.
7. Kattints az `OK` -> `Apply` -> `Partition` opciókra

### III. rész - Az F3 használata

1. Nyisd meg a terminált
2. Telepítsd az F3-t a brew-ból a `brew install f3` futtatásával
   - Ha nincs brew-od, telepítsd azt a [brew.sh](https://brew.sh) oldaon található instrukciók alapján
3. Bedugott és csatolt SD kártya mellett futtasd az `./f3write <your sd card mount point>` parancsot
   - Várj, amíg a folyamat befejeződik. Alább egy példa kimenet látható:
   ```
   $ f3write /Volumes/SD\ CARD
   Free space: 29.71 GB
   Creating file 1.h2w ... OK!
   ...
   Creating file 30.h2w ... OK!
   Free space: 0.00 Byte
   Average Writing speed: 4.90 MB/s
   ```
4. Futtasd a `./f3read <your sd card mount point>` parancsot
   - Várj, amíg a folyamat befejeződik. Alább egy példa kimenet látható:
   ```
   $ f3read /Volumes/SD\ CARD
                     SECTORS      ok/corrupted/changed/overwritten
   Validating file 1.h2w ... 2097152/        0/      0/      0
   ...
   Validating file 30.h2w ... 1491904/        0/      0/      0

      Data OK: 29.71 GB (62309312 sectors)
   Data LOST: 0.00 Byte (0 sectors)
               Corrupted: 0.00 Byte (0 sectors)
      Slightly changed: 0.00 Byte (0 sectors)
            Overwritten: 0.00 Byte (0 sectors)
   Average Reading speed: 9.42 MB/s
   ```

___

::: tip

Ha a teszt eredménye `Data LOST: 0.00 Byte (0 sectors)`, az SD kártyád rendben van és most már törölheted az összes `.h2w` fájlt róla.

:::

::: danger

Ha a teszt bármi más eredményt mutat, akkor az SD kártyád valószínűleg hibás, vagy sérült, és le kell cserélned!

:::

::::::::

:::::::::

::: tip

Most már helyreállíthatod az SD kártyád tartalmát és folytathatod.

:::

