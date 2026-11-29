# Partnerek és kapcsolattartók

## A funkció röviden

A partner-nyilvántartás a vállalathoz tartozó vevőket és szállítókat kezeli. Egy partnerhez több cím- és kapcsolattartási rekord tartozhat, például számlázási vagy szállítási célú cím. A partnerek és kapcsolattartók archiválása logikai törléssel történik, így a korábbi rekordok a lekérdezési útvonalon továbbra is megjelenhetnek.

## Részletes működés

### Partnerlista és partneradatok

A `GET /api/v1/partners` végpont az aktuális vállalat partnereit név szerint rendezve adja vissza. Az opcionális `archived` paraméterrel az aktív vagy archivált rekordok szűrhetők; paraméter nélkül mindkét csoport szerepel a válaszban. A `GET /api/v1/partners/{id}` egyetlen, az aktuális vállalathoz tartozó partnert olvas le. A válasz a partner alapadatai mellett a kapcsolattartókat és azok archiváltsági jelzőjét is tartalmazza.

A partner kötelező neve legfeljebb 255 karakter, típusa kötelező enumérték. A típus értéke `CUSTOMER`, `SUPPLIER` vagy `BOTH`. Az adószám, közösségi adószám, cégjegyzékszám, bankszámlaszám és IBAN mezők a partner törzsadatának részei. `SUPPLIER` és `BOTH` típusnál az adószám, közösségi adószám, bankszámlaszám és IBAN kötelező; a cégjegyzékszám opcionális. Ügyfélnél mindegyik mező opcionális. A backend a belföldi adószám és közösségi adószám formátumát, az IBAN alakját és ellenőrzőösszegét validálja, a mezőhosszakat pedig korlátozza. Mentéskor a backend a név és az opcionális azonosítók szélső szóközeit eltávolítja, az üres opcionális értékeket nullként kezeli. A vállalaton belül már használt, nem üres belföldi adószámot elutasítja.

A felületen a partnerlista név, típus, adószám, státusz és aktív kapcsolattartók száma szerint jelenít meg adatot. A szerkesztőűrlap a partner típusától függően teszi kötelezővé a szállítói számlázási azonosítókat. A szűrés név, típus és adószám részszövege alapján, valamint aktív/archivált állapot szerint, kliensoldalon történik. A partner lista lekérdezése mindkét állapotot kéri le, a táblázat a kapott sorokat rendezi és szűri.

### Partner módosítása és archiválása

Az `ADMIN` szerepkörű felhasználó partnert hozhat létre és módosíthat. Archiváláskor a backend a `deletedAt` időbélyeget tölti ki; visszaállításkor törli azt. A műveletek nem törlik fizikailag a partner rekordját. Az ismételt archiválás és a nem archivált partner visszaállítása hibát eredményez.

Archivált partner adatai nem módosíthatók. A partnerhez tartozó kapcsolattartó létrehozása, szerkesztése és eltávolítása szintén aktív partnerhez kötött. A felület a partner adatlapján csak `ADMIN` felhasználónak mutatja a módosító műveleteket; archivált partner kapcsolattartói csak olvashatóan jelennek meg.

### Kapcsolattartók és címek

A `GET /api/v1/partners/{id}/contacts` a partner összes kapcsolattartóját azonosító szerint növekvő sorrendben adja vissza, a már eltávolított rekordokat is beleértve. A kapcsolattartó típusa `BILLING`, `SHIPPING`, `BOTH` vagy `OTHER`. Kötelező az első címsor, a város és a kétkarakteres országkód; a második címsor, telefonszám és email opcionális. A megadott email formátumát a backend validálja.

Mentéskor a backend eltávolítja a kötelező címmezők szélső szóközeit, az országkódot nagybetűssé alakítja, az üres telefonszámot és emailt nullként tárolja. A kapcsolattartó a `partner_id` idegen kulccsal egyetlen partnerhez kapcsolódik. Módosításnál a backend a kapcsolat azonosítóját, partnerét és vállalati tulajdonosát együtt ellenőrzi.

