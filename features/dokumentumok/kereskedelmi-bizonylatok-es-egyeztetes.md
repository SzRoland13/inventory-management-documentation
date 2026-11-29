# Kereskedelmi bizonylatok és egyeztetés

## A funkció röviden

A kereskedelmi munkafolyamat a már teljesített áruátvételi vagy kiszállítási bizonylatokhoz szállítói számlát és vevői számlát, végleges számlához pedig pénzügyi jóváírást készít. A számlasorok forrássorokhoz kapcsolódnak, így a számlázható mennyiséget a korábban létrehozott kereskedelmi dokumentumok figyelembevételével ellenőrzi. A pénzügyi bizonylatok nem hoznak létre fizikai készletmozgást.

## Szállítói és vevői számlák

A `POST /api/v1/documents/commercial/drafts` végpont `SUPPLIER_BILL` vagy `CUSTOMER_INVOICE` típusú piszkozatot hoz létre, egy vagy több teljesített forrásbizonylat alapján. Szállítói számla `GOODS_RECEIPT`, vevői számla `DELIVERY_NOTE` forrásból készülhet. A forrásoknak azonos vállalathoz, partnerhez, pénznemhez és fizetési feltétel-pillanatképhez kell tartozniuk, lezártnak kell lenniük, és nem lehetnek nem számlázhatónak jelölve. Azonos forrásazonosítót a kérés nem ismételhet.

A számla sorai az eredeti teljesítési sorokra hivatkoznak, termék- és egységpillanatképet, forrásárfolyamot, nettó egységárat és áfakulcsot örökölnek. Az ár és az áfa módosítható. A backend vállalaton belül összegzi az adott forrássorhoz tartozó már számlázott mennyiségeket, és elutasítja, ha az új számlasorral együtt ezek meghaladnák a forrás teljes mennyiségét.

A `POST /api/v1/documents/commercial/preview` végpont a beküldött piszkozat létrehozása előtt visszaadja a számlázási források elérhető mennyiségi egyenlegeit és a számított összegeket. A preview nem ment dokumentumot. A frontend kereskedelmi szerkesztője ezt használja a sor- és összegellenőrzéshez; a tartós piszkozat létrehozása külön kérés.

Ha a számlasor ára vagy áfakulcsa eltér a forrássorétól, a bizonylat `approvalRequired` értéke igaz, állapota pedig `PENDING`. Eltérés nélkül `NOT_REQUIRED` jelölést kap. A piszkozat módosítása újraszámolja az eltérést, és minden korábbi jóváhagyási adatot töröl. A jóváhagyás vagy elutasítás a dokumentum aktuális verzióját ellenőrzi, `ADMIN` vagy `MANAGER` szerepkört kíván, és kommentet, döntéshozót, valamint időpontot rögzít.

A `POST /api/v1/documents/{id}/commercial/finalize` számlát csak `DRAFT` állapotból véglegesít, elvárt verziót kér, és eltérés esetén jóváhagyást követel. A véglegesítés vállalati dokumentumszámot oszt ki. A szállítói számla `RECEIVED`, a vevői számla `ISSUED` státuszba kerül, és `FINALIZED` eseményt kap. A számlázás nem könyvel újabb készletmozgást.

## Pénzügyi jóváírás

`FINANCIAL_CREDIT` típusú kereskedelmi piszkozat egy végleges szállítói vagy vevői számlához készülhet. Egyetlen forrásdokumentumot fogadhat, és a forrás pénznemét használja. A jóváírás sorai a forrásszámla soraira mutatnak. A backend a már rögzített jóváírások mennyiségét és nettó értékét összeadja, és nem engedi sem a jóváírt mennyiség, sem az összeg forrásszámla fölé növelését. Összeg mező mennyiség nélküli, pozitív értékű jóváírást is reprezentálhat.

A jóváírás véglegesítése a számlához hasonlóan dokumentumszámot rendel, majd `COMPLETED` státuszt ad. A jóváírás pénzügyi kapcsolatot (`FINANCIAL_CREDIT`) hoz létre, készletmozgást nem.

## Forráskorrekció és pénzügyi rendezés

A `CommercialDocumentWorkflowService` a javított teljesítési bizonylat után ellenőrzi, hogy az érintett számla mennyisége vagy összege változott-e. Ha emiatt további pénzügyi rendezés szükséges, a dokumentumon `financialSettlementRequired` jelölést állít be. Az aktív, azonos vállalathoz tartozó `ADMIN` vagy `MANAGER` felhasználó a `/commercial/settlement-owners` végponton listázható, és verzióellenőrzéssel rendelhető hozzá a nyitott rendezési feladathoz. Az eredeti számladokumentumot ez a kód nem törli.

