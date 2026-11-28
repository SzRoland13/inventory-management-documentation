# Terméktörzs és katalógusbeállítások

## A funkció röviden

A terméktörzs a vállalat termékeinek azonosító és leíró adatait, állapotát, mértékegységeit, árait, kategóriáit, attribútumait és képhivatkozásait kezeli. A kapcsolódó beállítások a márkákat, kategóriákat, attribútum-meghatározásokat és mértékegységeket tartják nyilván. A backend termékeket vállalathoz rendeli, így a terméklista és a termékazonosító alapján végzett lekérdezés az aktuális vállalat adataira korlátozódik.

## Részletes működés

### Terméklista és termékadatlap

A terméklista lapozható és rendezhető. A backend alapértelmezésben 0. oldaltól, oldalanként 25 elemmel, név szerinti növekvő rendezésben válaszol; az oldalméret legfeljebb 100. A keresés a készletnyilvántartási egységazonosító (SKU), a név, az európai cikkszám (EAN), a márkanév és a leírás mezőire terjed ki. Külön szűrő van állapot, márkanév, kategória és elsődleges vagy másodlagos mértékegység szerint. A normál lista az archiválatlan, az archivált lista a `deletedAt` értékkel rendelkező termékeket adja vissza.

A termékadatlap egyetlen terméket mutat meg. A felület részletezi az azonosító adatokat, kategóriákat, árazást, mértékegységeket, méreteket, attribútumokat és képeket; a készlet és a tevékenységtörténet külön kapcsolódó szekcióban jelenik meg. A készlet- és mozgásadatok részletes működését a [készletlekérdezés és mozgástörténet](keszletek-es-mozgastortenet.md) írja le.

### Létrehozás és módosítás

Az `ADMIN` és `MANAGER` szerepkörű felhasználó hozhat létre, módosíthat, archiválhat és állíthat vissza terméket. Létrehozáskor a backend a terméket az aktuális vállalathoz rendeli, alapállapotként `ACTIVE` értéket ad, és vállalaton belül ellenőrzi az SKU egyediségét. Módosításkor ugyanez az egyediség-ellenőrzés fut, kizárva a módosított terméket.

A termékadatok között SKU, EAN, név, leírás, márka, státusz, fő- és opcionális másodlagos mértékegység, átváltási tényező, pénznem, nettó ár, önköltségi ár, áfakulcs, fizikai méretek, kategóriák, attribútumértékek és képreferenciák szerepelhetnek. A fő mértékegység kötelező. Másodlagos egység csak pozitív átváltási tényezővel adható meg, és nem egyezhet a fő egységgel. Ha már van a termékhez készletmozgás, a fő- vagy másodlagos egység nem cserélhető le.

Az új termék a felületen piszkozatként menthető vagy aktívként közzétehető. Az alkalmazásprogramozási felület (API) `ARCHIVED` státuszt nem fogad el a termékadatokban; az archiválás külön végponttal, időbélyeg rögzítésével történik. Visszaállításkor a törlési időbélyeg törlődik. A forrás alapján az archiválás nem törli fizikailag a termék rekordját.

### Kategóriák, attribútumok, márkák és mértékegységek

A kategóriák vállalathoz kötődnek, hierarchikus szülőkapcsolatot, kódot, nevet, leírást és megjelenítési sorrendet tartalmaznak. A sorrendmódosító végpont egy adott szülő teljes testvérkategória-listáját várja; idegen vállalathoz tartozó, hiányzó vagy ismételt azonosítót elutasít. Kategória létrehozását, módosítását, törlését és átrendezését az `ADMIN` szerepkör végzi.

Az attribútum-meghatározások vállalati beállítások. A termékhez tartozó érték csak ugyanazon vállalat meghatározására hivatkozhat. A rögzített értékkészlet opciói az attribútumhoz tartoznak. A beállítási végpontok létrehozása, módosítása és törlése `ADMIN` jogosultságot igényel.

A márkák vállalathoz kötöttek, kereshetők, nevük vállalaton belül kis- és nagybetűtől függetlenül egyedi. Létrehozáskor és módosításkor a név szélső szóközeit a backend eltávolítja. A márkák létrehozása, módosítása és törlése `ADMIN` jogosultsághoz kötött.

A mértékegység-lista a termékek szerkesztéséhez elérhető egységeket adja vissza. A termék fő- és másodlagos egysége lehet rendszer-szintű vagy ugyanahhoz a vállalathoz tartozó; másik vállalat egységét a termék mentésekor a backend elutasítja. A mértékegység-beállítások írása `ADMIN` jogosultságú.

### Képek

A termék rekordja a médiaobjektumok azonosítóira hivatkozik; a képek sorrendjét a médiahasználat `sortOrder` mezője rögzíti. Termékenként legfeljebb tíz, ismétlés nélküli médiaazonosító küldhető. A backend csak támogatott kép-MIME-típusú, pozitív méretű, legfeljebb 5 MiB-os médiaobjektumot fogad el. A képelőnézetek bélyegképeinek előállításához sorba állítható feldolgozás kapcsolódik. A média feltöltési, tárolási és előnézeti út teljes leírása külön funkciódokumentumot igényel.

