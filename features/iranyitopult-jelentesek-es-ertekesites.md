# Irányítópult, jelentések és értékesítés

## Irányítópult

A `develop` frontendben az irányítópult működő kliensoldali áttekintő oldalt jelenít meg. A képernyő négy meglévő API-ból, párhuzamos kérésekkel tölti be az adatokat: aktív terméklista, készletegyenlegek, készletmozgások és vevői számlák. A backendben külön dashboard-összesítő végpontot vagy dashboard-domént nem találtam.

A dátumtartomány a kliens aktuális napját is beleszámítva 30 naptári nap. A képernyő mutatja az aktív termékek API által visszaadott teljes darabszámát, a lekért készletek alapján számolt alacsonykészletű termékek számát, a tartományba eső vevői számlákat és készletmozgásokat. Külön elemek jelenítik meg a számlák napi darabszámát, a nem visszavont számlák bruttó összegét pénznemenként, a pozitív és nem pozitív készletváltozások darabszámát, az alacsonykészlet-listát és a legutóbbi mozgásokat.

Az alacsonykészlet-jelzés termékenként összeadja a kapott egyenlegsorok mennyiségét, majd `quantity <= minimumStockQuantity` feltétellel hasonlítja össze a fő mértékegységben tárolt termékküszöböt. A lista mennyiség szerint növekvő, legfeljebb hat terméket mutat. A mozgáslista a lekért oldal első hat sorát mutatja.

## Az irányítópult adatkorlátai

A kliens minden lekérésnél legfeljebb 100 sort kér. Az aktív termékek kártyája a lapozott termék-válasz `totalElements` mezőjét használja, de a terméktörzs további adatai, az egyenlegek, a mozgások és a számlák csak az első, legfeljebb száz elemű oldalról származnak. Ezért az alacsonykészlet-lista, a mozgásmutató és a számladiagram nem teljes vállalati aggregátum, ha az API ennél több rekordot tartalmaz.

A számladiagram a kliensoldalon a beérkezett számlák dátumából képez napi darabszámot; ez a darabszám a `CANCELLED` állapotú számlákat is tartalmazza. A pénznemenkénti bruttó összegből a kód kihagyja a visszavont vagy összeg nélküli számlákat. Az alkalmazásnak ezen az úton nincs backend-oldali aggregációja, szerveroldali csoportosítása vagy lapozott eredmények teljes bejárása. Az irányítópult így tájékoztató, korlátozott adatmintából képzett nézetként írható le.

## Jelentések és értékesítés

A frontend `develop` `8b1eb3658165a097364d02475249644134b5fa1b` commitja eltávolította a külön `reports` és `sales` útvonalakat, képernyőkomponenseket és oldalsáv-menüpontokat. Ezen a verzión a jelentések és az értékesítés nem érhető el önálló alkalmazásoldalként. Külön backend report- vagy sales-domént nem találtam. Az irányítópult számlaadatokból számolt vizualizációi nem jelentenek önálló riport- vagy értékesítési munkafolyamatot.

## Kódhelyek

| Terület | Kódhelyek |
|---|---|
| Irányítópult-oldal | Frontend `src/features/dashboard/screens/DashboardScreen.tsx` |
| Adatlekérés | `dashboard/services/DashboardService.ts`, `dashboard/queries/dashboardQueries.ts` |
| Számítások | `dashboard/helpers/dashboardData.ts`, `components/DashboardMetricCards.tsx`, `DashboardCharts.tsx`, `DashboardInventoryPanels.tsx` |
| Forrás API-k | Frontend `ProductService`, `StockService`, `DocumentService`; backend `product`, `stock`, `stock_balance`, `stock_movement`, `document` |
| Eltávolított útvonalak | `src/app/[locale]/(protected)/reports/page.tsx`, `sales/page.tsx` és a kapcsolódó képernyőmodulok az előző verzióban voltak, a vizsgált commitban törölve. |

## Ellenőrzési bizonyíték és korlátok

Statikus forráskód-áttekintés történt a frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b` verzióján; a backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e` kódterületeit külön dashboard-/report-/sales-végpont keresésére néztem át. A frontend irányítópult-kódját, a forrás API-k hívásparamétereit és a számítási segédfüggvényeket olvastam. Tesztet, alkalmazást vagy böngészőt nem futtattam; ezért nincs futtatási, teljesítmény- vagy használhatósági eredmény.

**Vizsgált állapot:** a leírás a rögzített `develop` commitokra vonatkozik. A Jira korábbi képernyőtervei nem használhatók a jelenlegi kód állapotának bizonyítékaként; friss Jira-lekérdezés nem történt.
