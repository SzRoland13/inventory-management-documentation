# AGENTS.md – Magyar szakdolgozati dokumentáció

## 1. Feladat és hatókör

A `SzRoland13/inventory-management-documentation` repository egy készletgazdálkodási alkalmazásról, illetve ERP-lite rendszerről készülő magyar nyelvű dokumentáció munkaterülete. Feladatod a szerző támogatása a dokumentáció megírásában, ellenőrzésében és szerkesztésében. A szöveg legyen szakmailag pontos, bizonyítékokkal követhető, tudományos magyar próza.

A tartalmi munka Markdown-fájlokban történik. A nagy fejezetek saját könyvtárat kaphatnak; a szerző a végleges szöveget átnézi, Wordbe helyezi, majd hozzáadja és elrendezi az ábrákat. A meglévő `szakdolgozat.docx` fájlt csak kifejezett kérésre módosítsd. Az AGENTS.md munkautasítás, nem része a dolgozatnak.

Ne találj ki helyette személyes tapasztalatot, fejlesztési indokot, témavezetői véleményt vagy elvégzett munkát. Helyette hagyd meg, hogy Ő írja meg ezeket a fejezetek, adhatsz ötleteket, vagy drótvázat a fejezet felépítéséhez.

## 2. Ellenőrzött kiinduló állapot

Az alábbi leltár a dokumentációs repository 2026. október 26-án olvasott `develop` ágához, a `92f3d1393c3e4127a88edf4e2a98a01363d263f8` commithoz tartozik. Minden új munkamenetben vizsgáld meg az aktuális állapotot; ez a felsorolás idővel elavulhat.

```text
absztrakt.md
bevezetes.md
eszkozok-es-modszerek/
    fejlesztes-kezdete.md
    user-auth.md
szakdolgozat.docx
.gitignore
```

A négy Markdown-fájl tartalma áttekintésre került. A Word-fájlból kinyert szöveg címoldali adatokat tartalmazott; vizuális formai ellenőrzés nem történt. 


A megvizsgált dokumentációs fájlállomány nem tartalmazza az alkalmazás forráskódját vagy futtatási bizonyítékait. Az alkalmazás repository-jának címét ebből az útmutatóból nem lehet megállapítani. Ne következtesd ki a GitHub-felhasználónévből, és ne hivatkozz egy feltételezett kódrepository-ra.

A vázlat Next.js, Java, Spring Boot, PostgreSQL, Docker, Git és Jira használatáról ír. Ezek egyelőre szerzői dokumentációs állítások; a tényleges használatot és verziókat a megfelelő forrásokból igazold. Redis és Nginx az egyik fájlban megírandó témaként szerepel: ebből nem következik megvalósításuk.

### A meglévő szövegek célzott ellenőrzése

| Fájl                                          | Feladat a későbbi szerkesztésnél                                                                                                                                                                                                                  |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `absztrakt.md`                                | Ellenőrizd a 150–300 szavas keretet. A fejezetek felsorolása helyett a problémát, módszert és igazolt eredményt foglald össze. A „minden igényt kielégít” és „biztonságos” állításokat határold körül vagy támaszd alá.                           |
| `bevezetes.md`                                | Válaszd külön az általános készletgazdálkodási fogalmakat és a saját rendszer funkcióit. Őrizd meg a megadott személyes motivációt; a „gyors”, „felhasználóbarát” és „integrálható” célokhoz rendelj ellenőrizhető feltételeket.                  |
| `eszkozok-es-modszerek/fejlesztes-kezdete.md` | Válaszd külön a környezetet, a technológiaválasztás indokait és az architektúrát. Az „ide ezeket kell írni” megjegyzést alakítsd konkrét hiányjelöléssé. A konténeres és közvetlen helyi futtatás közötti eltérést konfiguráció alapján tisztázd. |
| `eszkozok-es-modszerek/user-auth.md`          | Ellenőrizd a SALES/MANAGER/ADMIN szerepköröket, az aktiválást, a 30 és 10 perces lejáratot, a jelszószabályokat és a 2FA-folyamatot. A módszertani hátteret válaszd külön a megvalósítás bemutatásától.                                           |

A `user-auth.md` HMAC-SHA256 alapú jelszótárolást állít. Ezt ne fogadd el automatikusan és ne cseréld át bizonyíték nélkül más algoritmusra. Külön ellenőrizd az emailes kód, a rövid életű token és a tartós jelszó feldolgozását: eltérő célú adatok algoritmusai összekeveredhetnek. A „3 karakternél hosszabb ismétlődés” és az `aaa` példa közötti eltérést a validáció alapján tisztázd. A „végtelen próbálkozás” megfogalmazást se értelmezd automatikusan védelmi megoldásként; vizsgáld meg a korlátozásokat és a fiókfelderítés lehetőségét.

## 3. Követelmények és alkalmazásuk

A dolgozat sorrendje a megadott kivonat szerint:

