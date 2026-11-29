# Raktári dokumentumműveletek

## A funkció röviden

A dokumentumfolyamatok a raktárközi átadást, a tranzitban lévő mennyiség rendezését, a fizikai visszárut, a karantén feloldását, a készletleltárt és a már könyvelt művelet korrekcióját kezelik. A műveletek kapcsolódó dokumentumokat és készletmozgásokat hoznak létre, így a korábbi bizonylat nem törlődik a készlet történetéből.

## Raktárközi átadás és tranzit

Az `POST /api/v1/documents/transfers/drafts` átadási piszkozatot készít. A forrás- és célraktár, valamint az opcionális tranzitraktár ugyanahhoz a vállalathoz tartozó, aktív raktár. A forrás és cél nem lehet azonos; a tranzitraktárnak `TRANSIT` típusúnak kell lennie. A terméksorok pozitív mennyiséget és a termékhez érvényes egységet várnak. Ezt a műveletet `ADMIN` vagy `MANAGER` szerepkör végezheti.

A `POST /transfers/{id}/dispatch` a forrásraktárból kivonja a kiküldött mennyiséget, és beteszi a tranzitraktárba. Ha nincs külön tranzitraktár kiválasztva, a célraktár a köztes könyvelési hely. A `POST /transfers/{id}/receipt` a beérkezett mennyiséget kiveszi a tranzitból és a célraktárba könyveli. A részleges szállítás után a bizonylatsoron a teljesített és a tranzitban maradó mennyiséget külön követi a rendszer.

A preview ellenőrzi, hogy a feladni kért mennyiség nem haladja-e meg a még feladható és forrásraktáron rendelkezésre álló mennyiséget. Átvétel és tranzitfeloldás esetén a kért mennyiség nem lehet nagyobb a tranzitban nyilvántartottnál. A végrehajtó végpontok idempotenciakulcsot és elvárt verziót ellenőriznek, és az átadási gyökérdokumentumhoz kapcsolt teljesítési bizonylatot hoznak létre.

A `POST /transfers/{id}/resolve` indoklással rendezi a fennmaradó tranzitmennyiséget. A `REVERSAL` visszairányítja a forráshoz, a `DAMAGE` a karanténraktárba vezeti, a veszteség művelet pedig a tranzitmennyiséget kivezeti. A feladás, átvétel és feloldás eseményei külön bizonylatban és készletmozgásban maradnak meg.

## Fizikai visszáru és csere

A `POST /api/v1/documents/returns` visszárut hoz létre egy forrásbizonylatból. A `CUSTOMER_RETURN` irány eredeti `DELIVERY_NOTE`-ot, a `SUPPLIER_RETURN` irány eredeti `GOODS_RECEIPT`-et vár. A művelet `ADMIN` vagy `MANAGER` szerepkört, kötelező indoklást és idempotenciakulcsot igényel; a visszáru sorai az eredeti dokumentumsorhoz kapcsolódnak, és a backend a korábban visszáruzott mennyiséget is figyelembe veszi.

A tétel rendeltetése `RESTOCK`, `QUARANTINE`, `DAMAGED` vagy `SUPPLIER_RETURN` lehet. A `QUARANTINE` és `DAMAGED` tételek a vállalati `QUARANTINE` raktárba kerülnek. Szállítói visszaküldésnél a raktármozgás kimenő; ügyfél-visszáru többi rendeltetése bejövő mozgást hoz létre. A raktár az eredeti bizonylat megfelelő raktára, vagy a kérésben kiválasztott, vállalaton belüli raktár lehet.

A `POST /api/v1/documents/{id}/quarantine-release` a visszáru karantén- vagy sérült állapotú sorának egy részét vezetheti át egy célraktárba. A karantén- és tranzitraktár nem választható célként. A művelet páros kimenő és bejövő készletmozgást, új `STOCK_ADJUSTMENT` dokumentumot és a visszáruhoz kapcsolódó kapcsolatot rögzít.

A `POST /returns/replacement-deliveries` a visszáruhoz és az eredeti kiszállításhoz is kapcsolt csere-kiszállítási bizonylatot hoz létre. A kód `nonBillable` jelzővel látja el, és készletkimenő mozgást rögzít. Ez külön művelet a fizikai visszárutól; a számlázhatósági szabály teljes körű ellenőrzése a kereskedelmi bizonylat-fejezetben szerepel majd.

## Készletleltár és egyeztetés

A `STOCK_COUNT` piszkozat raktárhoz és `countedAt` időponthoz kapcsolódik. A leltárba termékek külön kérésben vehetők fel; a backend a megadott időpontig hatályos készletmozgások alapján rögzíti az elvárt mennyiséget, a felvett sorok számlált mennyisége kezdetben nulla. A termékazonosító nem ismétlődhet, a terméknek aktívnak és az aktuális vállalathoz tartozónak kell lennie. Az egyeztetés a sorok számlált értékéből korrekciós mozgást képez; a könyvelés előtt a dokumentum verzióját is ellenőrzi.

