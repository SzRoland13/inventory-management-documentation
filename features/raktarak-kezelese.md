# Raktárak kezelése

## Rövid leírás

A raktárkezelés a bejelentkezett vállalathoz tartozó raktárak listázását, létrehozását, módosítását, archiválását és visszaállítását végzi. A raktárak fizikai vagy logikai készlethelyek; a készletmozgás és a bizonylatok raktárhivatkozásaihoz kapcsolódnak. A lekérdezés a történeti használat miatt az archivált raktárakat is megjeleníti.

## Felhasználói folyamat

1. A felhasználó megnyitja a raktárak oldalát. A frontend lekéri a bejelentkezett vállalat raktárait, majd név szerint rendezi és táblázatban mutatja a nevet, kódot, típust, címet és állapotot.
2. Az oldal kliensoldalon név, kód, típus és cím szerint kereshető, az állapot pedig `ACTIVE`, `ARCHIVED` vagy összes raktár értékre szűrhető.
3. `ADMIN` szerepkörű felhasználó új raktárat hozhat létre vagy módosíthatja a kijelölt raktár adatait. A raktár neve, kódja, típusa és opcionális címe szerkeszthető. A cím országkódját, telefonszámát és emailcímét a backend formátum szerint is validálja.
4. A kijelölt aktív raktár archiválása előtt a backend ellenőrzi, hogy nincs-e nem nulla vagy null mennyiségű készletegyenleg-sora. Pozitív, negatív vagy null mennyiségű adatként jelölt egyenleg megakadályozza az archiválást; a pontos nulla sorok megmaradhatnak.
5. Archivált raktár visszaállítható `ACTIVE` állapotba. Az archiválás és visszaállítás után a frontend frissíti a raktárlistát.

## Működés részletesen

A `GET /api/v1/warehouses` a `CurrentCompanyProvider` által meghatározott vállalat azonosítójával listáz. A létrehozás és módosítás `ADMIN` szerepkört igényel; az új raktár `ACTIVE` állapottal jön létre, a nevet a backend levágja, a kódot levágja és nagybetűsíti. Név és kód vállalaton belül egyedi; ezt a service ellenőrzi, az adatbázismodell pedig `(company_id, name)` és `(company_id, code)` összetett egyediségi korlátot tartalmaz.

A módosítás és archiválás a vállalathoz tartozó raktárt zárolt lekérdezéssel tölti be. A `TRANSIT` típusra vagy típusból történő váltás nem engedélyezett, ha a raktár egyenlege nem nulla. Archiváláskor a service elutasítja a már archivált raktárat. A visszaállítás csak `ARCHIVED` állapotból történhet.

A raktártípusok a kódban `STANDARD`, `VIRTUAL`, `TRANSIT` és `QUARANTINE`; az állapotok `ACTIVE` és `ARCHIVED`. A karanténraktárat a raktárszolgáltatás szükség esetén automatikusan létre tudja hozni. Ha már létezik `QUARANTINE` típusú archivált raktár, az `ensureQuarantineWarehouse` aktiválja; új raktárnál a szolgáltatás alapértelmezett nevet és kódot ad, ütközéskor a vállalat azonosítóját használja kiegészítésként. A felhasználói űrlap országválasztót ad; a backend kétbetűs országkódot, E.164 formátumú telefonszámot és emailformátumot kér a megadott mezőkhöz.

A készletmozgás-rögzítő service elutasítja az archivált raktárba történő könyvelést. A raktárlista minden státuszt visszaad, a készletegyenleg-lista viszont csak aktív raktárakhoz készít sorokat. A mozgástörténeti lekérdezés nem szűr státusz szerint, ezért az archivált raktárhoz tartozó korábbi mozgások is lekérdezhetők.

## Bemenetek és kimenetek

- Bemenetek: raktárnév, kód, típus, opcionális cím; módosításnál raktárazonosító; archiválásnál vagy visszaállításnál raktárazonosító.
- Sikeres kimenet: létrehozott vagy módosított `WarehouseResponse`, illetve az aktuális vállalathoz tartozó raktárlista.
- Hibák és elutasítások: azonos vállalaton belüli ismétlődő név/kód, idegen vagy nem létező raktár, már archivált/nem archivált állapotnak nem megfelelő művelet, nem nulla egyenleg miatti archiválási tiltás, készlettel rendelkező `TRANSIT` típusváltás, archivált raktárba történő mozgás.

## Jogosultság és hitelesítés

A listaútvonal minden `ACTIVE` fióknak elérhető; a létrehozás, módosítás, archiválás és visszaállítás a backend `@AdminOnly` annotációja miatt csak `ADMIN` szerepkörrel használható. A frontend szintén csak `ADMIN` szerepkörnél jeleníti meg a kezelési műveleteket, de a szerveroldali ellenőrzés érvényesíti a jogosultságot.

A backend minden raktárlekérdezést és -módosítást az aktuális vállalat azonosítójához köt. Az idegen vállalathoz tartozó azonosító a cég szerinti repository-keresésben nem található meg.

## Adatok és invariánsok