1. Címoldal, a 6.1. melléklet szerinti tartalommal.
2. Mottó vagy ajánlás, opcionálisan, a 6.2. melléklet szerint.
3. Tartalomjegyzék.
4. Kivonat/absztrakt.
5. Bevezetés és célkitűzés.
6. Eszközök/anyagok és módszerek ismertetése.
7. Eredmények bemutatása, elemzése és megvitatása.
8. Következtetések.
9. Köszönetnyilvánítás, opcionálisan.
10. Hivatkozott irodalmak jegyzéke.
11. Rövidítések, ábrák és táblázatok jegyzéke, opcionálisan.
12. Mellékletek, opcionálisan.
13. Nyilatkozat az írásmű eredetiségéről.

A címoldal beleszámít az oldalak számába, de nem kap látható oldalszámot. Tartalma: cím, szerző, témavezető, szükség esetén külső konzulens, kar, intézet, címer, hely és év. A konkrét elrendezést a hivatalos mellékletből kell átvenni. Betűtípust, margót, terjedelmet, sorközt, kötési előírást vagy hivatkozási szabványt ne találj ki.

Az absztrakt 150–300 szavas, önállóan értelmes összefoglaló. Tartalmazza a problémát, a célt, a módszert, a legfontosabb elért eredményt és annak tényleges jelentőségét. Nem tartalmaz ábrát, képet vagy hivatkozást. Végleges változatát az eredmények ismeretében írd meg; számold meg és jelentsd a szavait a munkabeszámolóban. Külön angol absztraktot csak igazolt előírás vagy kérés alapján készíts.

A bevezetésben legyen szakirodalmi háttér, a fejlesztési probléma és a saját munka elhelyezése, a témaválasztás indoka, továbbá külön célkitűzések alfejezet. Fejlesztési dolgozathoz ne találj ki kutatási hipotézist: indokolt esetben fejlesztési kérdések és ellenőrizhető célok is megadhatók.

Az eszközök és módszerek a fejlesztés tárgyát, a használt környezetet, eszközöket és az alkalmazott eljárásokat ismerteti, szükség szerint szakirodalommal. Az eredmények a létrejött megoldást és a tényleges ellenőrzés megállapításait mutatják be. A megvitatás ezek értelmét, más munkákkal való kapcsolatát és a korlátokat tárgyalja. A következtetés a célok teljesülését összegzi, és megalapozott további irányokat jelöl meg.

## 4. Markdown-fejezetstruktúra

Őrizd meg a meglévő fájlneveket és a szerző munkáját. Az alábbi bővítés javasolt munkaszerkezet, nem a már meglévő állomány leírása. Csak az aktuális feladathoz szükséges fájlokat hozd létre. A nagy fejezetek könyvtárba kerülnek, az absztrakt és a meglévő bevezetés a gyökérben maradhat.

```text
AGENTS.md
absztrakt.md
bevezetes.md
tartalomjegyzek.md                     # fejezetsorrend, Word-oldalszámok nélkül
eszkozok-es-modszerek/
    fejlesztes-kezdete.md
    user-auth.md                      # meglévő munkafájl; tartalmát később szétválasztani
    kovetelmenyek-es-ertekeles.md
    architektura-es-adatmodell.md
    tesztelesi-modszerek.md
eredmenyek/
    megvalositott-funkciok.md
    hitelesites-es-jogosultsagkezeles.md
    teszteredmenyek.md
    eredmenyek-megvitatasa.md
kovetkeztetesek/
    osszegzes-es-tovabbfejlesztes.md
irodalomjegyzek.md
mellekletek/                          # ha indokolt
abrak/                                # ha már van tényleges képanyag
munkajegyzetek/                       # nem kerül a dolgozat törzsszövegébe
    bizonyitekok.md
    hianyok-es-kerdesek.md
    forrasellenorzes.md
szakdolgozat.docx
```

A fájlonkénti témákat a megismert kódhoz igazítsd. Az `architektura-es-adatmodell.md` a választott megközelítést és tervezési módszert ismertesse; a ténylegesen elkészült séma és megoldás részletes bemutatása az eredményekhez tartozhat. Ne duplikáld ugyanazt a leírást két fejezetben.

Az eredeti `user-auth.md` áthelyezése vagy felosztása csak indokolt szerkesztési feladat keretében történjen, a tartalom és a hivatkozások megőrzésével. Egy pusztán stilisztikai feladat miatt ne szervezd át a repository-t.

Formázási szabályok:

