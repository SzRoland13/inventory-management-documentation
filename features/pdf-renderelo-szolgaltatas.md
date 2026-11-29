# PDF-renderelő szolgáltatás

## Rövid leírás

A külön Node.js/TypeScript szolgáltatás a hívó által összeállított HTML-t Playwright által vezérelt, fej nélküli Chromiumban PDF-fájllá alakítja. A szolgáltatás nem olvas készlet- vagy bizonylatadatot, nem állít elő HTML-sablont, és nem tárolja a bemeneti HTML-t vagy az elkészült PDF-et; a dokumentum tartalmáért és a fájl tartós tárolásáért a hívó backend felel.

## Felhasználói folyamat

### Renderelési kérés

1. A hívó `POST /api/v1/render` kérést küld `application/json` tartalomtípussal, `Authorization: Bearer <token>` fejléccel, nem üres `html` mezővel és opcionális PDF-beállításokkal.
2. A konfiguráció betöltésekor a szolgáltatás megköveteli a legalább 32 karakteres `RENDERER_API_TOKEN` értéket, majd ellenőrzi a numerikus korlátokat és a naplózási szintet.
3. A kérés hitelesítése után az Express JSON-parser legfeljebb `MAX_HTML_BYTES` méretű törzset fogad. A szolgáltatás ellenőrzi a média típust, a HTML-mezőt és az opcionális PDF-beállításokat.
4. A kérés helyet kér a renderelési korlátban. A megadott számú PDF-feladat párhuzamosan futhat; a további kérések korlátozott várakozási sorba kerülnek. Ha az aktív feladatok és a várakozó sor is megtelt, a szolgáltatás `CAPACITY_EXCEEDED` hibát küld.
5. A renderer szükség esetén elindítja vagy helyreállítja a Chromiumot. Minden renderelés külön böngészőkörnyezetet és oldalt kap; a JavaScript le van tiltva, a letöltések nincsenek engedélyezve, a böngészőhálózati kérések közül csak a `data:` és az `about:blank` URL engedélyezett.
6. A Chromium A4-es, álló PDF-et készít alapértelmezés szerint; az opcionális beállításokkal a formátum, tájolás, margók, fejléc és lábléc változtatható. A háttérnyomtatás engedélyezett.
7. Siker esetén a válasz `200 application/pdf`, `inline; filename="rendered.pdf"` fejléccel és bináris PDF-tartalommal érkezik. A renderelés után a böngészőkörnyezet bezárul, a párhuzamossági engedély felszabadul.

### Egészség és hibaágak

A `GET /health/live` azt jelzi, hogy a HTTP-folyamat válaszol. A `GET /health/ready` csak akkor jelez kész állapotot, ha a Chromium kapcsolódik. A hibák JSON-burkolóban `code` és lokalizációs `message` kulccsal érkeznek; a törzset vagy böngésző belső részleteit a válasz nem tartalmazza.

A renderelési határidő a böngésző indítását és az oldal/PDF létrehozását fogja át. Böngészőleváláskor a renderer helyreállítást próbál végezni. A szolgáltatás leálláskor előbb bezárja a HTTP-szervert, majd a böngészőt.

## Bemenetek és kimenetek

- Bemenetek: bearer-token, JSON `html` karakterlánc; opcionálisan `format`, `landscape`, `margin`, `displayHeaderFooter`, `headerTemplate`, `footerTemplate`.
- Sikeres kimenet: bináris PDF `application/pdf` típussal.
- Hibák és elutasítások: `401` hitelesítési hiba; `400` hibás kérés, JSON vagy beállítás; `404` ismeretlen út; `413` túl nagy JSON-kérés vagy elkészült PDF; `415` nem támogatott tartalomtípus; `503` megtelt kapacitás vagy nem elérhető renderer; `504` renderelési időtúllépés; `500` egyéb renderelési hiba.

Az elfogadott oldalméretek: `A3`, `A4`, `A5`, `Letter`, `Legal`, `Tabloid`. A margók oldalak szerint adhatók meg `mm`, `cm`, `in` vagy `px` egységgel, legfeljebb 1000 egységig. A fejléc- és láblécsablon egyenként legfeljebb 32 KiB, és csak `displayHeaderFooter: true` mellett adható meg. Az ismeretlen beállításneveket a validátor elutasítja.

## Jogosultság és hitelesítés

A renderelési végpont összehasonlítja a bearer-token értékét a konfigurált titokkal. Az összehasonlítás azonos hosszúságnál időzítésbiztos összehasonlító műveletet használ. A két egészségvégpont nem kér tokent. A szolgáltatáskódban nincs felhasználói vagy szerepkör-alapú jogosultságkezelés; a szolgáltatást a README szerint belső hálózaton, TLS-t használó környezetben kell elérhetővé tenni.

A Chromium-környezet nem futtatja a HTML JavaScript-kódját, és a hálózati kéréseket a route-szűrő blokkolja, kivéve a `data:` és `about:blank` URL-eket. A szolgáltatás nem fogad külön fájlrendszer-útvonalat vagy távoli erőforráslistát; a szükséges képeket és betűtípusokat a HTML-ben kell beágyazni.

## Adatok és invariánsok

