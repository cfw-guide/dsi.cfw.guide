# A TWiLight Menu++ telepítése

1. Töltsd le a [`TWiLightMenu-DSi.7z`](https://github.com/DS-Homebrew/TWiLightMenu/releases/latest/download/TWiLightMenu-DSi.7z) legutolsó verzióját
   - Ha nem tölt le, tekintsd meg a [release oldalt](https://github.com/DS-Homebrew/TWiLightMenu/releases/latest) és görgess le a `Assets`-ig a fájl letöltéséhez
2. Csomagold a `TWiLightMenu-DSi.7z` fájlt
   - Ha Windows-t használsz, kattints jobb gombbal a `TWiLightMenu-DSi.7z` fájlra, válaszd a `További lehetőségek megjelenítése' (Show more options) opciót (ha Win11-et használsz), menj `7-zip`felé, majd kattints az`Archívum megnyitása\` (Open archive) opcióra
3. Ha az Unlaunxh nincs telepítve, töröld a `boot.nds` fájlt az SD kártyád gyökeréből
4. A `TWiLightMenu-DSi`- ből másold a következő fájlokat/mappákat az SD kártyát gyökerébe:
   - `_nds`
   - `BOOT.NDS`
   - `roms`
   - Ha a hiyaCFW telepített, másold a `title` mappát is az SD kártyád gyökerébe

::: warning

Ha a következő hibaüzenetet kapod: **"The filename you've specified is either invalid or too long. Specify a different filename"**, ez azt jelenti, hogy a Windows beépített kicsomagoló programját használod, és a [Kezdeti lépések](get-started.html) részben leírtak szerint egy kompatibilis kicsomagoló programot, például a [7-zip](https://7-zip.org/)-et kell használnod helyette.

:::

::: tip

Ha szeretnél játékokakkal játszani a DS(i) & GBA megelőző időkből és/vagy használni további szolgáltatások (add-on-ként ismerted), tekintsd meg a [Bővítmények telepítését](https://wiki.ds-homebrew.com/twilightmenu/installing-addons?tab=manual).

:::

### Telepítés után

Indítsd el az [exploit-ot amit használtál](launching-the-exploit.html) a dumpTool indításához és a TWiLight Menu++ el fog indulni. Kérni fogja, hogy válassz nyelvet és régiót. Ezeknek nem kell egyezniük a konzolod nyelvével vagy régiójával, szóval állítsd őket arra, amik neked megfelelnek.

::: tip

Folytatás [Az Unlaunch telepítése](installing-unlaunch.html)-vel (Opcionális)

:::