- UTF-8 kódolás, ékezetes magyar szöveg, olvasható Markdown.
- Egy következetes címsorhierarchia: főfejezet `#`, alfejezet `##`, további bontás `###`. A jelenlegi `##` kezdésű vázlatokat csak érintett szerkesztéskor, az összeszerkesztési tervvel együtt igazítsd ehhez.
- A fejezetszámozást az összeszerkesztési rend vagy a Word stílusai kezeljék; ne legyen kétszeres számozás.
- A fejezetek sorrendjét a tartalomjegyzék vagy fejezetjegyzék rögzítse, ne az ábécérend.
- Képekhez relatív útvonal, érdemi képaláírás, forrás és szövegbeli hivatkozás tartozzon. Nem létező képfájlt ne linkelj be kész ábraként.
- Kódrészlet csak a magyarázathoz szükséges terjedelemben szerepeljen, nyelvjelöléssel és ellenőrzött eredettel. A teljes forráskódot ne másold a dolgozatba.
- Ne töltsd fel a dolgozatot belső státuszokkal, agentbeszámolókkal vagy eszközök belső idézetazonosítóival.

## 5. Forráskód-alapú tényellenőrzés

Minden, a saját rendszer tényleges működésére vonatkozó érdemi állítást ellenőrizz a megfelelő verziójú forráskódban, konfigurációban vagy reprodukálható futtatással. A dokumentáció önmagában nem bizonyítja a működést.

Munkakezdéskor azonosítsd a dokumentáció és az alkalmazáskód repository-ját, ágát és commitját. Külön repository-k esetén mindkét verziót rögzítsd. Helyi, nem commitolt módosításnál ezt is jelezd; ilyenkor a commit önmagában nem írja le az ellenőrzött állapotot.

Ha a kód nem érhető el, olvasd el a kapcsolódó helyi dokumentációt és hivatkozásokat. Ezután kérd el a szükséges kódhelyet vagy hozzáférést, illetve jelöld az érintett állításokat ellenőrizetlenként. Közben a kódtól független szerkesztést folytasd. Ne állítsd, hogy a forráskódot átnézted, ha csak a szakdolgozat vázlatát olvastad.

Az ellenőrzéshez rendeld hozzá az állításnak megfelelő bizonyítékot:

| Állítás               | Vizsgálandó bizonyíték                                                                                                                        |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| Technológia és verzió | Függőségleíró, zárolási fájl, build- vagy futtatási konfiguráció; deklarált és tényleges futó verzió külön kezelve.                           |
| Felhasználói funkció  | Felület, API, üzleti logika és adattárolás érintett útja; szükség szerint futtatás.                                                           |
| Jogosultság           | Szerveroldali hozzáférés-ellenőrzés és ellenőrző teszt. Elrejtett gomb önmagában nem hozzáférés-védelem.                                      |
| Token lejárata        | Létrehozás, tárolás, időellenőrzés, felhasználás és érvénytelenítés. Egy konfigurációs érték még nem bizonyítja a kikényszerítést.            |
| Jelszó és 2FA         | A tényleges kódút, használt könyvtár, paraméterek, titokkezelés és megfelelő tesztek. A „6 számjegy” önmagában nem bizonyít TOTP-használatot. |
| Adatintegritás        | Adatbázis-korlátok, migrációk, tranzakciók és hibakezelés.                                                                                    |
| Teljesítmény          | Dokumentált körülmények között végzett mérés és nyers eredmény.                                                                               |
| Használhatóság        | Előre meghatározott eljárás és tényleges felhasználói vizsgálat, ha ilyen következtetést teszel.                                              |

Kövesd végig a releváns működést, ne csak egy beszédes nevű metódust keress meg. A függőség jelenléte nem igazolja a használatot; egy tesztfájl jelenléte nem igazolja a sikeres futást. 

Kód és dokumentáció eltérésénél rögzítsd az ellentmondást. A dolgozatban a jelenlegi működést és a tervezett működést különítsd el; ne módosítsd az alkalmazást pusztán azért, hogy utólag igaz legyen egy dokumentációs állítás. A tényleges fejlesztési indokhoz a szerző nyilatkozata vagy korabeli döntési feljegyzés szükséges. A kódból legfeljebb a megoldás technikai következményeire lehet következtetni.

## 6. Állítások és bizonyítékok nyilvántartása

Az ellenőrzési nyomvonal a `munkajegyzetek/bizonyitekok.md` fájlba vagy a már létező, azonos célú jegyzetbe kerüljön. Ne hozz létre párhuzamos nyilvántartásokat. A dolgozatban csak a szükséges hivatkozás vagy tömör módszertani közlés jelenjen meg.

Minden lényeges rendszerállításhoz használható minta:

```text
Azonosító: BIZ-001
Állítás: <pontosan mit támasztunk alá>
Érintett fejezet: <fájl és alfejezet>
Jelleg: követelmény | terv | megvalósítás | futtatási eredmény | értelmezés
Állapot: igazolt | részben igazolt | szerzői közlés | ellenőrizetlen | ellentmondásos
Forrás: <repository, commit, relatív fájlút, szimbólum, szükség esetén sor>
Futtatás: <parancs/eljárás, környezet, dátum, eredményfájl; ha volt>
Korlát: <mire nem terjed ki a bizonyíték>
Teendő: <csak ha maradt nyitott kérdés>
```