Az eltávolítás logikai: a `deletedAt` időbélyeg kitöltődik, a rekord a listázott partner válaszában marad, és `removed` jelzőt kap. Az eltávolított kapcsolattartó nem szerkeszthető és nem távolítható el újra. A felület csak nem eltávolított kapcsolattartón jelenít meg szerkesztési és eltávolítási műveletet.

## Kapcsolódás más funkciókhoz

- A dokumentumok partnerazonosítót használhatnak a vevő vagy szállító megjelölésére; a dokumentumfolyamatok leírása külön fejezetekbe kerül.
- A partnerhez rendelt címek számlázási és szállítási célú kapcsolattartói adatok. A jelenlegi API nem mutat külön alapértelmezett cím kiválasztást.
- A céghez kötött adatok és szerepkörök részleteit a [felhasználó-adminisztráció](felhasznalok-es-szerepkorok.md) leírása egészíti ki.

## Jogosultság és vállalati hatókör

A partner- és kapcsolattartó-listák olvasása hitelesített olvasási út. A partner létrehozása, módosítása, archiválása és visszaállítása, valamint a kapcsolattartó létrehozása, módosítása és eltávolítása backend oldalon `ADMIN` szerepkörhöz kötött. A backend minden partnerazonosítós keresésnél az aktuális vállalat azonosítóját is megadja; kapcsolattartónál a partner- és vállalati azonosító együtt korlátozza a rekordot.

## Hiba- és peremesetek

Az ismeretlen vagy más vállalathoz tartozó partner lekérése nem található rekordként kezelődik. Duplikált adószámot a backend a vállalaton belül utasít el. Archivált partnerhez nem lehet módosítást vagy új kapcsolattartót menteni. Nem a megadott partnerhez tartozó kapcsolattartó-azonosító nem található rekordként kezelődik. Az eltávolított kapcsolattartó ismételt szerkesztése vagy eltávolítása tiltott.

## Ellenőrzési bizonyíték és korlátok

A frontend partnerképernyőjének, lekérdezéseinek, űrlapjainak, kapcsolattartó-kezelésének, továbbá a backend vezérlőjének, homlokzatának, szolgáltatásainak, adattípusainak és repository-interfészeinek statikus kódáttekintése történt meg. A fejlesztési verzió a partner törzsét számlázási azonosítókkal bővítette. A partnerhez és kapcsolattartókhoz kapcsolódó kódútak futtatása, jogosultsági próba és adatbázis-integrációs ellenőrzés nem történt.

A Jira `IM-51`–`IM-53` partnerfeladat-családja a lekérdezéskor `Testing` állapotú volt. Ez a projektfeladat állapotát mutatja, nem a tesztfuttatás eredményét.

### Kódhelyek

| Terület | Fő kódhelyek |
|---|---|
| Backend partner API és üzleti logika | `features/partner/PartnerController`, `PartnerFacadeImpl`, `PartnerServiceImpl`, `PartnerRepository`, `Partner`, `PartnerRequest`, `PartnerType` |
| Backend kapcsolattartók | `features/contact/Contact`, `ContactRequest`, `ContactResponse`, `ContactType`, `ContactServiceImpl`, `ContactRepository` |
| Frontend | `features/partners/screens/PartnersScreen`, `PartnerService`, `partnerQueries`, `PartnerFormDialog`, `PartnerContactsDialog`, `ContactFormDialog`, `partnerSchemas` |
| Jira-terv | `IM-51`, `IM-52`, `IM-53` |

**Vizsgált verzió:** frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b`; backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`. A partner DTO, entitás, facade, frontend űrlap és `028-partner-billing-identifiers.xml` migráció alapján az új mezők a partner rekordban tárolódnak és API-válaszban visszajönnek. Futtatást nem végeztem.
