# Levelezés és aszinkron feldolgozás

## A funkció célja

A backend a levelek és hosszabb ideig tartó fájlfeldolgozási feladatok indítását adatbázis-outboxon és RabbitMQ-n keresztül végzi. A hívó szolgáltatás az üzleti tranzakció részeként tartós feladatot rögzít; egy ütemezett publisher később üzenetet küld a brokernek, a fogyasztók pedig feldolgozzák és rögzítik az eredményt. Ez a felépítés a feladat rögzítését az üzleti tranzakcióhoz köti, de önmagában nem bizonyítja, hogy a külső broker vagy SMTP-kézbesítés elérhető.

## Levelek összeállítása és kézbesítése

A levelek típusos `Mailable` objektumokból készülnek. A `MailComposer` a levél típusát, címzettjét, lokalizációs kulcsait, HTML-sablonját, változóit és nyelvi címkéjét használja fel; a `EmailService.enqueue` a levelet `EMAIL` típusú feladatként rögzíti. A felhasználói meghívó jelszóbeállító hivatkozást tartalmaz, az egyszer használatos kódot küldő levél pedig külön mailable-típust használ.

Az outbox payloadja adatbázisban titkosítva tárolódik. Az `OutboxEncryptionService` AES-GCM-et használ, véletlen 12 bájtos nonce-szal és 128 bites hitelesítési címkével; a konfigurált titokból SHA-256 lenyomatot képez AES-kulcshoz, és legalább 32 bájtos konfigurációt vár. A levelező fogyasztó visszaállítja a payloadot, összeállítja a lokalizált HTML-levelet, majd a konfigurált JavaMail küldővel továbbítja. Siker esetén az üzenet `SENT` állapotot kap, és az érzékeny payload törlődik az outbox-rekordból.

## Publikálás, újrapróbálás és hibaállapot

Az ütemezett `OutboxPublisher` a feldolgozásra kész rekordokat zárolja, RabbitMQ-ba perzisztens üzenetként publikálja, és broker-visszaigazolást vár. A lease és az üzenetazonosító a párhuzamos feldolgozás és a késői visszajelzés kezelését segíti. A publikálási hibák késleltetett újrapróbálkozást kapnak; a fogyasztók szintén rögzítik a kézbesítési próbákat, az ismételhető hibákat újraütemezik, a végleges vagy kimerített hibák `DLQ_PENDING` állapotba kerülnek. Az állapotok és számlálók egészségjelentésben is szerepelnek.

A kódban a RabbitMQ-feladatok között email, dokumentum-PDF és termékkép-bélyegkép szerepel. A dokumentum-PDF-fogyasztó a lokalizált HTML-t a külön PDF-renderernek küldi; a bélyegkép-fogyasztó termékképek feldolgozását végzi. A külön renderer és a dokumentumfolyamat részleteit a [PDF-szolgáltatás](pdf-renderelo-szolgaltatas.md), illetve a [dokumentumfájlok](dokumentumok/fajlok-pdf-es-esemenytortenet.md) leírása tartalmazza.

## Kódhelyek és ellenőrzési határ

| Terület | Backend kódhelyek |
|---|---|
| Levelek | `common/mail/Mailable`, `MailComposer`, `common/service/EmailService`, `common/enumeration/MailType` |
| Outbox | `common/async/OutboxMessage`, `OutboxService`, `OutboxClaimService`, `OutboxPublisher`, `OutboxMessageSupport` |
| Titkosítás és egészség | `common/async/OutboxEncryptionService`, `OutboxHealthIndicator` |
| Fogyasztók | `common/async/EmailJobConsumer`, `features/document_file/DocumentPdfJobConsumer`, `features/media_asset/ProductImageThumbnailJobConsumer` |
| Konfiguráció | `common/configuration/AsyncJobConfiguration`, `AppConfiguration`, `src/main/resources/application.yml` |

Statikus kódáttekintés történt a backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e` verzióján. A frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b` kódjában a meghívó-újraküldő adminműveletet, a nyelvváltót és a levelezési API-használatot ellenőriztem. Nem futtattam tesztet, alkalmazást, RabbitMQ-t vagy SMTP-kiszolgálót; a valós kézbesítés, broker-megerősítés és újrapróbálási viselkedés futási bizonyítéka nincs.

**Nyitott hiány:** [FUTTATÁS SZÜKSÉGES: rögzített verzión végrehajtott email-, RabbitMQ-kiesési, újrapróbálási és végleges hibafolyamatok eredménye, konfigurációja és naplója.] Eredmény vagy kézbesítési siker nem állítható pusztán a kód és a tesztek jelenléte alapján.
