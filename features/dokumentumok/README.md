# Dokumentumkezelési funkciók

## Miért külön fejezetcsomag?

A dokumentumkezelés több, egymással kapcsolatban álló, de eltérő üzleti szabályú folyamatot fed le. A bizonylat piszkozatának mentése, a részleges áruátvétel, a raktárközi átadás, a visszáru, a készletleltár és a pénzügyi számla eltérő készlet- és állapotváltozást jelent. Egyetlen hosszú funkcióleírás ezeket nehezen követhetővé tenné, és könnyen összemosná a fizikai készletmozgást a pénzügyi elszámolással.

Ez a mappastruktúra a Jira feladatcsaládjainak és a kódban látható folyamatoknak megfelelő bontást ad. A státuszok a forráskód alapján ellenőrzendők; a Jira-státusz önmagában nem bizonyítja a kész működést.

## Fejezetbontás

| Dokumentum | Hatókör | Jira-tervforrás |
|---|---|---|
| `alapfolyamatok-es-teljesites.md` | Dokumentumlista és -adatlap, piszkozatok, számozás, rendelés és részleges átvétel/kiszállítás, fennmaradó mennyiség lezárása | `IM-59`–`IM-61`, `IM-68`–`IM-69` |
| `fajlok-pdf-es-esemenytortenet.md` | Dokumentumfájlok, PDF-előállítás és -újrapróbálás, dokumentumtevékenység és auditnyom | `IM-70`–`IM-71` |
| `raktari-muveletek.md` | Raktárközi átadás és tranzit, visszáru és karantén, készletleltár, könyvelt bizonylat javítása/visszafordítása | `IM-62`, `IM-64`–`IM-65`, `IM-72`–`IM-75`, `IM-80`–`IM-81` |
| `kereskedelmi-bizonylatok-es-egyeztetes.md` | Szállítói számlák, vevői számlák, pénzügyi jóváírások, egyeztetés és jóváhagyás | `IM-63`, `IM-66`–`IM-67`, `IM-76`–`IM-79` |

## Feldolgozási sorrend és határ

1. Először a dokumentum alapmodelljét, piszkozat-életciklusát és teljesítési kapcsolatát kell leírni. A rendelés önmagában nem mozgat készletet; az átvétel és kiszállítás külön teljesítési művelet.
2. Ezután következnek a fájlok, PDF-ek és tevékenységnapló, mert ezek a dokumentumokhoz kapcsolódnak, de nem változtatják meg a készletet.
3. A raktári műveletek külön fejezetben szerepelnek. A tranzit, visszáru, karantén és leltár mind saját készletmozgási szabályt jelent.
4. A kereskedelmi bizonylatok külön fejezetet kapnak, hogy a pénzügyi számlázás és a jóváírás ne legyen összetéveszthető az áru fizikai mozgásával.

Az első három terület kódját és Jira-leírásait külön kell ellenőrizni. A kereskedelmi számlák, jóváírások és egyeztetési/jóváhagyási folyamatok a lekérdezéskor nyitott Jira-alfeladatok voltak; ezek dokumentációja csak a tényleges kód felülvizsgálata után állíthat működésről bármit.

## Aktuális munkastátusz

Az alapfolyamat/teljesítés, a fájlok/PDF-ek/eseménytörténet, a raktári műveletek és a kereskedelmi bizonylatok külön dokumentumot kaptak. A leírások statikus kódáttekintésen alapulnak; egyik folyamatot sem futtattam. A kereskedelmi funkciók egy része kódban jelen van, miközben Jira-alfeladataik `To Do` állapotúak; ezért ott a jelenlegi kód és a nyitott fejlesztési terv külön szerepel. A backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`, a frontend `feature/IM-63` @ `d237b0476ba8fbe149926dd1a85dfdacaf4cb8b0` verzión állt a vizsgálatkor. A backend munkafájában dokumentumhoz tartozó lokalizációs és tesztmódosítások voltak; ezeket külön kell kezelni a commitban lévő forráskódtól.

## Jira státuszok a vizsgálatkor

- `IM-59` Release 1: `Testing`; `IM-60`, `IM-61`, `IM-68`–`IM-71`: `Testing`.
- `IM-62` Release 2: `Testing`; `IM-64`–`IM-65`, `IM-72`–`IM-75`, `IM-80`–`IM-81`: `Testing`.
- `IM-63` Release 3: `In Progress`; `IM-66`–`IM-67`, `IM-76`–`IM-79`: `To Do`.

Ezek a Jira állapotai a 2026-11-07-i lekérdezéskor. A `Testing` állapot nem jelenti azt, hogy az összes elfogadási eset sikeresen lefutott; tesztfuttatási eredményt csak tényleges futás alapján rögzítünk.