Az alkalmazás kezeli a számlázási egyeztetés és eltérés-jóváhagyás bizonyos részeit: forrásdokumentumok számlázhatóságát, mennyiségi túlszámlázás megelőzését, ár-/áfa-eltérés jelzését, manageri döntést és forráskorrekció utáni pénzügyi rendezés-kijelölést. A teljes pénzügyi egyeztetési folyamat lezártságát és felhasználói elfogadási feltételeit nem állítom; az ehhez kapcsolódó Jira feladatok a lekérdezéskor még nyitottak voltak.

## Jogosultság és adatkapcsolatok

A dokumentum létrehozása a `DocumentWorkflowAccessService.canCreateType` szabályát használja: `ADMIN` és `MANAGER` létrehozhatja a dokumentumtípusokat, `SALES` pedig a szabályban felsorolt értékesítési típusokat. A számlánál és pénzügyi jóváírásnál a forrásdokumentum és -sor azonosítói a bizonylat kapcsolatában és soraiban maradnak. Jóváhagyás, elutasítás, valamint rendezésfelelős kijelölése kizárólag `ADMIN` vagy `MANAGER` szerepkörnek engedett.

## Kapcsolódó fejezetek

- [Dokumentum-alapfolyamatok és rendelésteljesítés](alapfolyamatok-es-teljesites.md): a számlák forrásául szolgáló átvételi és kiszállítási dokumentumok.
- [Raktári műveletek](raktari-muveletek.md): fizikai visszáru és készletkorrekció. A pénzügyi jóváírás nem helyettesíti a fizikai visszárut.
- [Dokumentumfájlok, PDF-előállítás és eseménytörténet](fajlok-pdf-es-esemenytortenet.md): számlához kapcsolt dokumentumok és PDF.

## Ellenőrzési bizonyíték és nyitott eltérések

A backend `DocumentController`, `CommercialDocumentWorkflowService`, `Document`, `DocumentLine`, `DocumentRelation` és kereskedelmi DTO-k, valamint a frontend `CommercialDocumentDialog`, `DocumentDetailsDialog`, `DocumentService`, `documentQueries` és kapcsolódó típusok statikus áttekintése történt meg. Tesztet és kereskedelmi bizonylatfolyamatot nem futtattam.

Jira `IM-63` állapota `In Progress`; alfeladatai `IM-66`–`IM-67` (szállítói számla és vevői számla), `IM-76`–`IM-77` (pénzügyi jóváírás), valamint `IM-78`–`IM-79` (egyeztetés és jóváhagyás) `To Do` állapotúak voltak a lekérdezéskor. Ezzel párhuzamosan a vizsgált backendben már megtalálhatók a számlapiszkozat-, döntés-, véglegesítés-, jóváírás- és rendezésfelelős-végpontok, a frontendben pedig kapcsolódó felület és hívások. Ez kód–Jira eltérés: a Jira-státuszt nem tekintem a funkció hiánya bizonyítékának, és a jelen lévő kódot sem tekintem automatikusan késznek vagy teszteltnek.

Az `IM-63` leírása szerint külső számlázórendszer-integráció és joghatósághoz kötött elektronikus számlakibocsátás nincs a munkacsomagban. A vizsgált vezérlő az alkalmazáson belüli bizonylatokat kezeli; külső számlakibocsátást nem dokumentálok.

### Kódhelyek

| Terület | Fő kódhelyek |
|---|---|
| Backend végpontok és üzleti logika | `features/document/DocumentController`, `DocumentWorkflowFacadeImpl`, `CommercialDocumentWorkflowService` |
| Adatkapcsolat és sorok | `Document`, `DocumentLine`, `DocumentRelation`, `CommercialDraft`, `CommercialDraftUpdate`, `CommercialLineDraft` |
| Frontend | `features/documents/components/CommercialDocumentDialog`, `DocumentDetailsDialog`, `services/DocumentService`, `queries/documentQueries`, `types/documents` |
| Jira-terv | `IM-63`, `IM-66`–`IM-67`, `IM-76`–`IM-79` |

**Vizsgált verzió:** backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`; frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b`. A kereskedelmi preview DTO-t, controller/facade útvonalat, frontend API-hívást, valamint a kereskedelmi munkafolyamatot statikusan áttekintettem. Futtatást nem végeztem.
