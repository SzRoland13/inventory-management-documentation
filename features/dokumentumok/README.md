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

A négy terület kódját a `develop` verziók alapján ellenőriztem. A kereskedelmi számlák, jóváírások és egyeztetési/jóváhagyási folyamatok egy része már a kódban szerepel, beleértve a nem mentő preview végpontot is. A korábban feljegyzett Jira-státuszok történetiek; aktuális státuszt új Jira-lekérdezés nélkül nem állítok.

## Aktuális munkastátusz

Az alapfolyamat/teljesítés, a fájlok/PDF-ek/eseménytörténet, a raktári műveletek és a kereskedelmi bizonylatok külön dokumentumban szerepelnek. A dokumentumok a backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e` és frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b` állapotát rögzítik. Statikus kódáttekintés történt; egyik folyamatot sem futtattam. A munkafák tiszták voltak.

## Jira státuszok a vizsgálatkor

- `IM-59` Release 1: `Testing`; `IM-60`, `IM-61`, `IM-68`–`IM-71`: `Testing`.
- `IM-62` Release 2: `Testing`; `IM-64`–`IM-65`, `IM-72`–`IM-75`, `IM-80`–`IM-81`: `Testing`.
- `IM-63` Release 3: `In Progress`; `IM-66`–`IM-67`, `IM-76`–`IM-79`: `To Do`.

Ezek a Jira állapotai a 2026-11-07-i lekérdezéskor. A `Testing` állapot nem jelenti azt, hogy az összes elfogadási eset sikeresen lefutott; tesztfuttatási eredményt csak tényleges futás alapján rögzítünk.
