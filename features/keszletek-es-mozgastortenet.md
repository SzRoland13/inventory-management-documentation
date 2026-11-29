# Készletlekérdezés és mozgástörténet

## Rövid leírás

A készletoldal két, szerveroldalon lapozott, csak olvasási nézetet ad: az aktív termékek és aktív raktárak aktuális egyenlegét, valamint a könyvelt készletmozgások történetét. A felületen nincs közvetlen készletmódosító művelet; a készletet módosító könyvelést a dokumentumfolyamatokhoz kapcsolódó backend útvonal kezeli.

## Felhasználói folyamat

1. Az `ADMIN` vagy `MANAGER` megnyitja a készletoldalt, és az aktuális vállalat adataiból betöltött egyenlegeket látja.
2. Az egyenlegnézet termék SKU/neve szerinti szöveges keresést, termék- és raktárszűrőt kínál. Az eredmények laponként jelennek meg; a frontend API felé továbbítja az oldalszámot és az oldalméretet.
3. A mozgástörténeti nézet termék, raktár, kezdő dátum és záró dátum szerint szűrhető. A sor a mennyiségi változást, mozgástípust és – ha van – a forrásbizonylat hivatkozását mutatja.
4. Mindkét nézet jelzi a betöltési, üres és hibás állapotot. A táblázat hiba esetén újrapróbálható. A kód oldalméretei 10, 25, 50 és 100; a backend alapértelmezése 25, a maximum szintén 100.

## Működés részletesen

A `GET /api/v1/stocks/balances` és `GET /api/v1/stocks/movements` végpontokat a backend `@AdminOrManager` osztályszintű annotációja védi. A facade minden lekérdezéshez az aktuális vállalat azonosítóját adja át.

Az egyenleglekérdezés a vállalat minden nem törölt és `ACTIVE` termékét az `ACTIVE` raktárakkal párosítja. A meglévő `stock_balances` sor bal oldali kapcsolattal társul a párokhoz; hiányzó rekordnál az API nulla mennyiséget ad vissza. Ezért az oldal a nullás egyenlegeket is tartalmazhatja, és az archivált raktárakat nem sorolja fel az aktuális egyenlegnézetben. A kérés oldalszáma nulláról indul; az alapértelmezett oldalméret 25, a maximum 100. A szöveges keresés a termék SKU-jára és nevére illeszkedik.

A készletmozgás-lekérdezés a termék- és raktárvállalatot is az aktuális cégazonosítóhoz köti. A dátumszűrő alsó határa befoglaló, a záró dátum pedig a következő nap kezdetéig tart, így a felhasználó által megadott záró nap teljes egészében beleesik a lekérdezésbe. A jelenlegi repository a dátumszűréshez, rendezéshez és válasz `date` mezőjéhez a mozgás `createdAt` mezőjét használja. A `StockMovement` entitás külön `effectiveAt` időpontot is tárol, de a készletmozgás-lista nem ezt használja dátumszűrésre.

Az API az elsődleges egység mennyiségét a másodlagos egység konfigurálásától függően alakítja. Ha van másodlagos egység, a facade a tárolt mennyiséget az `secondaryUnitsPerMainUnit` faktorral osztja, nyolc tizedesjegyre, `HALF_UP` kerekítéssel adja vissza főegységben, és külön visszaadja a másodlagos mennyiséget is.

A termékhez beállítható opcionális minimális készletmennyiség a termék fő mértékegységében. Ez nem változtatja meg a könyvelési szabályokat; az irányítópult az elérhető egyenlegadatokból képez alacsonykészlet-jelzést. A jelzés lekérdezési korlátait és azt, hogy nem teljes vállalati összesítés, az [irányítópult leírása](iranyitopult-jelentesek-es-ertekesites.md) rögzíti.

## Bemenetek és kimenetek

