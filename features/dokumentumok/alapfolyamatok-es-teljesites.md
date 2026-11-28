# Dokumentum-alapfolyamatok és rendelésteljesítés

## A funkció röviden

A dokumentumkezelés vállalathoz rendelt beszerzési, értékesítési és raktári bizonylatokat kezel. A rendelés rögzíti a szándékolt mennyiséget; a fizikai készletet külön átvételi vagy kiszállítási bizonylat módosítja. A rendeléshez kapcsolt teljesítések részleges mennyiségeket és fennmaradó munkát is nyilvántartanak.

## Részletes működés

### Dokumentumsor és adatlap

A `GET /api/v1/documents` végpont dokumentumokat lapoz, a lapméretet 1 és 100 közé korlátozza, alapértéke 20. A lista vállalati hatókörben, legutóbbi módosítás szerint rendezett. A név nélküli `view` szűrő a felhasználó által megtekinthető sorokat határozza meg; a keresés dokumentumszám és partnernév pillanatfelvételében keres. A válasz az aktuális felhasználó számára elérhető nézetek elemszámát is tartalmazza. A `GET /api/v1/documents/{id}` ugyanebből a vállalati kontextusból olvas.

A dokumentumon az üzleti típus, állapot, vállalat, partner, pénznem, dátum, sorok, megjegyzések, kapcsolatok és verzióadatok szerepelnek. A rendeléshez tartozó termék-, mértékegység-, partner- és raktáradatokat a piszkozat mentésekor ellenőrzi a backend. A partner és egyes megnevezések pillanatfelvételeként is tárolódnak, ezért későbbi törzsadat-módosítás nem írja át automatikusan a korábban rögzített dokumentum megjelenített nevét.

### Piszkozat létrehozása és módosítása

Az általános `POST /api/v1/documents/drafts` és `PUT /api/v1/documents/{id}/draft` útvonal a `PURCHASE_ORDER`, `SALES_ORDER`, `GOODS_RECEIPT` és `DELIVERY_NOTE` típusú piszkozatokra használható. A piszkozat alapállapota `DRAFT`. A dátum megadása nélkül a létrehozás a jelenlegi dátumot veszi fel; a vállalat alapértelmezett pénzneme használható, és a forráskódban megadott szabály szerint másik pénznemre váltás `ADMIN` szerepkörhöz kötött.

A terméksorok a vállalathoz tartozó terméket és elérhető egységet hivatkozzák. A sor a mentéskor rögzíti a termék nevét/cikkszámát, egységét, mennyiségét, árát és a használt pénznemhez tartozó árfolyamot. A külső pénznemben megadott egységár dokumentumpénznemre kerül átszámításra; az átváltási adatok dokumentumszinten és soronkénti forrásértékként megmaradnak.

Frissítés kizárólag `DRAFT` állapotú, még teljesítési forrással nem rendelkező dokumentumon végezhető. A mentés ellenőrzi az elvárt dokumentumverziót (`If-Match`), a felhasználó dokumentumkezelési jogosultságát és a hivatkozott vállalati adatok érvényességét. A frissítés a teljes sorlistát a kéréssel helyettesíti, és `EDITED` eseményt rögzít.

### Rendelés visszaigazolása és fizikai teljesítés

A `POST /api/v1/documents/{id}/confirm` a piszkozat vagy elküldött beszerzési/értékesítési rendelést visszaigazolja, ha legalább egy pozitív mennyiségű sort tartalmaz. A folyamat dokumentumszámot oszt ki, státuszt állít és `CONFIRMED` eseményt jegyez fel. Ebben a műveletben készletmozgás nem keletkezik.

Átvételi vagy kiszállítási bizonylat rendelés teljesítésére a `/fulfillments/drafts` végponton hozható létre. Az egyes bizonylatsorok forrásrendelési sorhoz rendelhetők; a backend a már teljesített mennyiséget és a lezárt maradékot figyelembe veszi, és nem enged a fennmaradó mennyiségnél többet hozzárendelni. A teljesítés előnézeti végpontja soronkénti érvényességi és készletellenőrzést ad vissza.

A `/api/v1/documents/{id}/post` végpont `Idempotency-Key` és `If-Match` fejlécet vár. A szerver zárolja a dokumentumot, ellenőrzi az állapotot, a sorokat, a forráshoz rendelt mennyiségeket és a készlet-előnézetet, majd a készletkönyvelést és a dokumentumállapot-változást tranzakcióban végzi. Ismételt idempotenciakulcs esetén a korábban létrejött könyvelést keresi vissza. Sikeres részleges teljesítés után a forrásrendelés `PARTIALLY_COMPLETED`, teljes mennyiség vagy lezárt maradék esetén `COMPLETED` állapotba kerülhet.

Készlethiány esetén a könyvelési kód a sorokhoz kapcsolt hibaadatokkal tér vissza; a felületen megjelenő teljes hibaüzenetet futtatással nem ellenőriztem. Az eredményes könyvelés készletmozgást és dokumentum-tevékenységet is létrehoz.

### Fennmaradó mennyiség lezárása