A `POST /api/v1/documents/stock-counts` leltárbizonylatot hoz létre, amelyhez rögzíti a fizikai számlálás időpontját, raktárát, termékeit és megszámolt mennyiségét. A leltár aktív, nem tranzit és nem karantén raktárhoz kötött, és `ADMIN` vagy `MANAGER` szerepkör szükséges.

A `/stock-counts/{id}/reconciliation-preview` újraszámolja a leltár időpontjáig hatályos készletmozgásokat, és külön figyelembe veszi az azután hatályossá vált mozgásokat is. Ezeket a leltárkori mennyiséghez adva állítja elő az aktuális készlethez viszonyított korrekciót. A preview számítási verziót ad vissza; a könyvelésnél (`/stock-counts/{id}/post`) a backend újraszámolja az előnézetet, összeveti a verziót, ellenőrzi a felhasználói jóváhagyást (`confirmed`), a dokumentumverziót és az idempotenciakulcsot. A különbséghez leltári indok adható, a nem nulla eltérésekből `STOCK_ADJUSTMENT` bizonylat és növelő vagy csökkentő készletmozgás keletkezik.

## Könyvelt bizonylat korrekciója

A `POST /api/v1/documents/{id}/corrections` korrekciós bizonylatot készít teljesített forrásdokumentumhoz. A preview az érintett készletsorokat és rendelési teljesítéseket ellenőrzi. A könyvelés kötelező indoklást, idempotenciakulcsot és a forrás aktuális verzióját várja; `ADMIN` vagy `MANAGER` hajthatja végre.

A kód a korábbi mozgásokat ellenirányú korrekciós mozgásokkal ellensúlyozza, majd az új, helyes mennyiséghez tartozó mozgásokat adja hozzá. A korrekció külön `CORRECTION` dokumentumként kapcsolódik az eredeti bizonylathoz. A kérés soronként korrigált terméket, mennyiséget, egységet és raktárat is megadhat. Korábban lezárt rendelési mennyiségek újranyitásához külön mennyiség és indok adható; a backend ezt a forrásrendelés eseménytörténetében is jelöli.

## Jogosultság és változáskövetés

A raktári műveletek olvasása a dokumentum láthatósági szabályait követi; a létrehozás és könyvelés a munkafolyamaton belül `ADMIN` vagy `MANAGER` szerepkörhöz kötött. A tranzakciós műveletek a vállalati hatókört ellenőrzik, több, már létező bizonylatot és idempotenciakulcsot zárolnak vagy ellenőriznek. A dokumentumkapcsolatok (például `TRANSFER_STEP`, `RETURNS`, `REPLACES`, `CORRECTS`, `FULFILLS`) őrzik a műveletek közötti eredetet.

## Kapcsolódó funkciók

- [Dokumentum-alapfolyamatok és rendelésteljesítés](alapfolyamatok-es-teljesites.md): dokumentumhatókör, verziókezelés, rendelések és teljesítési allokációk.
- [Készletlekérdezés és mozgástörténet](../keszletek-es-mozgastortenet.md): az itt létrejövő mozgások olvasási nézete.
- [Raktárak kezelése](../raktarak-kezelese.md): `TRANSIT` és `QUARANTINE` raktárak szabályai.

## Ellenőrzési bizonyíték és korlátok

A dokumentumvezérlő, raktári művelet-vezérlő útjai, műveletparancs- és preview szolgáltatások, műveleti rekordkezelés és a stock-movement integráció releváns kódrészei statikusan áttekintésre kerültek. A teszteket és a teljes API-folyamatokat nem futtattam; különösen a párhuzamos könyvelés, a leltár későbbi mozgásainak újraalapozása, a visszáru mennyiségi határok és a korrekció utáni pénzügyi hatások nincsenek ebben a munkamenetben futtatással igazolva.

Jira `IM-62` és az `IM-64`–`IM-65`, `IM-72`–`IM-75`, `IM-80`–`IM-81` alfeladatok a lekérdezéskor `Testing` állapotúak voltak. Az elvárásokat a jelenlegi kódtól külön kell kezelni; a `Testing` státusz nem sikeres teszt bizonyítéka.

### Kódhelyek

| Művelet | Fő kódhelyek |
|---|---|
| API-végpontok | `features/document/DocumentController`, `WarehouseOperationCommandService` |
| Preview és közös műveleti szabályok | `WarehouseOperationPreviewService`, `WarehouseTransferPreviewService`, `WarehouseOperationSupportService` |
| Visszáru, korrekció, leltár, karantén és csere | `WarehouseOperationRecordService` |
| Adatkapcsolatok | `Document`, `DocumentLine`, `DocumentRelation`, `DocumentLineAllocation`, `WarehouseOperationRequest` |
| Jira-terv | `IM-62`, `IM-64`, `IM-65`, `IM-72`–`IM-75`, `IM-80`, `IM-81` |

**Vizsgált verzió:** backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`; frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b`. A leltársorok felvételekor használt `findEffectiveStockThrough` kódutat, `StockCountItemsRequest` validációját és a frontend leltáregyeztető felületet ellenőriztem. Statikus kódáttekintés történt, futtatás nélkül.