- Alapértelmezett konfiguráció: port `3000`, host `0.0.0.0`, renderhatáridő `15000 ms`, JSON-kéréskorlát `1 MiB`, maximális PDF-válasz `10 MiB`, legfeljebb 4 egyidejű renderelés és 16 várakozó kérés.
- A `MAX_PDF_BYTES` ellenőrzése a Chromium PDF-előállítása után fut. Ez korlátozza a visszaküldhető fájlméretet, de önmagában nem korlátozza a generálás közbeni memóriahasználatot.
- A várakozó kérések száma nulla értékre állítható; minden más numerikus korlát pozitív egész számot követel.
- A PDF-választ a szolgáltatás nem perzisztálja. A renderelési eseménynapló időtartamot és bájtszámot rögzít; a vizsgált kéréskezelő nem naplózza a HTML-t vagy a bearer-tokent.
- A helyi README és az `IM-83` Jira-feladat telepítési és korlátozási elvárásai dokumentációs források; az elfogadási kritériumok tényleges teljesülése csak a kód és megfelelő futtatás alapján állítható.

## Kapcsolódó funkciók

- [Dokumentum-PDF-előállítás](dokumentumok/fajlok-pdf-es-esemenytortenet.md) — a backend HTML-pillanatképet készít, a rendererhez renderelési kérést küld, majd a kész PDF-et objektumtárba menti. A feldolgozás RabbitMQ/outbox-feladatként fut.
- [Levelezés és aszinkron feldolgozás](levelezes-es-aszinkron-feldolgozas.md) — a közös feladatsor és újrapróbálási állapotok külön dokumentuma.

## Kódhelyek

| Réteg | Fájl és szimbólum | Szerep |
|---|---|---|
| HTTP alkalmazás | `pdf-renderer/src/app.ts`, `createHttpApp`, `createApp` | Hitelesítés, kérésvalidáció, kapacitássor, válasz és hibaformátum. |
| Konfiguráció | `pdf-renderer/src/config.ts`, `loadConfig` | Környezeti beállítások, alapértékek és konfiguráció-ellenőrzés. |
| Hitelesítés | `pdf-renderer/src/helpers/auth.ts`, `requireBearerToken`, `safeTokenEqual` | Bearer-token feldolgozása és összehasonlítása. |
| PDF-beállítások | `pdf-renderer/src/helpers/pdf-options.ts`, `validatePdfOptions` | Engedélyezett formátumok, margók és sablonok ellenőrzése. |
| Renderelés | `pdf-renderer/src/renderer.ts`, `createRenderer` | Chromium-életciklus, elkülönített kontextus, HTML-betöltés, PDF-készítés és helyreállítás. |
| Párhuzamosság és idő | `pdf-renderer/src/helpers/permit-pool.ts`, `timeout.ts` | Aktív/várakozó kérések korlátja és határidők. |
| Indítás/leállítás | `pdf-renderer/src/server.ts`, `main` | Konfiguráció, induló Chromium, HTTP-szerver és jelre történő leállás. |
| Telepítés | `pdf-renderer/Dockerfile`, `package.json` | Playwright-alapú konténer, nem root futtatófelhasználó, függőségek és parancsok. |

## Ellenőrzési bizonyíték

- Repository / ág / commit: `pdf-renderer`, `develop` @ `082606d06e205ea86b9475cafe3dafdb7c1ad7ed`; integráló backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`.
- Munkafa: a renderer `README.md` módosított, nem commitolt formázási/szövegközi változtatásokat tartalmazott; nem írtam át. A renderer működését a rögzített commiton, az integrációs hívást pedig a backend rögzített commitján vetettem össze.
- Jira: az [IM-83](https://szaboroland1213.atlassian.net/browse/IM-83) külön repository-ban futó, hitelesített PDF-renderert és az integrációhoz használható API-szerződést írja le. A jegy `Testing` állapota nem tekinthető a kód vagy a tesztek futási bizonyítékának.
- Futtatás: nem történt. A projektben `test/app.test.ts`, `test/renderer.test.ts` és `test/integration.test.ts` fájlok vannak; sikeres tesztfutásról nincs adat.
- Korlát: statikus kódáttekintés; nem indítottam Chromiumot, nem küldtem renderelési kérést, és nem ellenőriztem a konténer tényleges futását vagy erőforráskorlátait.

## Nyitott kérdések és hiányok

- [FUTTATÁS SZÜKSÉGES: a renderer- és alkalmazástesztek futási eredménye, különösen a korlátok, időtúllépés, hibás kérés és Chromium-helyreállítás eseteire.]
- [ELLENŐRIZENDŐ: a telepítési platformon alkalmazott CPU-, memória- és folyamatkorlátok; a Dockerfile önmagában nem állít be ilyen korlátokat.]
- [ELLENŐRIZENDŐ: a telepítési konfigurációban `DOCUMENT_PDF_RENDERER_TOKEN` ténylegesen egyezik-e a renderer `RENDERER_API_TOKEN` értékével; ha a backend token üres, a vizsgált kód nem küld Authorization fejlécet, miközben a render-végpont bearer-tokenes hitelesítést kíván.]

## Dolgozati felhasználás

A renderer alkalmazott eszközeit, konfigurációját és elkülönítési eljárását a módszertani részben lehet bemutatni; a végpont és a PDF-beállítások a rendszer eredményei közé tartoznak. A backend-integráció kódja a vizsgált `develop` verzióban jelen van, de futó integrációt nem ellenőriztem. A futtatott renderelési tesztek megfigyeléseit külön kell közölni. A generálás utáni PDF-méretkorlát és a telepítési erőforráskorlátok hiánya a megvitatás része lehet; a `MAX_PDF_BYTES` értékét nem szabad a Chromium memóriahasználatának felső korlátjaként értelmezni.