- A raktár vállalathoz tartozik, opcionális egy-az-egyhez címkapcsolattal, típussal és archivált/aktív állapottal.
- Név és kód vállalaton belül egyedi. A kód tárolás előtt nagybetűsödik; a név kis- és nagybetűit a szolgáltatás nem normalizálja.
- Nulla készlet esetén az archiválás megengedett akkor is, ha nulla mennyiségű egyenlegsor megmarad. Null mennyiséget tartalmazó adatbázis-sor az archiváláskor blokkoló feltétel.
- A kódban megjelenő `QUARANTINE` típus a régebbi warehouse Jira-leírásban nem szerepelt; a jelenlegi implementáció és a későbbi visszáru-folyamat részeként kell kezelni.
- A dokumentumokban tárolt raktárnév-/kódpillanatkép létrehozási és visszaolvasási útja nem része ennek a raktár-adminisztrációs leírásnak; a bizonylat- és PDF-kód külön fejezetben tárgyalható.

## Kapcsolódó funkciók

- [Készletlekérdezés és mozgástörténet](keszletek-es-mozgastortenet.md) — aktív raktárak aktuális egyenlegei, vállalati mozgásnapló.
- Bizonylatok és raktári műveletek — a beérkeztetés, kiadás, átadás, visszáru és leltár raktárakhoz kapcsolódik; részletes dokumentáció későbbi lépés.

## Kódhelyek

| Réteg | Fájl és szimbólum | Szerep |
|---|---|---|
| Frontend oldal | `frontend/src/app/[locale]/(protected)/warehouses/page.tsx`, `features/warehouses/screens/WarehousesScreen.tsx` | Raktárkezelő képernyő. |
| Frontend folyamat | `frontend/src/features/warehouses/components/WarehousesTable.tsx`, `WarehouseFormDialog.tsx` | Táblázat, keresés, állapotszűrés és szerkesztőűrlap. |
| Frontend API | `frontend/src/features/warehouses/services/WarehouseService.ts`, `queries/warehouseQueries.ts`, `schemas/warehouseSchemas.ts` | Lista, létrehozás, módosítás, archiválás és visszaállítás. |
| Backend HTTP | `backend/.../features/warehouse/WarehouseController.java` | REST-végpontok és Admin hozzáférés. |
| Backend folyamat | `backend/.../features/warehouse/facade/impl/WarehouseFacadeImpl.java`, `service/impl/WarehouseServiceImpl.java` | Vállalat-hozzárendelés, zárolás, típusváltás, egyediség és állapotműveletek. |
| Adatok | `backend/.../features/warehouse/Warehouse.java`, `features/warehouse_address/WarehouseAddress.java`, `enumeration/WarehouseType.java`, `enumeration/WarehouseStatus.java` | Raktár- és címadatok, típus és státusz. |
| Készletfüggőség | `backend/.../features/stock_balance/service/impl/StockBalanceServiceImpl.java`, `features/stock_movement/service/impl/StockMovementServiceImpl.java` | Archiválási ellenőrzés és archivált raktárba történő könyvelés tiltása. |

## Ellenőrzési bizonyíték

- Repository / ág / commit: frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b`; backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`.
- Munkafa: a frontend és backend munkafája tiszta volt. A raktárcím DTO országkód-, E.164 telefonszám- és email-formátumellenőrzést tartalmaz; az űrlap országválasztót jelenít meg.
- Jira: az [IM-45](https://szaboroland1213.atlassian.net/browse/IM-45), [IM-46](https://szaboroland1213.atlassian.net/browse/IM-46) és [IM-47](https://szaboroland1213.atlassian.net/browse/IM-47) a raktárkezelés tervezett viselkedését rögzíti; az [IM-62](https://szaboroland1213.atlassian.net/browse/IM-62) későbbi raktári műveletei közé sorolja a karanténraktárat. A jegyek `Testing` állapota nem futtatási bizonyíték.
- Futtatás: nem történt; teszteredményről nem állítok semmit.
- Korlát: statikus kódáttekintés; nem futtattam többvállalatos API-kéréseket vagy archiválási/maradékegyenleg-eseteket.

## Nyitott kérdések és hiányok

- [ELLENŐRIZENDŐ: az archivált raktárak szerkeszthetősége és a warehouse-kód történeti pillanatképe a dokumentumokban; a jelenlegi update metódus nem zárja ki az archivált állapotot.]
- [FUTTATÁS SZÜKSÉGES: az archiválás és készletkönyvelés párhuzamos műveleteinek viselkedése a repository-zárolás mellett.]
- [ELLENŐRIZENDŐ: az automatikusan létrehozott `QUARANTINE` raktár megnevezésének és vállalatonkénti egyediségének kívánt szabálya; a jelenlegi kód azonosítóval egészíti ki az ütköző nevet/kódot.]

## Dolgozati felhasználás

A raktárak létrehozási, módosítási és archiválási szabályai az eredmények fejezetben írhatók le. Az archiválás egyenlegfeltételének és a vállalati hatókörnek a tervezett vizsgálata módszer; a ténylegesen futtatott esetek teszteredmények; a történeti kódpillanatkép és a karanténraktár automatikus létrehozásának értelmezése a megvitatás része.