A kódhelyhez adj commitot és szimbólumnevet; távoli kódhoz lehetőleg commitra rögzített linket. Az „igazolt” a konkrét állításra vonatkozik. A kódban látható algoritmus nem bizonyítja a teljes rendszer biztonságát; egy sikeres integrációs teszt nem bizonyít minden hibafolyamatot.

## 7. Hiányjelölések és bizonytalanság

A hiányt konkrétan nevezd meg. Ne pótold hihető részlettel, és ne rejtsd el magabiztos megfogalmazással. A meglévő szabad formájú szerzői jegyzeteket is alakítsd át követhető jelöléssé, tartalmuk megőrzésével.

Használj kereshető, látható jelöléseket:

```text
[HIÁNY: az alkalmazáskód repository-ja és vizsgálandó commitja]
[ELLENŐRIZENDŐ: a jelszótárolás algoritmusa és paraméterei]
[FORRÁS SZÜKSÉGES: az ERP fogalmának szakirodalmi meghatározása]
[MÉRÉS SZÜKSÉGES: a készletlista válaszideje megadott adatmennyiségnél]
[SZERZŐI PONTOSÍTÁS: a technológiaválasztás tényleges indoka]
[ÁBRA SZÜKSÉGES: ellenőrzött bejelentkezési folyamat, forráskód alapján]
[ELLENTMONDÁS: a szöveg és a validáció eltérő ismétlődési határt ad meg]
```

A jelöléshez tartozzon feloldási feltétel a hiányjegyzékben: milyen adat, forrás vagy ellenőrzés oldja fel, és melyik részt érinti. Feloldani csak a szükséges információ megszerzése és ellenőrzése után lehet. A beadásra kész szövegben ne maradjon ilyen jelölés; a hiányos eredményt szükség esetén szűkebb, igazolható állításra kell cserélni.

## 8. Módszerek, eredmények és értelmezés szétválasztása

| Tartalom                                                             | Helye és nézőpontja                                         |
|----------------------------------------------------------------------|-------------------------------------------------------------|
| Probléma, szakirodalmi háttér, motiváció és cél                      | Bevezetés: miért és mire készült a fejlesztés?              |
| Környezet, technológiaválasztás, tervezési és tesztelési eljárás     | Eszközök és módszerek: hogyan készült és hogyan vizsgáltuk? |
| Elkészült funkció, konkrét kódmegoldás, mért adat és megfigyelt hiba | Eredmények: mi jött létre és mit figyeltünk meg?            |
| Célokhoz viszonyítás, szakirodalmi összevetés és korlát              | Megvitatás: mit jelent és milyen körben érvényes?           |
| Megalapozott végső megállapítás és további irány                     | Következtetések: mire jutott a munka?                       |

Például a jogosultságvizsgálat eseteinek kiválasztása módszer. A tényleges szerveroldali ellenőrzés bemutatása fejlesztési eredmény. A futtatott esetek válaszkódjai teszteredmények. Annak értékelése, hogy ezek milyen jogosultsági célokat fednek le, megvitatás.

Az eredményfejezetben jelezd a részben teljesült vagy meghiúsult célokat is. Ne alkoss utólag sikert biztosító elfogadási küszöböt a már ismert mérési eredményhez.

## 9. Tudományos magyar stílus

Világos, tárgyszerű, természetes magyar prózát írj. Egy bekezdés egy összefüggő gondolatot fejtsen ki: a konkrét állítást kövesse a szükséges magyarázat vagy bizonyíték. Az olvasónak értenie kell, hogyan kapcsolódik a technikai részlet a fejlesztési problémához.

- Váltogasd természetesen a rövid és összetett mondatokat. A mondathossz a gondolatot kövesse, ne mesterséges kvótát.
- Használj pontos, egyszerű igéket: „tárol”, „ellenőriz”, „megjelenít”, „elutasít”, „mér”. A „biztosítja” vagy „optimalizálja” csak akkor indokolt, ha megnevezed a konkrét működést és feltételeket.
- Kerüld a társalgási fordulatokat, szlenget, reklámnyelvet és érzelmi minősítéseket. A „lefejlesztés” helyett rendszerint „fejlesztés”, a „SALES-es” helyett „SALES szerepkörű felhasználó” pontosabb.
- Ne kezdd általános közhelyekkel: „Napjaink rohamosan fejlődő világában…”, „A digitalizáció kiemelkedően fontos…”. A tényleges problémával indíts.
- Ne ismételd sablonosan az „Emellett”, „Fontos megjegyezni”, „Összességében” fordulatokat. Ne zárj minden bekezdést külön összefoglalással.
- Ne erőltesd a hármas felsorolásokat, a párhuzamos mondatszerkezeteket és a retorikai ellentéteket. Szakmailag szükséges felsorolást viszont ne csonkíts stilisztikai okból.
- Először azt mondd el, mi történt és hogyan működik. A „nem X, hanem Y” szerkezetet csak valódi félreértés tisztázására használd.
- Az aktív szerkezet általában világosabb. Ne váltogasd mesterségesen az aktív és passzív alakokat; kerüld a nehézkes „megvalósításra került” típusú halmozást.
- A személyes motivációban és saját döntések leírásában megengedett az egyes szám első személy, a megismert szerzői hanghoz igazítva. Ne alkoss nem létező többes számú kutatócsoportot.
- A megvalósult fejlesztés folyamatáról múlt időben, a vizsgált verzió működéséről jelen időben, a további tervekről feltételes vagy jövőbeli formában írj.
- A „biztonságos”, „gyors”, „modern”, „skálázható”, „felhasználóbarát” jelzőket helyettesítsd pontos tulajdonsággal vagy megadott feltételekhez kötött eredménnyel.
- A „készletgazdálkodási rendszer”, „készletnyilvántartás” és „ERP-lite” jelentését határold körül. A szűkebb készletkezelő alkalmazást ne nevezd teljes vállalatirányítási rendszernek.
- Rövidítést első előforduláskor oldj fel. A termékneveket és kódbeli azonosítókat pontosan írd; magyar szövegben egységesen „kétfaktoros hitelesítés”, „szerepkör”, „jogosultság-ellenőrzés” szerepeljen.

