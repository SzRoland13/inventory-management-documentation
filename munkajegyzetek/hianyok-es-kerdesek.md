# Hiányok és kérdések

## H-004 — A rövid életű 2FA-token az ellenőrzés előtt újra felhasználható

- Jelölés: `[ELLENŐRIZENDŐ: hibás vagy párhuzamos 2FA-próbák esetén is felhasználható-e ugyanaz a token a lejáratáig]`
- Érintett rész: `features/fiokaktivalas-es-hitelesites.md`, kétfaktoros bejelentkezés.
- Megfigyelés: a backend a belépés első lépése után Redisben tárol egy rövid életű tokent TTL-lel. A 2FA-végpont `GET` művelettel olvassa ki; hibás kód esetén a token törlése nem látható, sikeres hitelesítés után viszont törli. A vizsgált útvonalon próbálkozáskorlátozást sem találtam. A token az alkalmazás alapbeállítása szerint 8 percig él.
- Jelentőség és korlát: az ismételt kódpróbálkozás lehetősége kockázatot jelenthet, különösen, ha a tokent illetéktelen megszerzi. Kódvizsgálat alapján nem állítom, hogy a kockázat futó rendszerben kihasználható; a hibás és párhuzamos próbákat nem futtattam.
- Feloldás feltétele: csak akkor szükséges, ha a dolgozat értékeli a 2FA-védelem erejét. Ilyenkor a kísérleteket és a próbálkozáskorlátozás viselkedését elkülönített tesztkörnyezetben kell ellenőrizni.

## H-013 — TOTP-titok és hitelesítési kísérletek védelme

- Jelölés: `[ELLENŐRIZENDŐ: a TOTP-titok aktív telepítésben használt titkosítása és kulcskezelése; a vizsgált entitásban szöveges mező.]`
- Érintett rész: `features/fiokaktivalas-es-hitelesites.md`, 2FA és adatok.
- Megfigyelés: a titok mezője szöveges, az áttekintett tárolási útban alkalmazásszintű titkosítás nem látható. A login/2FA útvonal kódbeli próbálkozáskorlátozása és ennek aktív környezeti viselkedése nincs futtatással igazolva.
- Feloldás feltétele: a titokkezelési konfiguráció és a teljes tárolási/kiolvasási kódút ellenőrzése; izolált tesztben a sikertelen és ismételt hitelesítési próbák megvizsgálása.

## H-014 — Felhasználólista, avatar-módosítás és API-validáció

- Jelölés: `[ELLENŐRIZENDŐ: a felhasználólista cég szerinti korlátozásának követelménye; az avatar-végpont célfiók- és médiaeszköz-tulajdonosi szabálya; a módosító kérés validációja.]`
- Érintett rész: `features/felhasznalok-es-szerepkorok.md`, hozzáférés és adatmodell.
- Megfigyelés: a `getAllUsers()` jelenleg `findAll()` hívást használ. Az avatar-végpont nem kapott `@AdminOnly` annotációt; a facade a kérésben megadott felhasználóazonosítót dolgozza fel. A `PUT /{id}` controller metóduson nincs `@Valid`.
- Feloldás feltétele: a lista üzleti hatókörének és az avatar-jogosultság követelményének szerzői/meghatározó forrásból való tisztázása, a teljes médiahasználati kódút áttekintése, majd célzott hozzáférési és validációs ellenőrzés.

## H-015 — Készletmozgás dátuma és előrejelzési igény

- Jelölés: `[ELLENŐRIZENDŐ: a mozgástörténet dátumának üzleti jelentése, a mennyiségkerekítés elfogadott szabálya és az IM-57/IM-58 előrejelzési igény aktuális állapota.]`
- Érintett rész: `features/keszletek-es-mozgastortenet.md`.
- Megfigyelés: a lista `createdAt` alapján szűr és rendez, noha a rekord `effectiveAt` időt is tárol. A fő/másodlagos egység átszámítását a kód tartalmazza, de futtatási adatok nincsenek. Az előrejelzési jegyek utolsó ismert Jira-státusza 2026-11-07-én `To Do` volt.
- Feloldás feltétele: a dátum és egységszabály követelményének szerzői vagy üzleti forrása, az aktuális Jira-állapot ellenőrzése, majd határértékes/dátumos futtatási esetek rögzítése.

## H-016 — Raktárarchiválás és műveletek párhuzamossága

- Jelölés: `[ELLENŐRIZENDŐ: archivált raktár szerkeszthetőségének üzleti szabálya és a könyveléssel versengő archiválás működése.]`
- Érintett rész: `features/raktarak-kezelese.md`.
- Megfigyelés: az aktuális update kód nem zárja ki külön az archivált státuszt; archiválás és készletmódosítás zárolás melletti versenyét nem futtattam. A karanténraktár automatikus név-/kódütközési szabálya szintén üzleti döntés.
- Feloldás feltétele: a szerkeszthetőségi és elnevezési követelmény tisztázása, majd tranzakciós versenyhelyzetek izolált adatbázis-teszttel történő ellenőrzése.

## H-017 — PDF és aszinkron integráció telepítési bizonyítéka

- Jelölés: `[FUTTATÁS SZÜKSÉGES: renderer-, backend-, RabbitMQ- és email-hibautak eredménye.]` `[ELLENŐRIZENDŐ: telepített token-egyezés és erőforráskorlátok.]`
- Érintett rész: `features/pdf-renderelo-szolgaltatas.md`, `features/dokumentumok/fajlok-pdf-es-esemenytortenet.md`, `features/levelezes-es-aszinkron-feldolgozas.md`.
- Megfigyelés: a backend és renderer kódja integrációs útvonalat tartalmaz, de futtatás nem történt. A backend renderer-token konfigurációja lehet üres, és a Dockerfile önmagában nem állít CPU-/memóriakorlátot.
- Feloldás feltétele: a célkonfigurációból titokértékek felfedése nélkül igazolni kell a token beállítását/egyezését és a konténer erőforráskorlátait; elkülönített környezetben rögzíteni kell a renderelés, broker-kiesés, SMTP-hiba, újrapróbálás és végleges hiba teszteredményét.
