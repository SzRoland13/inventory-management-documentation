# Funkcióleírások

Ez a könyvtár a három alkalmazás-repository `develop` ágán látható funkciókat és keresztmetszeti szolgáltatásokat dokumentálja. A leírások statikus kódáttekintésen alapulnak; a kód vagy a tesztfájl jelenléte nem igazolja a futtatási eredményt. A Jira a fejlesztési szándék forrása, nem bizonyíték a megvalósításra.

## Vizsgált verziók

| Repository | Ág és commit | Munkafa a vizsgálatkor |
|---|---|---|
| Dokumentáció | `feature/structure` @ `02d489821b11c47778a70fdeca7585ec62d114ca` | `features/fiokaktivalas-es-hitelesites.md`, `munkajegyzetek/bizonyitekok.md` és `munkajegyzetek/hianyok-es-kerdesek.md` már tartalmaztak helyi módosításokat; azokat megőriztem és továbbvezettem. |
| Frontend | `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b` | Tiszta munkafa. |
| Backend | `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e` | Tiszta munkafa. |
| PDF-renderer | `develop` @ `082606d06e205ea86b9475cafe3dafdb7c1ad7ed` | A `README.md` helyi módosításokat tartalmazott; a kódvizsgálatot a rögzített commitra alapoztam, a README-t nem írtam át. |

## Funkciójegyzék