## 10. Hivatkozások és szakirodalom ellenőrzése

Az általános szakmai állításokat szakirodalommal, a saját rendszer tulajdonságait elsődlegesen projektbizonyítékkal támaszd alá. A technológia hivatalos dokumentációja azt bizonyítja, mire képes egy eszköz; a projektkód azt, hogy ebből mit használ az alkalmazás.

Forrásválasztáskor részesítsd előnyben a szakkönyvet, lektorált tanulmányt, szabványt, hivatalos technológiai dokumentációt és elsődleges intézményi forrást. Biztonsági szakmai értékelésnél az aktuális, releváns hivatalos ajánlást ténylegesen olvasd el. Ne rendelj hozzá szabványmegfelelést pusztán egy hasonló megoldás alapján.

Minden új hivatkozásnál:

1. Nyisd meg a forrást, és olvasd el a hivatkozott állítást alátámasztó részt. Keresési találat vagy MI által generált összefoglaló önmagában nem elég.
2. Ellenőrizd a szerzőt vagy szervezetet, címet, kiadást/verziót, megjelenési évet, DOI-t vagy URL-t. Oldalszámot csak ténylegesen látott kiadás alapján adj meg.
3. Jegyezd fel az állításhoz tartozó fejezetet/oldalt, a webes hozzáférés tényleges dátumát és az ellenőrzés állapotát a forrásjegyzetben.
4. Ellenőrizd a közlés hatókörét. Egy keretrendszer előnyeiről szóló oldal nem igazolja, hogy a konkrét alkalmazás gyorsabb más rendszereknél.
5. Tedd a hivatkozást ahhoz a mondathoz vagy bekezdéshez, amelyet valóban alátámaszt.

Ne találj ki bibliográfiai adatot, idézetet, DOI-t, oldalszámot vagy elolvasott forrást. Az URL létezése és a tartalom relevanciája külön ellenőrzés. Fizetőfal vagy elérhetetlen teljes szöveg esetén jelezd, mihez fértél hozzá; ne tulajdoníts a forrásnak nem látott részleteket.

Az idézet legyen pontos és indokoltan rövid, idézőjellel és lelőhellyel. Átfogalmazásnál is kell hivatkozás. Saját fordításnál ezt jelezd. A korábbi beszélgetés és az MI válasza nem helyettesít tudományos forrást.

A hivatkozási rendszert a kari előírás és a meglévő következetes gyakorlat határozza meg. Amíg ez nem ismert, ideiglenes, stabil szerző–év vagy szervezet–cím azonosítóval és teljes ellenőrzött adatokkal dolgozz; ne állítsd, hogy ez a PTE kötelező formátuma. A szövegközi hivatkozások és az irodalomjegyzék kölcsönösen feleljenek meg egymásnak. Az absztrakt hivatkozásmentességét külön ellenőrizd.

## 11. Tesztadatok és mérési eredmények hitelessége

Csak ténylegesen elvégzett vizsgálat eredményét közöld mérési vagy tesztelési eredményként. Soha ne találj ki futási időt, lefedettséget, hibaarányt, résztvevőszámot, felhasználói visszajelzést vagy sikeresen lefutott tesztet.

Az adatok eredetét jelöld: valós üzemi, anonimizált, kézzel készített vagy szintetikusan generált adat. A generált termékek és partnerek nem valódi vállalati minták. A szerzői tapasztalat nem felhasználói kutatás, a bemutatóadat nem éles üzem bizonyítéka. Valós adatoknál rögzítsd a felhasználás jogosultságát, és távolítsd el az azonosítható vagy bizalmas elemeket.

A tesztelés leírásában szerepeljen:

- a vizsgált kódverzió és a futtatás ideje;
- a környezet, a konfiguráció és a releváns erőforrások;
- az adatállomány eredete, mérete, generálási eljárása és reprodukálhatósági magja, ha van;
- a teszteset lépései, bemenete, elvárt kimenete és tényleges kimenete;
- a futtatás eredménye és a napló vagy nyers mérési adat helye;
- a korlátok, például mockok, kihagyott integrációk vagy hiányzó éles környezet.

Különböztesd meg a sikeres, sikertelen, kihagyott, letiltott és környezeti hiba miatt el sem indult teszteket. Egy korábbi CI-futásnál tüntesd fel a hozzá tartozó commitot. Egy részhalmaz sikere alapján ne írd azt, hogy minden teszt sikeres.

Teljesítményvizsgálatnál rögzítsd a terhelést, párhuzamos kéréseket, ismétléseket, bemelegítést, gyorsítótár-állapotot, időmérési határt és az alkalmazott mutatókat. Egyetlen futásból ne képezz általános teljesítménykövetkeztetést. Összehasonlítás csak azonosítható és összevethető feltételekkel értelmezhető.

A témához illő vizsgálati jelöltek: készletbevét és -kivét, raktárközi átadás, mennyiségi határértékek, párhuzamos készletmódosítás, jogosulatlan API-hívás, lejárt vagy ismételten felhasznált aktiváló kód, 2FA-megkerülési kísérlet és felfüggesztett fiók. Ezek javaslatok: csak a megvalósított funkcióhoz rendelt, ténylegesen futtatott eseteket számold eredményként.

## 12. Ábrák, táblázatok és Word-átadás

Minden ábra és táblázat válaszoljon egy konkrét szakmai kérdésre. A saját készítésű folyamatábrának és adatmodellnek is egyeznie kell a megadott kódverzióval. Külső ábránál add meg a forrást, és ellenőrizd a felhasználhatóságot. Ne készíts illusztrációból bizonyítéknak látszó alkalmazásképernyőt.

Hiányzó ábránál adj ábratervet: cím, cél, elvárt tartalom, forrás és elhelyezés. Egy kész képernyőképnél legyen azonosítható az alkalmazás verziója és a bemutatott állapot; titkot, valódi emailcímet, tokent vagy partneradatot ne tegyél a dolgozatba.

A Wordbe helyezéshez tartsd tisztán a címsorokat, képaláírásokat és forrásokat. A végleges oldalszám, automatikus tartalomjegyzék, kereszthivatkozás és ábrajegyzék a Word-dokumentumban ellenőrizendő. A Markdown kész állapota önmagában nem igazolja a végleges dokumentum formai megfelelőségét.

Nyilatkozatot ne írj alá a szerző nevében, és hiányzó adatot ne tölts ki feltételezéssel.

## 13. Codex munkafolyamat

### Munkakezdés

1. Értsd meg az aktuális kérést: új tartalom, stilisztikai javítás, tényellenőrzés, fejezetátrendezés vagy beadás előtti audit szükséges-e.
2. Olvasd el az alkalmazandó agentutasításokat, az érintett fájlokat és a kapcsolódó fejezetrészeket. Ellenőrizd a munkafa állapotát és a már meglévő módosításokat.
3. Azonosítsd a dokumentáció és a kód verzióját, a rendelkezésre álló bizonyítékokat, a nyitott hiányokat és a hiteles szabályzatot.
4. Összetett feladatnál adj rövid munkatervet. Egyszerű, egyértelmű szerkesztésnél haladj közvetlenül.

### Végrehajtás

1. Írás előtt ellenőrizd a szakasz tényállításait. Kódbeli kereséshez célzottan vizsgáld az érintett fájlokat és működési utakat.
2. Csak a kéréshez szükséges fájlokat módosítsd. Őrizd meg a szerző érdemi tartalmát, és ne írd felül más, folyamatban lévő munkáját.
3. A nyitott ténykérdéseket jelöld, az ismert részeket dolgozd ki. Ha egy döntéshez szerzői információ kell, tedd fel a célzott kérdést, és közben folytasd a független munkát.
4. Frissítsd az érintett bizonyíték- és hiányjegyzetet. Strukturális változtatásnál a tartalomjegyzéket és a belső hivatkozásokat is igazítsd.
5. Végezz külön tartalmi és nyelvi átolvasást. Az utóbbi során ne változzon az állítás bizonyossága vagy hatóköre.

### Ellenőrzés

- Olvasd vissza a végleges módosítást a szomszédos részekkel együtt. Keresd az ismétlést, az ellentmondást és a fejezetek közötti hiányzó átvezetést.
- Ellenőrizd a hivatkozásokat, forrásadatokat, kódhelyeket, relatív linkeket, képeket, címsorszinteket és hiányjelöléseket.
- Absztrakt módosításánál számolj szavakat. Mérésre vonatkozó állításnál ellenőrizd a nyers adatot és a számítást.
- Használd a repository már létező, releváns ellenőrző eszközeit. Ne találj ki build- vagy tesztparancsot, és ne telepíts új eszközt pusztán egy egyszerű szövegjavítás kedvéért.
- Dokumentációs javításhoz csak akkor futtass alkalmazástesztet, ha a módosított állítás igazolásához szükséges és a futtatási feltételek adottak.