- Egyenlegszűrők: `page`, `size`, `search`, `productId`, `warehouseId`.
- Mozgásszűrők: `page`, `size`, `productId`, `warehouseId`, `startDate`, `endDate`; a kezdő dátum nem lehet a záró dátum után.
- Sikeres kimenet: lapozott készletegyenleg- vagy mozgássorok termék-, raktár-, egység- és forrásbizonylat-adatokkal.
- Hibák és elutasítások: hibás lapozási/szűrési érték, jogosulatlan szerepkör, érvénytelen dátumtartomány, vállalati hatókörön kívüli termék vagy raktár esetén üres vagy szűrt lekérdezési eredmény.

## Jogosultság és hitelesítés

A készlet-végpontokat kizárólag `ADMIN` és `MANAGER` használhatja. A szerveroldali ellenőrzést a `StockController` osztályszintű `@AdminOrManager` annotációja végzi. A facade az aktuális vállalatot továbbadja a lekérdezéseknek; az egyenleg és mozgás repository-lekérdezések a termék/raktár vállalati azonosítóját is ellenőrzik.

## Adatok és invariánsok

- A `StockBalance` egy termék és raktár aktuális aggregált mennyiségét tárolja; az adatbázismodell egyedi `warehouse_id`–`product_id` párt ír elő.
- A `StockMovement` előjeles mennyiségváltozást, raktárt, terméket, mozgástípust, létrehozási és hatályos időpontot, valamint opcionális dokumentumot és dokumentumsort kapcsol össze.
- A készletmozgás-olvasó API a `createdAt` mező szerint szűr és rendez, nem az `effectiveAt` szerint. A leltár-egyeztetés kódútja külön használhatja a hatályos időt; az itt leírt felület nem mutatja meg mindkét időpontot.
- A készletkönyvelő service az archivált raktárba történő könyvelést elutasítja, a negatív egyenleget pedig hibával blokkolja. A készletoldali controller csak GET útvonalakat tesz közzé.
- Az egyenleglista nullás értékeket is visszaad az aktív termék–aktív raktár párokhoz, míg a mozgástörténet raktárstátusz szerinti szűrés nélkül a korábbi mozgásokat is lekérheti.
- A Jira `IM-57`/`IM-58` jövőbeni bejövő/kimenő mennyiségi előrejelzést ír le nyitott bizonylatok alapján; ilyen adat a jelenlegi olvasó API-k válaszában nem szerepel.
- A backend új belső `findEffectiveStockThrough` lekérdezése a megadott időpontig hatályos mozgásokból képez készletpillanatképet; ezt a leltáregyeztetési folyamat használja. Ez nem változtatja meg a készletoldal mozgáslistájának `createdAt` alapú dátumszűrését.

## Kapcsolódó funkciók

- [Raktárak kezelése](raktarak-kezelese.md) — a raktárak vállalati hatóköre, állapota és típusa meghatározza az egyenleglista elemeit és a könyvelési szabályokat.
- Bizonylatok és raktári műveletek — a készletmozgások a könyvelt beérkeztetés, kiadás, átadás, visszáru és korrekció történetéhez kapcsolódnak; részletes leírás későbbi lépés.
- [Terméktörzs és katalógusbeállítások](termektorzs-es-katalogusbeallitasok.md) — a termék státusza, minimális készletszintje és egységkonverziója kapcsolódik a készletnézethez.

## Kódhelyek

