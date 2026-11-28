# Funkcióleírások

Ez a könyvtár a rendszer jelenlegi működésének forráskód alapján ellenőrzött leírásait gyűjti. A Jira-feladatok a fejlesztési szándék és a feladat-előzmények megértését segítik; önmagukban nem bizonyítják, hogy a leírt működés elkészült.

## Első munkacsomag-verziók

Az egyes funkcióleírások külön rögzítik az adott kódút vizsgált commitját, mert az alkalmazáság az első munkacsomag óta továbbhaladt.

| Repository | Ág és commit | Helyi munkafa |
|---|---|---|
| Dokumentáció | `feature/structure`, `92f3d1393c3e4127a88edf4e2a98a01363d263f8` | Az `AGENTS.md` nem követett fájl; a funkcióleírások ezen a munkafán készülnek. |
| Frontend | `feature/IM-63`, `07d40bf90140d88df760369994a331bc70893f34` | Az első munkacsomag ellenőrzött snapshotja. Az újabb funkcióleírások saját commitjukat feltüntetik. |
| Backend | `feature/IM-63`, `81c7b98f2bbde0093eaf62ba1b52f18724b88f44` | Több nem commitolt dokumentumkezelési módosítás van; a felhasználói szolgáltatásban cég szerinti listázás is folyamatban van. |
| PDF-renderer | `develop`, `082606d06e205ea86b9475cafe3dafdb7c1ad7ed` | A `README.md` módosított. |

A hitelesítési leírásban hivatkozott kódhelyek a fenti frontend- és backend-commitokhoz tartoznak. A dokumentum a releváns fájlok munkafa-eltérésének ellenőrzésekor nem talált hitelesítési kódot érintő módosítást; a backend felhasználói szolgáltatásában lévő cég szerinti listázás nem része ennek a leírásnak.

## Funkciójegyzék

| Terület | Kódterület | Dokumentáció | Állapot |
|---|---|---|---|
| Hitelesítés és első belépés | Frontend `src/features/auth`, backend `features/auth`, `features/one_time_code`, `features/refresh_token`, `security` | [Fiókaktiválás és hitelesítés](fiokaktivalas-es-hitelesites.md) | Részben ellenőrzött; kódút feltérképezve, futtatás nem történt, nyitott hibajegy tartozik hozzá. |
| Felhasználók, szerepkörök és adminisztráció | Frontend `src/features/users`; backend `features/user` | [Felhasználó-adminisztráció](felhasznalok-es-szerepkorok.md) | Részben ellenőrzött; a kódút feltérképezve, nyitott hatókör- és hozzáférési kérdésekkel. |
| Cégbeállítások és pénznemek | Frontend `settings`; backend `company`, `currency`, `document_prefix` | [Cégbeállítások és pénznemek](cegbeallitasok-es-penznemek.md) | Részben ellenőrzött; statikus kódáttekintés, futtatás nélkül. A bizonylatelőtag-végpontok szerepkör-védelme és a logótulajdonlás tisztázandó. |
| Terméktörzs, kategóriák, attribútumok, márkák és mértékegységek | Frontend `products`, `categories`, `attributes`, `brands`, `units`; backend megfelelő `features/*` területei | [Terméktörzs és katalógusbeállítások](termektorzs-es-katalogusbeallitasok.md) | Részben ellenőrzött; statikus kódáttekintés, futtatás nélkül. A backend-verzió eltér a táblázatban rögzített korábbi snapshot-tól; a funkciódokumentum külön jelöli. |
| Partnerek és kapcsolattartók | Frontend `partners`; backend `partner`, `contact` | [Partnerek és kapcsolattartók](partnerek-es-kapcsolattartok.md) | Részben ellenőrzött; statikus kódáttekintés, futtatás nélkül. |
| Raktárak | Frontend `warehouses`; backend `warehouse`, `warehouse_address` | [Raktárak kezelése](raktarak-kezelese.md) | Részben ellenőrzött; kódút feltérképezve, tesztfuttatás nélkül. |
| Készletek és készletmozgások | Frontend `stocks`; backend `stock`, `stock_balance`, `stock_movement` | [Készletlekérdezés és mozgástörténet](keszletek-es-mozgastortenet.md) | Részben ellenőrzött; csak az olvasási út dokumentálva; a bejövő/kimenő előrejelzés Jira szerint tervezett. |
| Bizonylatok, raktári műveletek és kereskedelmi folyamatok | Frontend `documents`, backend `document*`, `document_line*`, `document_activity`, `document_prefix`, `document_sequence` | [Dokumentumkezelési bontás](dokumentumok/README.md) | Négy külön alfejezet dokumentálja a kódot; statikus ellenőrzés, futtatás nélkül. A kereskedelmi kód és a Jira-státusz között eltérés van. |
| Médiafeltöltés és előnézet | Frontend közös médiafunkciói; backend `media_asset`, `media_usage`; objektumtár | [Médiafeltöltés, előnézet és bélyegképek](mediafeltoltes-elonezet-es-belyegkepek.md) | Részben ellenőrzött; statikus kódáttekintés, futtatás nélkül. A használatban lévő objektum törlése, tulajdonosi hatókör és bélyegképtakarítás nyitott. |
| Irányítópult, jelentések és értékesítés | Frontend `dashboard`, `reports`, `sales`; backend megfelelő doménjei | [Irányítópult, jelentések és értékesítés](iranyitopult-jelentesek-es-ertekesites.md) | A képernyőkód csak fejlécvázakat tartalmaz; a funkcionális megvalósítás nem igazolható a vizsgált forrásban. |
| PDF-renderelés | Külön `pdf-renderer` repository | [PDF-renderelő szolgáltatás](pdf-renderelo-szolgaltatas.md) | Részben ellenőrzött; statikus kódáttekintés, futtatás nélkül. |
| Keresztmetszeti infrastruktúra, levelezés és aszinkron feldolgozás | Backend `common`, alkalmazás- és konténerkonfiguráció | Későbbi dokumentáció | Nincs dokumentálva. |

## Jira-tervforrások

A Jira `IM` projektjének feladatait a kóddal való összevetéshez néztem át. A hitelesítési folyamat első feladatai többek között az [IM-4](https://szaboroland1213.atlassian.net/browse/IM-4)–[IM-18](https://szaboroland1213.atlassian.net/browse/IM-18) jegyekben szerepelnek. A jelszóbeállítás és az emailkód igazolása közötti hiányt már rögzíti az [IM-39 hibajegy](https://szaboroland1213.atlassian.net/browse/IM-39), amely `To Do` állapotú. Új, azonos tartalmú hibajegy nem készült.

## Haladási szabály

Egy funkció csak a hozzá tartozó felület/API-belépési pont, üzleti logika és adattárolási út áttekintése után kerülhet a jegyzékbe. A `részben ellenőrzött` jelölés nem jelenti, hogy a funkciót futtatással vagy tesztekkel is igazoltuk. A kódban található tesztek meglétét és a tényleges tesztfuttatást külön kell rögzíteni.