A `POST /api/v1/documents/{id}/close-remaining` végpont visszaigazolt vagy részben teljesített beszerzési/értékesítési rendelésen használható. A kérés kötelező, nem üres indokot tartalmaz. A backend soronként kiszámolja a rendelt, már teljesített és korábban lezárt mennyiségek különbségét, a fennmaradó értéket lezártként rögzíti, és `REMAINDER_CLOSED` eseményt ad a dokumentumhoz. Ez a művelet nem törli és nem fordítja vissza a már könyvelt teljesítést.

## Jogosultság és ütközéskezelés

A dokumentumok vállalati szinten olvashatók és kezelhetők. `ADMIN` és `MANAGER` szerepkör létrehozhat dokumentumotípusokat; `SALES` csak értékesítési rendelés, kiszállítási bizonylat és vevői számla létrehozására jogosult a hozzáférési szolgáltatás szabálya szerint. A felhasználó saját dokumentumát kezelheti, míg az `ADMIN` és `MANAGER` szerepkörű felhasználónak általános dokumentumkezelési joga van. A közvetlen kiszállítás `SALES` szerepkörrel is engedett; közvetlen áruátvétel csak `ADMIN` vagy `MANAGER` számára.

A dokumentum entitás verziómezőt használ. A módosító és könyvelő műveletek elvárt verziót ellenőriznek; a könyvelési út idempotenciakulccsal is védett. A kód útvonala zárolja a dokumentumot és egyetlen tranzakcióban menti az összetartozó változásokat. Ez a kódolvasásból levont megvalósítási tény; nem bizonyítja, hogy az összes versenyhelyzetet futtatással tesztelték.

## Adatok és invariánsok

- A rendelés-visszaigazolás és a fizikai teljesítés külön művelet.
- A bizonylatok és sorok vállalati hatókörben ellenőrzik hivatkozásaikat.
- A rendelési sor teljesítési mennyiségét a hozzárendelések, a lezárt mennyiséget külön mező követi.
- A rendelésnél teljesítési forrással rendelkező piszkozat nem szerkeszthető tovább.
- A sorokhoz termék- és egységpillanatkép tartozik; a partner és raktár releváns adatai is pillanatfelvételként tárolódnak.
- Az `If-Match` elvárt verziót, az `Idempotency-Key` egyedi könyvelési műveletet azonosít.

## Kapcsolódó fejezetek

- A raktári átadás, visszáru, leltár és javítás külön dokumentumként készül; a részletes kódellenőrzés még hátravan.
- [Fájlok, PDF-ek és eseménytörténet](fajlok-pdf-es-esemenytortenet.md): bizonylathoz kapcsolt fájlok és napló.
- A kereskedelmi bizonylatok és egyeztetés külön dokumentumként készül; a kapcsolódó Jira-alfeladatok egy része még `To Do` állapotú.
- [Készletlekérdezés és mozgástörténet](../keszletek-es-mozgastortenet.md): könyvelt készletváltozások megjelenítése.

## Ellenőrzési bizonyíték és korlátok

A frontend dokumentumlista, piszkozat-szerkesztő és teljesítési felület, valamint a backend dokumentumvezérlő, hozzáférési szolgáltatás, piszkozat- és teljesítési munkafolyamat, dokumentumentitás és listaolvasás kódútjának statikus áttekintése történt meg. Tesztet, API-kérést vagy böngészős folyamatot nem futtattam.

Jira `IM-59` szerint az alapfolyamat része a beszerzési/értékesítési rendelés, részleges átvétel/kiszállítás, maradék lezárása, idempotens könyvelés és adatpillanatképek. A jegy szövege még azt állítja, hogy nincs dokumentum API vagy felületi munkafolyamat, miközben a vizsgált kódban a `DocumentController` és a frontend `documents` funkció létezik. Ezt dokumentációs eltérésként rögzítem; a Jira leírásának módosítása külön szerzői döntés.

### Kódhelyek

| Terület | Fő kódhelyek |
|---|---|
| Backend útvonalak | `features/document/DocumentController`, `DocumentWorkflowFacadeImpl`, `Document` |
| Piszkozat és hozzáférés | `features/document/facade/workflow/DocumentDraftWorkflowService`, `DocumentWorkflowAccessService`, `DocumentWorkflowWriterService` |
| Rendelés és teljesítés | `DocumentFulfillmentWorkflowService`, `DocumentPostingServiceImpl`, `DocumentLineAllocationServiceImpl`, `DocumentRelationServiceImpl` |
| Frontend | `features/documents/screens/DocumentsScreen`, `DocumentQueue`, `DocumentDraftEditor`, `CreateDocumentDialog`, `FulfillmentDialog`, `DocumentService`, `documentQueries` |
| Jira-terv | `IM-59`–`IM-61`, `IM-68`–`IM-69` |

**Vizsgált verzió:** backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; frontend `feature/IM-63` @ `d237b0476ba8fbe149926dd1a85dfdacaf4cb8b0`. A backend munkafájában dokumentum-lokalizációs és tesztmódosítások voltak; az áttekintett munkafolyamat-osztályok nem szerepeltek a státuszkimenet módosított fájljai között. A frontend státuszkimenet nem adott módosított fájllistát.