| Réteg | Fájl és szimbólum | Szerep |
|---|---|---|
| Frontend oldal | `frontend/src/app/[locale]/(protected)/stocks/page.tsx`, `features/stocks/screens/StocksScreen.tsx` | Készlet- és mozgásnézet. |
| Frontend táblák/szűrők | `frontend/src/features/stocks/components/StockBalancesTable.tsx`, `StockMovementsTable.tsx`, `StockFilters.tsx` | Lapozott táblázatok, termék-/raktár-/dátumszűrők. |
| Frontend API | `frontend/src/features/stocks/services/StockService.ts`, `queries/stockQueries.ts` | Két olvasó lekérdezés és cache-viselkedés. |
| Backend HTTP | `backend/.../features/stock/StockController.java` | GET végpontok és `ADMIN`/`MANAGER` hozzáférés. |
| Backend lekérdezés | `backend/.../features/stock/facade/impl/StockFacadeImpl.java`, `stock_balance/service/impl/StockBalanceServiceImpl.java`, `stock_movement/service/impl/StockMovementServiceImpl.java` | Vállalat szerinti scope, lapozás, leképezés és egységkonverzió. |
| Adatlekérdezés | `backend/.../features/stock_balance/repository/StockBalanceRepository.java`, `stock_movement/repository/StockMovementRepository.java` | Készlet- és mozgássorok vállalati, termék-, raktár- és dátumszűrése. |
| Adatmodell | `backend/.../features/stock_balance/StockBalance.java`, `stock_movement/StockMovement.java` | Aktuális aggregátum és előjeles mozgásrekord. |
| Könyvelési korlátok | `backend/.../features/stock_movement/service/impl/StockMovementServiceImpl.java`, `postMovement`, `validateWarehousePosting` | Aktív raktár és nem negatív egyenleg ellenőrzése a könyvelési útban. |

## Ellenőrzési bizonyíték

- Repository / ág / commit: frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b`; backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`.
- Munkafa: a frontend és backend munkafája tiszta volt. A backend-változás új, hatályos idő szerinti készletpillanatkép-lekérdezést ad a leltáregyeztetéshez; a termék minimális készletküszöbe a termékadat API-ján szerepel.
- Jira: az [IM-55](https://szaboroland1213.atlassian.net/browse/IM-55) és [IM-56](https://szaboroland1213.atlassian.net/browse/IM-56) az alap olvasási nézetet tervezi. A bejövő/kimenő előrejelzés [IM-57](https://szaboroland1213.atlassian.net/browse/IM-57) és [IM-58](https://szaboroland1213.atlassian.net/browse/IM-58) feladata a 2026-11-07-i korábbi lekérdezéskor `To Do` állapotú volt; a jelenlegi Jira-státuszt nem ellenőriztem.
- Futtatás: nem történt. A jelenlegi API- vagy UI-működés futtatási eredménye nincs rögzítve.
- Korlát: statikus kódáttekintés; az API válaszok, dátumhatárok, lapozás és egységkerekítés nem kerültek futtatással összevetésre.

## Nyitott kérdések és hiányok

- [ELLENŐRIZENDŐ: a mozgástörténet dátumszűrője a rögzítés (`createdAt`) vagy a mozgás hatályos (`effectiveAt`) idejére vonatkozzon-e; a jelenlegi API a `createdAt` értéket szűri és `date` mezőként adja vissza.]
- [ELLENŐRIZENDŐ: a fő- és másodlagos mennyiségek kerekítése megfelel-e a termékek tényleges egységváltási szabályának; futtatási adat nincs.]
- [ELLENŐRIZENDŐ: az IM-57/IM-58 szerinti bejövő/kimenő készlet-előrejelzés aktuális követelménye és státusza; az API-kódban ilyen előrejelzési adatot nem találtam, a Jira utolsó ismert állapota 2026-11-07-i.]
- [FUTTATÁS SZÜKSÉGES: szerepkör-, cégizolációs, lapozási, dátumhatár- és egységkonverziós esetek teszteredménye.]

## Dolgozati felhasználás

A készletegyenleg és a mozgásnapló olvasási API-k a megvalósítási eredmények között mutathatók be. A cég szerinti lekérdezés, a szerepkörhatár, az oldalméretek és az egységátváltás vizsgálata módszertan; futtatás után a tényleges sorok és teszteredmények külön eredményként közölhetők. Az `effectiveAt` és `createdAt` eltérést a megvitatásban kell tisztázni, a tervezett bejövő/kimenő mennyiségeket pedig nem szabad jelenlegi funkcióként leírni.
