# Médiafeltöltés, előnézet és bélyegképek

## A funkció célja és hatóköre

A közös médiafunkció fájlok objektumtárba feltöltését, előnézeti URL-ek kiadását, képek termékhez kapcsolását és termékképek bélyegképének aszinkron előállítását kezeli. A médiaeszköz és annak felhasználási kapcsolata külön adatként szerepel: egy fájlhoz több `MediaUsage` kapcsolat tartozhat. A jelen dokumentáció a közös médiaútvonalat és a vizsgált termékkép-/logóhasználatot fedi le; nem ír le minden lehetséges objektumtár-telepítést.

## Feltöltési folyamat

A frontend először a `POST /api/v1/media` végponttól kér feltöltési engedélyt a fájlnévvel, MIME-típussal és mérettel. A backend a nevet nem üresként, a típust JPEG, PNG vagy WebP képként, a méretet pedig pozitív, legfeljebb 5 MiB értékként validálja. A válasz 202-es elfogadási kódú feltöltési adatokat ad.

A backend létrehozza a médiaeszköz adatbázisrekordját és ideiglenes objektumútvonalát, majd időkorlátos, aláírt PUT URL-t állít elő. A frontend közvetlenül az objektumtárba küldi a fájlbájtokat, a fájl MIME-típusát átadva, és feltöltési folyamatot jelez. Sikeres PUT után a felület előnézetet kér. Ez különálló lépés: a médiaindítási API válasza önmagában nem bizonyítja, hogy a fájl ténylegesen feltöltődött.

A feltöltési engedély a vizsgált implementációban 10 percig használható. A `GET /api/v1/media/{id}/preview` aláírt letöltési URL-t ad, amelynek lejárata két óra. A frontend előnézeti lekérdezése a lejárat előtt megújítja az URL-t, valamint időszakosan újrakérheti azt. Az objektumtár tényleges válaszát és a lejárat körüli működést nem futtattam.

## Bélyegképek előállítása

A termékkép bélyegképét a backend külön aszinkron feladatként kezeli. Ha a termékképhez nincs kész bélyegkép, a szolgáltatás determinisztikus `thumbnails/{mediaId}.webp` útvonalat rendel hozzá, `PENDING` állapotot jelöl, és `PRODUCT_IMAGE_THUMBNAIL` feladatot tesz a kimenő eseménysorba. Az esemény payloadja a kódban titkosítottként kerül tárolásra.

A háttérfeldolgozó lekéri az eredeti fájlt, képfeldolgozóval legfeljebb 128 × 128 képpontos méretre alakítja, majd WebP formátumban, 0,82 minőségi paraméterrel menti. A kód méretarányos átméretezést és alfa-csatorna megőrzését írja elő. Siker esetén az állapot `READY`; hibánál az outbox újrapróbálkozási szabálya érvényesül, végleges sikertelenségnél az állapot `FAILED` lehet. A próbálkozások tényleges számát és a worker futását nem ellenőriztem.

A `GET /api/v1/media/{id}/thumbnail/preview` bélyegkép-előnézeti végpont a kész URL-t adja vissza, vagy a feldolgozás állapotát. Hiányzó állapotnál megpróbálja elindítani a feladatot, de csak támogatott MIME-típus és `PRODUCT`/`IMAGE` használati kapcsolat esetén. Ezért a termékkép nélküli médiaeszközök, illetve a vállalati logó nem automatikusan ugyanazon bélyegképfolyamat részei.

## Törlés és takarítás

A `DELETE /api/v1/media/{id}` végpont elfogadja a törlési kérést, a facade pedig a vizsgált kód szerint törli az eredeti objektumot, a bélyegképet, ha annak útvonala ismert, majd az adatbázisrekordot. Ebben a facade-útvonalban nem találtam olyan használatszám-ellenőrzést, amely megakadályozná egy más kapcsolathoz rendelt médiaeszköz törlését. Ez eltér attól a vállalati logócsere-folyamattól, amely a régi logó más használatát ellenőrzi, mielőtt a médiaeszközt eltávolítja.

A napi ütemezésű takarító feladat a 24 óránál régebbi, használat nélküli médiaeszközöket keresi meg, és törli az eredeti objektumot, majd az adatbázisrekordot. A vizsgált takarító kód az eredeti `objectPath` törlését mutatja; a `thumbnailObjectPath` külön törlése ebben az útvonalban nem látható. Emiatt a már létrejött bélyegképek objektumtárbeli takarítása nyitott ellenőrzési pont. Maga az ütemezett feladat nem futott le a dokumentációs áttekintés során.

## Jogosultság és adatvédelem

A globális Spring Security szabály szerint az auth-kivételként megjelölt végpontokon kívül az API aktív felhasználót követel. A média controller egyes műveletein nem találtam szerepkör-annotációt, és a vizsgált controller/facade út nem igazolja minden műveletnél a médiaeszköz és a hívó vállalat vagy felhasználó közötti tulajdonosi kapcsolat ellenőrzését. Ez statikus kódmegfigyelés; a futó API viselkedését és a teljes objektumtár-hozzáférési szabályt nem teszteltem.

A médiaeszköz törlése és előnézete ezért további felülvizsgálatot igényelhet, különösen akkor, ha ugyanaz az eszköz több `MediaUsage` rekordhoz kapcsolódik. A dokumentáció nem minősíti ezt kihasználható sebezhetőségnek, és nem állítja a hozzáférési szabályok teljes hiányát azon a kódrészleten túl, amelyet áttekintettem.

## Kapcsolódó funkciók

- A vállalati logófeltöltés és -csere a [cégbeállítások és pénznemek](cegbeallitasok-es-penznemek.md) része.
- A termékképekhez a [terméktörzs és katalógusbeállítások](termektorzs-es-katalogusbeallitasok.md) médiahasználata kapcsolódik.
- A dokumentumfájlok és a generált PDF-ek kezelési útját a [dokumentumkezelés](dokumentumok/README.md) írja le; az itt tárgyalt általános kép-bélyegképezés nem azonos a PDF-renderelő szolgáltatással.

## Ellenőrzési bizonyíték és korlátok

Statikus kódáttekintés történt a backend `feature/IM-63` ág `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058` commitján, valamint a frontend `feature/IM-63` ág `d237b0476ba8fbe149926dd1a85dfdacaf4cb8b0` commitján. A fő kódutak: backend `MediaAssetController`, `MediaAssetFacadeImpl`, `ProductThumbnailService`, a thumbnail outbox-feldolgozó, `ThumbnailImageProcessor` és `MediaCleanupService`; frontend `MediaService.ts`, `ObjectStorageService.ts`, `mediaQueries.ts` és `usePresignedMediaRefresher.ts`.

Nem futtattam tesztet vagy alkalmazást, és nem töltöttem fel/töröltem objektumot. A dokumentum a kódban látható algoritmust és konfigurált időtartamokat írja le; a futó objektumtár-viselkedés, az ütemező és az outbox-feldolgozás eredményét nem igazolja.