Frissítésnél a `imageAssetIds` mező elhagyása megőrzi a jelenlegi képeket; megadott lista esetén a backend lecseréli a képreferenciákat a beküldött sorrendre. Üres lista ezért a képek eltávolítására használható.

## Kapcsolódó funkciók

- [Készletlekérdezés és mozgástörténet](keszletek-es-mozgastortenet.md): termékhez tartozó raktári egyenlegek és mozgások.
- [Raktárak kezelése](raktarak-kezelese.md): a termék adatlapján megjelenő raktári készlet raktárdimenziója.
- Médiafeltöltés és bélyegkép-előnézet: a termékképekhez használt közös médiafolyamat; külön dokumentáció még nincs.

## Jogosultság és hitelesítés

A terméklista és az egyedi termék lekérése olvasási művelet. A létrehozási, módosítási, archiválási, visszaállítási és archiváltlistázási végpontokon a backend `ADMIN` vagy `MANAGER` szerepkört követel. A termékhez kapcsolódó márka-, kategória-, attribútum- és mértékegység-beállítások módosító végpontjai `ADMIN` szerepkörhöz kötöttek. A dokumentáció a backend annotációkat és vállalati szűrést rögzíti; a jogosultság futtatásos próbája nem történt meg.

## Adatok és invariánsok

- A termék SKU-ja vállalaton belül egyedi; a backend az SKU elejéről és végéről eltávolítja a szóközöket.
- A termék és kategória-, márka- és attribútum-hozzárendelései az aktuális vállalat kontextusában kezeltek.
- A másodlagos egységhez tartozó átváltási tényező pozitív; mozgástörténettel rendelkező terméknél a mértékegység-pár nem módosítható.
- Az árak és a készletmennyiségek eltérő célú adatok; a termékdokumentum nem állít készlettranzakciót.
- A képek külön médiaobjektumokra mutatnak, és legfeljebb tíz sorrendezett hivatkozás tárolható termékenként.
- A termék üzleti státusza és archiváltsága külön mezőként jelenik meg: a `status` és a `deletedAt` eltérő jelentésű.

## Hiba- és peremesetek

Az SKU-ütközés, az idegen vállalathoz tartozó hivatkozás, az ismételt kategória- vagy attribútumazonosító, a kötelező attribútum hiánya, a típusnak nem megfelelő attribútumérték, a nem támogatott vagy túl nagy kép, illetve az egységek hibás kombinációja érvénytelen adatként utasítható el. Archivált termék normál lekérdezésben nem jelenik meg; ismételt archiválása, nem archivált termék visszaállítása és archivált termék módosítása hibás állapotot jelez.

## Ellenőrzési bizonyíték és korlátok

A backend kódút statikus áttekintése történt meg. A frontend terméklista- és szerkesztőfelületének kapcsolódó részeit is áttekintettem. A repository-ban termék-, kategória-, márka-, egység- és attribútumtesztek találhatók, de ebben a dokumentációs munkában tesztet nem futtattam. A felhasználói felület tényleges viselkedését böngészőben nem ellenőriztem.

Jira a termékoldal feladatcsaládját (`IM-36`–`IM-38`) és a termékképek feladatát (`IM-50`) `Testing` állapotban mutatta a lekérdezéskor. Az `IM-49` a készlet- és tevékenységszekciókat írja le. Az `IM-86` a terméktáblázat bélyegkép-előnézetének feladatát `To Do` állapotban mutatta; ez a Jira-állapot önmagában nem bizonyítja, hogy a kódban nincs hasonló részleges működés.

### Kódhelyek

| Terület | Fő kódhelyek |
|---|---|
| Termék API és üzleti logika | Backend `features/product/ProductController`, `ProductManagementFacadeImpl`, `ProductServiceImpl`, `ProductRepository`, `Product`, `ProductRequest`, `ProductListRequest` |
| Kategóriák | Backend `features/product_category/ProductCategoryController`, `ProductCategoryFacadeImpl`, `ProductCategoryServiceImpl`, `ProductCategoryRepository` |
| Attribútumok | Backend `features/product_attribute_definition/ProductAttributeController`, `ProductAttributeFacadeImpl`, `ProductAttributeDefinitionServiceImpl`; továbbá `product_attribute_option`, `product_attribute_value` |
| Márkák és egységek | Backend `features/brand/BrandController`, `BrandFacadeImpl`; `features/unit/UnitController`, `UnitFacadeImpl` |
| Frontend termékfolyam | Frontend `features/products/services/ProductService`, `queries/productQueries`, `components/ProductsTable`, `components/ProductFormDialog`, `screens/ProductDetailsScreen`, `features/products/schemas/productSchemas` |
| Jira-terv | `IM-36`, `IM-37`, `IM-38`, `IM-49`, `IM-50`, `IM-86` |

**Verziómegjegyzés:** a frontend commitja `07d40bf90140d88df760369994a331bc70893f34` (`feature/IM-63`). A backend olvasott HEAD-je `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058` (`feature/IM-63`), amely eltér a jegyzék korábban rögzített backend-commitjától. A backend munkafa-állapotot a környezeti streamhibák miatt nem tudtam egyértelműen kiolvasni; ezért a kódhelyek commitazonossága ismert, de a nem commitolt termékkód-módosítás hiánya nem igazolt.