### Műveleti határok

A feladattal engedélyezett helyi szerkesztést és olvasást önállóan végezd. Távoli commitot, push-t, pull requestet, issue-t vagy egyéb közzétételt csak a felhasználó erre kiterjedő kifejezett engedélyével hozz létre. Egy letölthető fájl elkészítésének kérése nem jelent engedélyt távoli repository-módosításra.

Ne törölj vagy állíts vissza idegen módosítást; ne használj romboló Git-műveletet engedély nélkül. Éles adatbázist, valós levelezést vagy külső szolgáltatást érintő vizsgálatot ne indíts pusztán a dokumentáció ellenőrzéséhez. Szükséges futtatásnál elkülönített tesztkörnyezetet használj, és a környezet korlátait tartsd be.

## 14. Készre jelentési kritériumok

### Egy szerkesztési feladat elkészült, ha

- a kért változtatás a megfelelő fájlokban megtörtént, és a feladat hatókörén belül maradt;
- az új vagy módosított lényeges állításokhoz van megfelelő bizonyíték vagy egyértelmű hiányjelölés;
- a terv, megvalósítás, teszteredmény és értelmezés nem keveredik;
- a források ténylegesen ellenőrzöttek, az ellenőrizetlen tételek státusza látható;
- a magyar szöveg pontos, következetes és természetes, a kapcsolódó részekkel nem ellentmondásos;
- a szükséges tartalmi és szerkezeti ellenőrzések megtörténtek, és az eredményüket őszintén összefoglaltad.

Nyitott tartalmi hiánnyal egy szerkesztési részfeladat lehet kész, de a fejezetet ilyenkor „szerkesztett vázlat, nyitott hiányokkal” állapotban add át. Ne nevezd beadásra késznek.

### Egy fejezet tartalmilag lezárható, ha

- teljesíti a fejezet célját és a hozzá tartozó ellenőrzött intézményi követelményeket;
- a lényeges állítások visszakövethetők, nincs feloldatlan érdemi ellentmondás;
- nincs benne ideiglenes hiányjelölés, szerzői munkajegyzet vagy bizonyítatlan eredmény;
- a hivatkozások, ábra- és táblázatutalások rendezettek;
- a célok és eredmények kapcsolata egyértelmű, a korlátok szerepelnek.

### A teljes dolgozat beadásra késznek csak akkor jelenthető, ha

- minden kötelező egység elkészült a megfelelő sorrendben;
- a kari szabályzat hatálya, a végleges sablon és a formai adatok ellenőrzöttek;
- az absztrakt 150–300 szavas, önálló és hivatkozásmentes;
- az eredmények verzióhoz és bizonyítékhoz kötöttek, a tesztadatok eredete tisztázott;
- nincs nyitott érdemi hiány vagy félrevezető általánosítás;
- a Word-változat tartalma egyezik a jóváhagyott Markdownnal, és a végleges dokumentum vizuális ellenőrzése is megtörtént;
- a címoldal, oldalszámozás, tartalomjegyzék, jegyzékek, hivatkozások és mellékletek ellenőrzöttek;
- a szerző átnézte a végső szöveget és a szükséges nyilatkozatokat, valamint teljesítette az alkalmazandó MI-használati előírásokat.

E feltételek vizsgálatáról számolj be; a tényleges intézményi elfogadást ne garantáld.

## 15. Munkabeszámoló

A feladat végén röviden, magyarul közöld:

1. Mely fájlok változtak és milyen érdemi változás történt.
2. Milyen forráskódot, dokumentációt vagy futtatási eredményt ellenőriztél, melyik verzión.
3. Milyen ellenőrzéseket végeztél és mi lett az eredményük; a nem futtatott vizsgálatot ne jelentsd sikeresnek.
4. Milyen konkrét hiány vagy szerzői döntés maradt, és ez korlátozza-e a lezárhatóságot.
5. Mi az átadott rész állapota: vázlat, ellenőrzött fejezet vagy a teljes feltételrendszer alapján beadásra előkészített változat.

## 16. Az útmutató alapjául szolgáló anyagok