| Terület | Kódterület | Dokumentáció | Állapot a vizsgált verzión |
|---|---|---|---|
| Fiókaktiválás, jelszóbeállítás, 2FA és munkamenet | Frontend `auth`; backend `auth`, `one_time_code`, `refresh_token`, `security` | [Fiókaktiválás és hitelesítés](fiokaktivalas-es-hitelesites.md) | A jelszavas belépési és meghívólinkes beállítási folyamat kódútja frissítve; futtatás nem történt. |
| Felhasználó-adminisztráció | Frontend `users`; backend `user` | [Felhasználók és szerepkörök](felhasznalok-es-szerepkorok.md) | Meghívólevél, újraküldés és jelszó-újrabeállítás beépítve a leírásba; lista cégszerinti korlátozása továbbra sem igazolt. |
| Saját felhasználói beállítások | Frontend `settings/user`, `shared/media`; backend `user`, `media_asset` | [Felhasználók és szerepkörök](felhasznalok-es-szerepkorok.md) | Avatar és nyelvváltó dokumentálva; a nyelvválasztás útvonal-/felületi állapotot vált, adatbázisban tárolt preferenciát a vizsgált kód nem mutat. |
| Cégbeállítások, számlázási adatok, pénznem és előtagok | Frontend `settings/company`; backend `company`, `currency`, `document_prefix` | [Cégbeállítások és pénznemek](cegbeallitasok-es-penznemek.md) | Számlázási mezők validációja frissítve. A prefix `POST` Admin-védett, a `GET` nem kap külön Admin annotációt. |
| Terméktörzs és katalógus | Frontend `products`, `categories`, `attributes`, `brands`, `units`; backend megfelelő `features/*` területei | [Terméktörzs és katalógusbeállítások](termektorzs-es-katalogusbeallitasok.md) | A minimális készletszint új termékattribútumként dokumentálva; a teljes listázás lapméret-korlátját külön jeleztük. |
| Partnerek, kapcsolattartók és partneri számlázási adatok | Frontend `partners`; backend `partner`, `contact` | [Partnerek és kapcsolattartók](partnerek-es-kapcsolattartok.md) | Adószám, közösségi adószám, cégjegyzékszám, bankszámlaszám és IBAN felvéve; a szállító/BOTH mezőkövetelménye ellenőrizve. |
| Raktárak | Frontend `warehouses`; backend `warehouse`, `warehouse_address` | [Raktárak kezelése](raktarak-kezelese.md) | A raktárkód korábbi bizonylatpillanatképben való használatának nyitottsága külön marad; futtatás nem történt. |
| Készletek, mozgástörténet és alacsonykészlet-jelzés | Frontend `stocks`, `dashboard`; backend `stock`, `stock_balance`, `stock_movement`, `product` | [Készletek és mozgástörténet](keszletek-es-mozgastortenet.md), [irányítópult](iranyitopult-jelentesek-es-ertekesites.md) | A minimumkészlet-mező és az irányítópult korlátozott, első API-oldalakból képzett alacsonykészlet-listája leírva. |
| Bizonylatok, teljesítés, raktári műveletek, kereskedelmi folyamatok és fájlok | Frontend `documents`; backend `document*`, `document_line*`, `document_activity`, `document_prefix`, `document_sequence` | [Dokumentumkezelési bontás](dokumentumok/README.md) | Mind a négy folyamatleírás újraellenőrizve; a stock count terméksor-felvétele, a hatályos idő szerinti snapshot, a commercial preview és a közvetlen teljesítési preview átvezetve. |
| Médiafeltöltés, előnézet és bélyegképek | Frontend `shared/media`; backend `media_asset`, `media_usage` és aszinkron fogyasztó | [Médiafeltöltés, előnézet és bélyegképek](mediafeltoltes-elonezet-es-belyegkepek.md) | A takarító az eredeti objektum mellett az ismert bélyegképet is törli; futtatás nincs. |
| Irányítópult | Frontend `dashboard`; meglévő termék-, készlet- és bizonylat API-k | [Irányítópult, jelentések és értékesítés](iranyitopult-jelentesek-es-ertekesites.md) | Mutatók és vizualizációk vannak; az adatok kliensoldali, legfeljebb 100 soros oldalakból származnak, nem teljes aggregált jelentésből. |
| Jelentések és értékesítés útvonalai | Frontend app route-konfiguráció | [Irányítópult, jelentések és értékesítés](iranyitopult-jelentesek-es-ertekesites.md) | A `develop` commit eltávolította a route-okat és a képernyőkomponenseket; ezen a verzión külön oldalként nem érhetők el. |
| PDF-előállító szolgáltatás | Külön `pdf-renderer` repository | [PDF-renderelő szolgáltatás](pdf-renderelo-szolgaltatas.md), [dokumentumfájlok és PDF](dokumentumok/fajlok-pdf-es-esemenytortenet.md) | Renderer `develop` változatlan a rögzített committól; README munkafamódosítása a kód bizonyítékát nem írja felül. |
| Levelezés, outbox és aszinkron feldolgozás | Backend `common/mail`, `common/async`, `common/configuration`; média- és dokumentumfogyasztók | [Levelezés és aszinkron feldolgozás](levelezes-es-aszinkron-feldolgozas.md) | Tartós outbox, RabbitMQ-feldolgozás és email-/PDF-/bélyegkép-feladatok statikus kód alapján dokumentálva; a futó infrastruktúra nem vizsgált. |

## Fejlesztési terv és megvalósítás

Korábbi Jira-státuszokra hivatkozó megjegyzések történeti adatok. A jelenlegi fejlesztési tervet csak új Jira-lekérdezéssel szabad aktuálisnak nevezni. Ebben a munkában a `develop` kódállapotát hasonlítottam össze a korábbi feature-leírásokkal; Jira-státuszt nem frissítettem, ezért az ilyen állítások az előző lekérdezés dátumához kötöttek.

## Ellenőrzési határ

A változások statikus forráskód- és konfiguráció-áttekintésen alapulnak. Tesztet, alkalmazást, Chromiumot, levelezést, Redis- vagy RabbitMQ-szolgáltatást nem futtattam, és adatbázis-migrációt nem alkalmaztam. A központi bizonyíték- és hiányjegyzék: [`../munkajegyzetek/bizonyitekok.md`](../munkajegyzetek/bizonyitekok.md) és [`../munkajegyzetek/hianyok-es-kerdesek.md`](../munkajegyzetek/hianyok-es-kerdesek.md).
