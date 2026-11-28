# Hiányok és kérdések

## H-001 — Az emailkód-ellenőrzés nincs összekötve a jelszóbeállítással

- Jelölés: `[ELLENŐRIZENDŐ: a jelszóbeállítás ténylegesen megköveteli-e a korábbi emailkód-ellenőrzést]`
- Érintett rész: `features/fiokaktivalas-es-hitelesites.md`, első belépés és jelszóbeállítás.
- Megfigyelés: a kódellenőrző végpont törli a kódot, de nem állít be ellenőrzött állapotot vagy rövid életű setup-jogosultságot. A jelszóbeállító végpont emailt és jelszómezőket kap, és csak a fiók jelenlegi mezőit ellenőrzi. A Spring Security útvonal-szabálya mindkét végpontot nyilvánosként engedi.
- Feloldás feltétele: az [IM-39](https://szaboroland1213.atlassian.net/browse/IM-39) hibajegy megvalósítása, a sikeres és kihagyott kódellenőrzésre vonatkozó regressziós ellenőrzések, majd a javított kódverzió felülvizsgálata.
- Dolgozati kezelés: a jelenlegi állapotot hibaként/kódeltérésként kell leírni; kijavított működésként csak az ellenőrzött javítás után szerepelhet.

## H-002 — Ismeretlen emailcím kezelése eltér a Jira-tervtől

- Jelölés: `[ELLENTMONDÁS: az IM-4 feladat az ismeretlen emailcímet is a jelszavas oldalra irányítaná, a jelenlegi backend viszont felhasználóhiányt jelez]`
- Érintett rész: `features/fiokaktivalas-es-hitelesites.md`, bejelentkezés kezdete.
- Feloldás feltétele: a kívánt viselkedés szerzői/döntési megerősítése és a választott implementáció kódellenőrzése. A jelenlegi hibaüzenet pontos kliensoldali megjelenése futtatással ellenőrizhető.
- Dolgozati kezelés: a tervet és a tényleges viselkedést külön kell megnevezni; fiókfelderítési védelmet nem szabad állítani pusztán az eredeti Jira-szándék alapján.

## H-003 — Újraküldés külön folyamata

- Jelölés: `[ELLENŐRIZENDŐ: a felhasználónak szánt külön emailkód-újraküldés része-e a tényleges funkciókörnek]`
- Érintett rész: `features/fiokaktivalas-es-hitelesites.md`, első belépési emailkód.
- Megfigyelés: az IM-9 külön újraküldést említ. A jelenlegi `AuthController` végpontjai között nincs külön újraküldési útvonal; az ismételt kérést a meglévő kód rekordjának frissítése kezeli. A frontend első belépési képernyőjén nem találtam külön újraküldési műveletet.
- Feloldás feltétele: a kívánt felhasználói folyamat pontosítása vagy a kapcsolódó újabb Jira-/kódverzió megtalálása.

## H-004 — Rövid életű token fogyasztása

- Jelölés: `[ELLENŐRIZENDŐ: a kétfaktoros bejelentkezési token sikeres egyszeri felhasználása párhuzamos vagy hibás próbálkozásoknál]`
- Érintett rész: `features/fiokaktivalas-es-hitelesites.md`, ideiglenes token.
- Megfigyelés: a `consumeSessionToken` metódus Redis `get` műveletet végez; törlés csak a sikeres TOTP-folyamat végén történik. A sikertelen kódpróba utáni ismételt felhasználás és a párhuzamos kérések viselkedését nem futtattam.
- Feloldás feltétele: célzott teszt vagy futtatási vizsgálat a token újrafelhasználására, valamint szükség esetén kódmódosítás és utóellenőrzés.

## H-005 — Lejárati és titokkezelési környezetértékek

- Jelölés: `[ELLENŐRIZENDŐ: aktív környezetben használt JWT-lejáratok és TOTP-titok tárolási védelme]`
- Érintett rész: `features/fiokaktivalas-es-hitelesites.md`, JWT és TOTP.
- Megfigyelés: a hozzáférési és frissítési JWT-k lejárata konfigurációból érkezik; a konkrét környezetértékeket nem olvastam ki. A TOTP-titok a vizsgált entitásban szöveges mezőként jelenik meg; az áttekintett kódrész nem mutat alkalmazásszintű titkosítást.
- Feloldás feltétele: biztonságosan hozzáférhető, nem titkot felfedő konfigurációs dokumentáció vagy a titokkezelési megoldás kijelölt kódútjának vizsgálata.

## H-006 — PDF-renderelő futtatási és telepítési bizonyíték

- Jelölés: `[FUTTATÁS SZÜKSÉGES: renderer- és integrációs tesztek eredménye, valamint a telepített erőforráskorlátok]`
- Érintett rész: `features/pdf-renderelo-szolgaltatas.md`, renderelés, hibakezelés és telepítés.
- Megfigyelés: a repository-ban egység- és integrációs tesztek vannak, de ebben a dokumentációs munkában nem futtattam őket. A kód a PDF méretét csak a generálás után vizsgálja, a Dockerfile pedig nem szabályoz CPU- vagy memóriakorlátot.
- Feloldás feltétele: tesztek futtatása rögzített commiton, továbbá a céltelepítés konfigurációjának áttekintése.
- Dolgozati kezelés: csak ténylegesen futtatott esetek kerülhetnek eredményként a dolgozatba; a konfiguráció szerinti korlátokat és hiányokat külön kell leírni.

## H-007 — Készletmozgás dátumának jelentése

- Jelölés: `[ELLENŐRIZENDŐ: a készletmozgás dátum szerinti szűrése rögzítési idő (`createdAt`) vagy hatályos idő (`effectiveAt`) szerint működjön-e]`
- Érintett rész: `features/keszletek-es-mozgastortenet.md`, mozgástörténet.
- Megfigyelés: a mozgás entitás mindkét időt tárolja; a jelenlegi lista a `createdAt` értékét szűri, rendezi és `date` mezőként adja vissza.
- Feloldás feltétele: a mozgástörténeti dátum üzleti jelentésének tisztázása, majd a lekérdezés, API-név és felületi címke összevetése a döntéssel.
- Dolgozati kezelés: a jelenlegi kód `createdAt`-viselkedését kell közölni; `effectiveAt`-alapú működésként csak javítás és ellenőrzés után szerepelhet.

## H-008 — Bizonylatelőtag-végpont szerepkör-szabálya

- Jelölés: `[ELLENŐRIZENDŐ: a bizonylatelőtagok mentését mely szerepkör módosíthatja]`
- Érintett rész: `features/cegbeallitasok-es-penznemek.md`, bizonylatelőtagok.
- Megfigyelés: a `DocumentPrefixController` GET/POST metódusain nem látható `@AdminOnly`; a globális Spring Security szabály aktív felhasználót követel meg, de szerepkör-korlátozást önmagában nem igazol.
- Feloldás feltétele: a tervezett hozzáférési szabály szerzői vagy követelményforrásból való tisztázása, majd az annotációk és futó jogosultsági tesztek összevetése.
- Dolgozati kezelés: a jelenlegi kódot és a kívánt szabályt külön kell megadni; nem állítható, hogy csak Admin módosíthatja.

## H-009 — Médiaeszköz tulajdonosi ellenőrzése és törlése

- Jelölés: `[ELLENŐRIZENDŐ: a média előnézete és törlése vállalati/felhasználói tulajdonhoz kötött-e, és védi-e a még használt eszközt]`
- Érintett rész: `features/mediafeltoltes-elonezet-es-belyegkepek.md`, feltöltés, jogosultság és törlés.
- Megfigyelés: a média controller műveletein nem látható szerepkör-annotáció; a vizsgált törlési facade nem ellenőrzi a használatok számát, míg a céglogó cseréje ezt külön megteszi. A controller/facade út nem igazolt minden művelethez tulajdonosi ellenőrzést.
- Feloldás feltétele: a teljes médiahozzáférési út (azonosító-hozzárendelés, tulajdonosi és használati szabály, objektumtár-URL) célzott kódellenőrzése, majd külön teszt két vállalat/felhasználó és több használat esetére.
- Dolgozati kezelés: kódmegfigyelésként, korlátozottan közölhető; kihasználhatóság vagy biztonsági hatás csak teljes vizsgálat alapján állítható.

## H-010 — Árva bélyegképek takarítása

- Jelölés: `[ELLENŐRIZENDŐ: a napi média-takarítás törli-e a bélyegkép-objektumot is]`
- Érintett rész: `features/mediafeltoltes-elonezet-es-belyegkepek.md`, törlés és takarítás.
- Megfigyelés: a takarító kód az eredeti objektumútvonal törlését mutatja; a bélyegkép-útvonal törlése nem látható ebben a kódban.
- Feloldás feltétele: a teljes objektumtár-törlési segédkód és ütemezett feladat útvonalának ellenőrzése, illetve teszt vagy izolált futtatási eredmény beszerzése.
- Dolgozati kezelés: a jelenlegi leírás csak az áttekintett kódútra vonatkozik; árva objektum fennállását tényként ne állítsd futtatási vagy tárolóvizsgálat nélkül.

## H-011 — Logó törlése és eszközkapcsolat

- Jelölés: `[ELLENŐRIZENDŐ: a vállalati logó törlése, cseréje és új médiaeszközhöz rendelése ellenőrzi-e a vállalati tulajdont]`
- Érintett rész: `features/cegbeallitasok-es-penznemek.md`, logókezelés.
- Feloldás feltétele: a kívánt logóürítési folyamat tisztázása, a media usage létrehozási/mozgatási kód teljes nyomon követése és két vállalat adataival végzett izolált ellenőrzés.
- Dolgozati kezelés: csak a jelenlegi kódút állítható; az API hiányzó logóürítési művelete nem feltétlenül jelenti azt, hogy a felületen sehol nincs ilyen lehetőség.

## H-012 — Irányítópult, jelentések és értékesítés követelményei

- Jelölés: `[SZERZŐI PONTOSÍTÁS: az irányítópult, a jelentések és az értékesítés tervezett funkciói és hatóköre]`
- Érintett rész: `features/iranyitopult-jelentesek-es-ertekesites.md`.
- Megfigyelés: a vizsgált képernyők csak fejlécet renderelnek; az IM-19–IM-21 a lekérdezéskor `To Do`, az IM-22 `Testing` állapotú volt.
- Feloldás feltétele: részletes termékkövetelmény vagy Jira-leírás és a hozzá tartozó implementációs repository/commit azonosítása. A Jira-státusz önmagában nem igazolja a megvalósítást.
- Dolgozati kezelés: jelenleg képernyővázként dokumentálandó; üzleti képességként nem mutatható be.