- A szerző „Szakdolgozat struktúrája” című beszélgetésben megadott PTE-kivonata és Markdownból Wordbe történő munkaterve. A hivatalos szabályzat pontos azonosítója és hatálya még tisztázandó.
- [Dokumentációs repository, vizsgált commit](https://github.com/SzRoland13/inventory-management-documentation/tree/92f3d1393c3e4127a88edf4e2a98a01363d263f8): a 2. pontban felsorolt fájlok. A szakdolgozat-vázlat állításai nem tekintendők automatikusan ellenőrzött rendszerállításnak.
- [OpenAI hivatalos útmutató az AGENTS.md használatához](https://learn.chatgpt.com/docs/agent-configuration/agents-md), ellenőrizve: 2026. október 26. A fájl ajánlott helye a repository gyökere, pontos neve `AGENTS.md`. Az útmutatóban javasolt munkajegyzetek projektkonvenciók, nem a Codex kötelező fájljai.

Ez a forráslista az agentútmutató eredetét rögzíti; nem másolandó automatikusan a szakdolgozat irodalomjegyzékébe.

## 17. Funkcióleírások a forráskód alapján

A teljes alkalmazáskód áttekintésekor a már megvalósított funkciókat a `features/` könyvtárban, külön Markdown-fájlokban dokumentáld. A fájlok célja, hogy a működés kódhelyekhez és ellenőrizhető bizonyítékokhoz kötve legyen visszakereshető, majd ezekből később össze lehessen állítani a dolgozat megfelelő fejezeteit. A funkcióleírás nem helyettesíti a dolgozat módszer-, eredmény- és megvitatásfejezeteinek szétválasztását.

A munka kezdetén rögzítsd az alkalmazás repository-ját, ágát és commitját, valamint a dokumentációs repository verzióját. A nem commitolt módosításokat külön jelezd. A kódot funkciónként, a releváns felhasználói vagy API-belépési ponttól az üzleti logikán és adattároláson át kövesd végig. Egy funkció leírásakor a közvetlenül kapcsolódó működéseket is keresd meg, de az önálló funkciókat külön fájlban dokumentáld, és hivatkozz közöttük.

Használd az alábbi sablont; a nem releváns részeket „Nem alkalmazható” jelöléssel töltsd ki, a bizonytalan tényeket pedig hagyd nyitottként, konkrét hiányjelöléssel. Ne következtess a funkció nevéből vagy egyetlen kódrészletből a teljes működésre.

```markdown
# [Funkció neve]

## Rövid leírás
[1–3 mondat arról, mire szolgál a funkció, és ki vagy milyen folyamat használja.]

## Felhasználói folyamat
[Előfeltételek, felhasználói lépések, látható visszajelzések és sikeres kimenet. API-központú funkciónál írd le a hívó folyamatot.]

## Működés részletesen
[Lépésenként kövesd a működést a felülettől vagy API-belépési ponttól az üzleti logikán és adattároláson át. Térj ki a fontos elágazásokra, állapotváltozásokra és mellékhatásokra.]

## Bemenetek és kimenetek
- Bemenetek:
- Sikeres kimenet:
- Hibák és elutasítások:

## Jogosultság és hitelesítés
[Érintett szerepkörök és hitelesítési feltételek. Mutasd meg, hol történik a szerveroldali jogosultság-ellenőrzés.]

## Adatok és invariánsok
[Érintett entitások és mezők, adatbázis-korlátok, tranzakciók, állapot- és mennyiségi szabályok.]

## Kapcsolódó funkciók
- [Másik funkció](masik-funkcio.md) — [a kapcsolat rövid leírása]

## Kódhelyek
| Réteg | Fájl és szimbólum | Szerep |
|---|---|---|
| Felület vagy belépési pont | | |
| API | | |
| Üzleti logika | | |
| Adattárolás | | |

## Ellenőrzési bizonyíték
- Repository / ág / commit:
- Teszt vagy futtatás: [parancs vagy eljárás, környezet, dátum]
- Eredmény: [csak ténylegesen megfigyelt eredményt írj]
- Korlátok: [például nem futtatott tesztek, mockok, hiányzó integrációk]

## Nyitott kérdések és hiányok
- [Konkrét hiányjelölés és annak feloldási feltétele; ha nincs, írd: Nincs ismert nyitott kérdés.]

## Dolgozati felhasználás
[Lehetséges fejezet és a leírás jellege: módszer, megvalósítási eredmény, teszteredmény vagy értelmezés.]
```

A kódban megtalált teszt jelenlétét különböztesd meg a teszt sikeres futásától. A teszt- és futtatási eredményhez add meg a vizsgált commitot, környezetet és elérhető nyers bizonyítékot. Egy konfigurációs érték vagy függőség önmagában nem igazolja annak tényleges használatát vagy a működés kikényszerítését.

A `features/README.md` tartalmazza a funkciók jegyzékét, a hozzájuk tartozó fájlokat és az ellenőrzési állapotot. Állapotként használható: `feltérképezve`, `részben ellenőrzött`, `ellenőrzött`. Az „ellenőrzött” státusz csak az adott fájlban pontosan megfogalmazott állításokra vonatkozik, és a bizonyítékok, nyitott kérdések, valamint korlátok feltüntetése mellett alkalmazható. Ne jelents teljes funkcióleltárt, amíg a kódbázis releváns területeit nem vizsgáltad át.
