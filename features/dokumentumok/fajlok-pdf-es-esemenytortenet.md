# Dokumentumfájlok, PDF-előállítás és eseménytörténet

## A funkció röviden

A dokumentumokhoz fájlok csatolhatók, a nem piszkozat és nem visszavont dokumentumokról pedig nyelvhez kötött PDF-kimenet kérhető. A PDF előállítása háttérfeladatként fut; a bizonylat egy eseménytörténetben jelzi a fájlfeltöltést és a PDF-feladat indítását.

## Részletes működés

### Fájl feltöltése

A `POST /api/v1/documents/{id}/files` multipart `file` mezőből fogad fájlt. A backend az aktuális vállalat dokumentumát keresi meg, és ellenőrzi, hogy a felhasználó kezelheti-e. `CANCELLED` állapotú dokumentumhoz fájl nem csatolható; hiányzó vagy üres fájl hibás kérés.

A feltöltött fájlnév megtisztul: az ASCII betűn, számon, ponton, aláhúzáson és kötőjelen kívüli karaktereket aláhúzás helyettesíti. A fájl véletlenszerű azonosítójú objektumtár-útvonalra kerül. A backend médiaobjektumot, `DOCUMENT_FILE` médiahasználatot, `UPLOAD` eredetű `DocumentFile` rekordot és `FILE_UPLOADED` eseményt ment. Ha a feltöltő nem ad meg MIME-típust, az `application/octet-stream` értéket használja.

Az áttekintett útvonal fájlméret- és engedélyezett MIME-típuskorlátot nem ellenőrzött; az objektumtár vagy a HTTP-réteg további korlátozását ebből a kódból nem állapítottam meg. Emiatt a dolgozatban nem állítok feltöltési méretkorlátot vagy tartalombiztonsági vizsgálatot.

### PDF-feladat indítása és újrapróbálása

A `POST /api/v1/documents/{id}/pdf` végpont PDF-generálást ütemez. A nyelv alapértéke angol; az elfogadott nyelvi kód az `en` és a `hu`. Piszkozat vagy visszavont dokumentum PDF-je nem kérhető. A kérést a dokumentumot kezelni jogosult felhasználó indíthatja. Az idempotenciakulcs opcionális; hiányában a backend új kulcsot készít.

Az indítás új `GENERATED_PDF` rekordot hoz létre `QUEUED` státusszal, próbálkozásszámmal és nyelvi kóddal, majd `DOCUMENT_PDF` háttérfeladatot tesz az outboxba. Egyszerre futó vagy sorban álló PDF esetén újabb nem retry feladat nem kerül sorba. Azonos dokumentumhoz tartozó korábbi próbálkozások lánca a `parentFile` kapcsolaton követhető. Az újrapróbálás (`/pdf/retry`) nem piszkozat dokumentumon, kötelező idempotenciakulccsal, sikertelen korábbi kísérlet után és folyamatban lévő munka nélkül indítható.

A háttérfeldolgozó ellenőrzi a feladatburkot és a dokumentum vállalati hatókörét, a rekordot `PROCESSING` állapotba állítja, majd a PDF-renderelő szolgáltatáshoz küldi a lokalizált HTML-t és PDF-opciókat. Siker esetén a PDF az objektumtárba kerül, a médiahasználat `DOCUMENT_PDF` típusú, a fájl állapota `COMPLETED`, az outbox üzenet `SENT` lesz. A hiba újrapróbálást vagy végleges `FAILED` állapotot eredményez a konfigurált próbaszám alapján; a pontos futási viselkedést nem ellenőriztem.

### Dokumentumtevékenység

A tevékenységrekord dokumentumazonosítót, opcionális felhasználót, eseménytípust, részleteket és létrehozási időt tárol. A tárolási szolgáltatás dokumentumhoz kötötten, időrendben olvassa vissza az eseményeket. A vizsgált események közül a fájlfeltöltés `FILE_UPLOADED`, a PDF-feladat sorba állítása `PDF_QUEUED` eseményt hoz létre. Az eseménytörténet hozzáférési és megjelenítési részleteihez a dokumentumválasz-mappolást is ellenőrizni kell; ez a jelenlegi leírás nem tekinti az audit teljes rendszerét bizonyítottnak.

## Kapcsolódó funkciók

- [Dokumentum-alapfolyamatok és rendelésteljesítés](alapfolyamatok-es-teljesites.md): dokumentuméletciklus és jogosultság.
- [PDF-renderelő szolgáltatás](../pdf-renderelo-szolgaltatas.md): a PDF-előállító külön mikro-szolgáltatás végpontja és korlátai.

## Hiba- és peremesetek

Üres fájl, nem kezelhető dokumentum, `CANCELLED` állapot, nem támogatott PDF-nyelv, `DRAFT` állapot, folyamatban lévő PDF-feladat, illetve sikertelen előző próbálkozás hiánya elutasított műveletet okozhat. Az outbox feldolgozó a végleges és az ismételhető hibákat külön kezeli.

## Ellenőrzési bizonyíték és korlátok

A backend `DocumentFileWorkflowService`, `DocumentPdfJobConsumer`, `DocumentPdfFactory`, `DocumentFile`, `DocumentActivity` és `DocumentActivityServiceImpl` kódját statikusan áttekintettem. A frontend PDF- és fájlfelület, a dokumentumválasz-mappolás, a tényleges objektumtár, az outbox-dispatch és a PDF-rendererrel való futó integráció nincs teljes egészében ellenőrizve. Nem indítottam fájlfeltöltést, üzenetsor-feladatot vagy PDF-generálást, és tesztet sem futtattam.

Jira `IM-70`–`IM-71` a fájl- és PDF-feladatokat a lekérdezéskor `Testing` állapotban mutatta. Ez nem teszteredmény.

### Kódhelyek

| Terület | Fő kódhelyek |
|---|---|
| Fájlfeltöltés és PDF-kérés | `features/document/DocumentController`, `DocumentFileWorkflowService` |
| Háttérfeldolgozás | `features/document_file/DocumentPdfJobConsumer`, `DocumentPdfFactory`, `DocumentFile`, `DocumentFileStatus`, `DocumentFileSource` |
| Eseménytörténet | `features/document_activity/DocumentActivity`, `DocumentActivityEvent`, `DocumentActivityServiceImpl`; `DocumentWorkflowWriterService` |
| Frontend és renderer | Frontend `features/documents` és `API_CONTRACT.md`; a külön renderer leírása: [PDF-renderelő szolgáltatás](../pdf-renderelo-szolgaltatas.md) |
| Jira-terv | `IM-70`, `IM-71` |

**Vizsgált verzió:** backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; frontend `feature/IM-63` @ `d237b0476ba8fbe149926dd1a85dfdacaf4cb8b0`. A backend lokalizációs és tesztfájl-változásai a munkafában nem igazolják vagy változtatják meg az itt leírt működést; a kódútak a rögzített commitból származnak.
