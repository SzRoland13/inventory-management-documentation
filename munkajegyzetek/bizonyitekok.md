# Bizonyítéknyilvántartás

## 2026-11-28 — Hiányjegyzék develop ágak szerinti újraellenőrzése

- Dokumentáció: `inventory-management-documentation`, `feature/structure` @ `02d489821b11c47778a70fdeca7585ec62d114ca`.
- Backend: `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`.
- Frontend: `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b`.
- PDF-renderer: `develop` @ `082606d06e205ea86b9475cafe3dafdb7c1ad7ed`; a munkafa `README.md` módosítást tartalmazott, ezért a változatlan forrásfájlokból következtettem.
- Feloldott tételek: H-001 — `PasswordSetupRequest.oneTimeCode` szükséges, az `AuthServiceImpl.handleSetupOfNewPassword` a hash alapján zárolt rekordot és lejáratot ellenőriz, majd a jelszó mentése után törli az egyszer használatos kódot; H-008 — `DocumentPrefixController.update` `@AdminOnly` annotációt kapott; H-010 — `MediaCleanupService.cleanupOrphanedMedia` az eredeti objektum mellett a nem null bélyegkép-útvonalat is törli.
- Elavult flow miatt kivett tétel: H-003 a külön emailkód-újraküldési kérdést a korábbi elsőbelépési folyamathoz kötötte. A jelenlegi flow-t a `LoginScreen` email+jelszó beküldése, illetve a `SetupPasswordScreen` egyszer használatos setup-tokenje határozza meg; a régi IM-9 leírás önmagában nem indokol külön nyitott hiányt.
- H-004 ellenőrzése: a `LoginSessionService.createTemporarySessionWithExpiry` Redis `SET` hívása TTL-t ad a tokennek; az alkalmazás alapértéke 8 perc (`application.yml`), a helyi `.env` ugyanezt állítja. A `consumeSessionToken` Redis `GET`, a sikeres TOTP-folyamat pedig törli a tokent. A TTL lejáratot ad, de az egyszeri felhasználást önmagában nem oldja meg; a hibás/párhuzamos próbák futtatását nem végeztem.
- H-009 státuszának pontosítása: `CompanyController`-ben nincs cég-létrehozó végpont; az `InitialDataSeeder` csak üres céglista esetén hoz létre egy céget; `UserFacadeImpl.registerUser` az aktuális felhasználó cégéhez rendeli az új fiókot. Ezért a vállalatközi média-hozzáférés nem normál alkalmazásfolyamatban elérhető, aktuális hiányként került ki a hiányjegyzékből. A média tulajdonellenőrzése későbbi többcégesség vagy kézi adatbázis-betöltés esetén vizsgálandó. Valós adatbázis többcégességét nem ellenőriztem.
- Fennmaradó korlát: ezek statikus kódellenőrzések; regressziós tesztet/futtatást nem végeztem. H-001 és H-008 kódoldali aggálya feloldódott, de futó hozzáférési folyamatok teljes körű igazolását ez nem jelenti.
- H-012 pontosítása: a frontend develop ágban a dashboard adatlekéréssel, mutatókkal, készletpanelekkel és diagramokkal rendelkezik; a Reports és Sales útvonalak és képernyők a vizsgált commitban már nem szerepelnek. A Jira-státuszok és a mostani kód közötti eltérés rendezéséhez továbbra is szükséges a követelményforrás.
- A `features/` jelenlegi állapotát a három alkalmazás-repository fenti `develop` commitjaival funkcióterületenként összevetettem. Az újonnan dokumentált, korábbi leírásokhoz képest hozzáadott vagy módosult területek: meghívó-tokenes jelszóbeállítás és jelszavas login; felhasználói nyelvváltó; partneri számlázási adatok; termék minimumkészlet; készletfelvétel és hatályos idő szerinti pillanatkép; kereskedelmi és közvetlen teljesítési előnézet; dashboard; tartós aszinkron outbox/email/PDF/bélyegkép-folyamat. A Reports/Sales route-ok eltávolítását is rögzítettem. Részletes fájl- és szimbólumszintű nyomvonal az egyes fejezetekben követhető; ez a leltár statikus kódvizsgálat, nem teljes futási vagy elfogadási teszt.

## BIZ-AUTH-009 — Email-felderítés a jelenlegi jelszavas bejelentkezésben

- Állítás: a frontend a bejelentkezési kéréssel együtt küldi az emailcímet és a jelszót; a backend a nem létező emailcímhez tartozó `NotFoundException`-t és az `AuthenticationException`-t is `auth.invalid-credentials` hibává alakítja.
- Érintett fejezet: `features/fiokaktivalas-es-hitelesites.md`, bejelentkezés.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: frontend `develop` @ `3d8c0e0a19fbd0f67c162ebcac9b47fa3339ba84`; `features/auth/screens/LoginScreen.tsx`, `onSubmit`. Backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`; `features/auth/dto/LoginRequest.java`, `features/auth/AuthController.java`, `features/auth/facade/impl/AuthFacadeImpl.java`, `handleLogin`.
- Futtatás: nem történt.
- Korlát: statikus kódút-ellenőrzés; tényleges HTTP-státusz, választest, lokalizált toast és időzítési különbség összehasonlító futtatása nem történt.
- Megjegyzés: a korábbi BIZ-AUTH-004 a régi `check-first-login` útvonalat és `LoginStartScreen`-t írja le. Az új login flow alapján elavult; nem bizonyíték a jelenlegi bejelentkezési folyamatra.

Ez a munkajegyzet a `features/` funkcióleírások állításait köti a vizsgált forráskódhoz. A forráskód-tények a rögzített commitokon olvasott kódra vonatkoznak; futtatási eredményként egyik sem értelmezhető.

Az alábbi régebbi BIZ-bejegyzések forrásmezője megadja, mely korábbi ágra és commitra vonatkoznak. Ha a forrás nem a fenti 2026-11-28-i `develop` snapshot, akkor az bejegyzés történeti bizonyíték, és nem írja felül a feature-fájlokban rögzített aktuális állapotot. Különösen a korábbi elsőbelépési flow, dashboard, beállításvalidáció, médiatakarítás, termék- és partnermezők leírásai változtak azóta.

## BIZ-AUTH-001 — korábbi emailkódos aktiválási folyamat (történeti)

> Történeti bizonyíték a régi `feature/IM-63` állapotról. A jelenlegi `develop` flow meghívólinkes, hash-elt setup-tokenre épül; ezt a bejegyzést nem szabad jelenlegi működés leírására használni.

- Állítás: első belépéshez a backend UUID-ből képzett emailkódot hoz létre, 30 perces lejárattal; egyező email és kód, valamint érvényes lejárat után törli a rekordot.
- Érintett fejezet: `features/fiokaktivalas-es-hitelesites.md`, „Első belépés és emailkód”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend `feature/IM-63` @ `81c7b98f2bbde0093eaf62ba1b52f18724b88f44`; `features/auth/facade/impl/AuthFacadeImpl.java`, `sendOneTimeCode`, `generateOneTimeCode`, `validateOneTimeCode`.
- Futtatás: nem történt.
- Korlát: a tényleges emailkézbesítés és az adatbázis-futtatás nem ellenőrzött.

## BIZ-AUTH-002 — korábbi emailkódos aktiváláshoz rögzített jelszóvalidáció (történeti)

> A megadott kódhelyek egy régi ágra mutatnak. A jelenlegi állításokat a `features/fiokaktivalas-es-hitelesites.md` és a fenti `develop` snapshot szerint kell kezelni.

- Állítás: a backend legalább nyolc karaktert, kis- és nagybetűt, számot és speciális karaktert követel; tiltja a három egyező szomszédos karaktert és a négy karakteres növekvő/csökkenő ASCII-sorozatot; a tárolás előtt BCrypt-et használ.
- Érintett fejezet: `features/fiokaktivalas-es-hitelesites.md`, „Adatok és invariánsok”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend fenti commit; `common/annotation/validator/PasswordValidator.java`, `features/auth/dto/PasswordSetupRequest.java`, `features/auth/service/impl/AuthServiceImpl.java`, `security/SecurityConfiguration.java`.
- Futtatás: nem történt.
- Korlát: a tesztfájlok jelenléte nem bizonyít sikeres futást.

## BIZ-AUTH-003 — emailkód és jelszóbeállítás közötti hiány

- Állítás: a jelszóbeállító szolgáltatás csak a jelszó hiányát, az `otcSetupComplete` állapotot és a jelszóvalidációt ellenőrzi; nem kér vagy ellenőriz emailkód-ellenőrzésből származó, szerveroldali bizonyítékot.
- Érintett fejezet: `features/fiokaktivalas-es-hitelesites.md`, „Nyitott kérdések és hiányok”.
- Jelleg: megvalósítás.
- Állapot: igazolt a vizsgált kódban; javításra nyitott.
- Forrás: backend fenti commit; `AuthController.handleSetupOfNewPassword`, `AuthServiceImpl.handleSetupOfNewPassword`, `AuthFacadeImpl.validateOneTimeCode`, `SecurityConfiguration.filterChain`.
- Futtatás: nem történt.
- Korlát: statikus kódvizsgálat; az érintett végpontok nyilvánosak a Spring Security útvonal-szabályában. Az elfogadott javítás és annak tesztje még nem készült el.
- Teendő: javítás és regressziós teszt az [IM-39](https://szaboroland1213.atlassian.net/browse/IM-39) hibajegy szerint.

## BIZ-AUTH-004 — ismeretlen emailcím és a tervezett útvonal eltérése

- Állítás: a `check-first-login` csak megtalált felhasználónál ad választ, amelyben az `emailRegistered` értéke igaz; nem létező emailnél a szolgáltatás felhasználóhiány-kivételt dob. A frontend ezt hibaként jelzi, és nem irányítja a felhasználót a jelszavas bejelentkezési oldalra.
- Érintett fejezet: `features/fiokaktivalas-es-hitelesites.md`, „Első belépés és emailkód”.
- Jelleg: megvalósítás.
- Állapot: történeti, az akkori `feature/IM-63` kódra igazolt; a jelenlegi develop login flow-ra elavult.
- Forrás: frontend `feature/IM-63` @ `07d40bf90140d88df760369994a331bc70893f34`; `LoginStartScreen.onSubmit`. Backend `feature/IM-63` @ `81c7b98f2bbde0093eaf62ba1b52f18724b88f44`; `AuthServiceImpl.checkIfFirstLogin`, `UserServiceImpl.findUserByEmailOrThrow`, `CheckFirstLoginResponse`.
- Futtatás: nem történt.
- Korlát: a pontos HTTP-státusz és a felhasználó számára megjelenő lokalizált szöveg futtatással nincs ellenőrizve.
- Megjegyzés: a jelenlegi jelszavas login flow ellenőrzését lásd a BIZ-AUTH-009 bejegyzésben.

## BIZ-AUTH-005 — kétfaktoros hitelesítés paraméterei

- Állítás: a backend TOTP-kódja hatjegyű, SHA-1 alapú, 30 másodperces periódussal és egy periódusnyi megengedett eltéréssel készül/ellenőrződik.
- Érintett fejezet: `features/fiokaktivalas-es-hitelesites.md`, „Adatok és invariánsok”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend fenti commit; `common/service/TwoFactorAuthService.java`.
- Futtatás: nem történt.
- Korlát: nem igazolja a titokkezelés, az authenticator-kliensek vagy a teljes 2FA-folyamat működését.

## BIZ-AUTH-006 — ideiglenes token és lejárat

- Állítás: a jelszóellenőrzés után Redisben emailcímhez kötött UUID-token jön létre; lejáratát a `REDIS_SESSION_TTL_MINUTES` adja, amelynek alkalmazáskonfigurációs alapértelmezése 8 perc.
- Érintett fejezet: `features/fiokaktivalas-es-hitelesites.md`, „Jelszavas bejelentkezés és 2FA”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend fenti commit; `features/auth/facade/impl/AuthFacadeImpl.handleLogin`, `common/service/LoginSessionService.createTemporarySessionWithExpiry`, `src/main/resources/application.yml`.
- Futtatás: nem történt.
- Korlát: a futó környezet változóértékét nem ellenőriztem; a korábbi szerzői vázlat 10 perces állítása e kódból nem igazolható.

## BIZ-AUTH-007 — JWT sütik, frissítés és kilépés

- Állítás: access/refresh JWT-k HS256-tal készülnek; a lejárati értékek konfigurációból jönnek; a refresh token adatbázisban tárolódik; a sütik HTTP-only-k, Secure attribútumuk konfigurálható; frissítéskor új access token készül, kijelentkezéskor a refresh rekord törlődik.
- Érintett fejezet: `features/fiokaktivalas-es-hitelesites.md`, „Munkamenet-ellenőrzés, frissítés és kilépés”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend fenti commit; `AuthFacadeImpl.handleTokenRefresh`, `handleLogout`, `generateTokens`, `JwtService`, `HttpOnlyCookieService`, `AuthController`.
- Futtatás: nem történt.
- Korlát: a helyi vagy telepített környezet titkos beállításait nem olvastam ki; a tokenlejáratok konkrét értékei ezért nyitottak.

## BIZ-AUTH-008 — Jira-terv és hibaelőzmény

- Állítás: az IM-4–IM-18 jegyek írják le az induló emailes, jelszavas és 2FA-folyamatok tervezett lépéseit; az IM-39 már hibajegyként rögzíti, hogy a jelszóbeállítás nincs a kódellenőrzéshez kötve.
- Érintett fejezet: `features/fiokaktivalas-es-hitelesites.md`, „Ellenőrzési bizonyíték”.
- Jelleg: követelmény és nyitott hibajegy.
- Állapot: ellenőrizve Jira-forrásként; nem implementációs bizonyíték.
- Forrás: Jira `IM-4`–`IM-18`, `IM-39`; a `IM-39` állapota a lekérdezéskor `To Do`.
- Futtatás: nem alkalmazható.
- Korlát: a Jira állapota később változhat; a kódbeli működést a rögzített commitok bizonyítják.

## BIZ-USER-001 — Adminisztratív felhasználói végpontok

- Állítás: a létrehozás, módosítás, lista, 2FA-visszaállítás, felfüggesztés, aktiválás és jelszó-visszaállítás végpontjain `@AdminOnly` szerepel; az avatar végponton nem.
- Érintett fejezet: `features/felhasznalok-es-szerepkorok.md`, „Jogosultság és hitelesítés”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend `feature/IM-63` @ `81c7b98f2bbde0093eaf62ba1b52f18724b88f44`; `features/user/UserController.java` és `common/annotation/AdminOnly.java`.
- Futtatás: nem történt.
- Korlát: statikus kódáttekintés; a végpontok futó jogosultsági viselkedése nem tesztelt.

## BIZ-USER-002 — fiók létrehozása és hitelesítési állapotváltás

- Állítás: a regisztrált fiók az aktív adminisztrátor cégét és `SETUP_REQUIRED` státuszt kapja; felfüggesztéskor a jelszó és az aktivációs beállítás törlődik; a jelszó-visszaállítás szintén `SETUP_REQUIRED` státuszt állít be.
- Érintett fejezet: `features/felhasznalok-es-szerepkorok.md`, „Fiók létrehozása és módosítása”, „Lista és fiókműveletek”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend fenti commit; `features/user/facade/impl/UserFacadeImpl.java`, `registerUser`, `suspendUser`, `activateUser`, `resetPassword`, `resetUserPasswordAndAuth`.
- Futtatás: nem történt.
- Korlát: emailértesítés és a hitelesítési folyamatra történő átadás nincs futtatással ellenőrizve.

## BIZ-USER-003 — lista cég szerinti szűrése

- Állítás: a jelenlegi `UserFacadeImpl.getAllUsers()` `userService.findAll()` lekérdezést hív; a munkafában hozzáadott `findAllByCompanyId` metódus nincs bekötve ebbe az útvonalba.
- Érintett fejezet: `features/felhasznalok-es-szerepkorok.md`, „Adatok és invariánsok”.
- Jelleg: megvalósítás.
- Állapot: részben igazolt; az aktuális kódszerkezet ellenőrizve, a tervezett többcéges hatókör nincs szerzővel tisztázva.
- Forrás: backend `feature/IM-63` @ `81c7b98f2bbde0093eaf62ba1b52f18724b88f44`; `features/user/facade/impl/UserFacadeImpl.java`, `getAllUsers`. Helyi, nem commitolt változás: `features/user/service/UserService.java`, `UserServiceImpl.java`, `UserRepository.java`, új `findAllByCompanyId` metódus.
- Futtatás: nem történt.
- Korlát: a kérés üzleti hatóköre és telepítési modellje nem tisztázott; a jegyzet nem állítja, hogy a jelenlegi lista éles adatokat szivárogtat.
- Teendő: tisztázni a cégizolációs követelményt és az új service-metódus bekötésének szándékát.

## BIZ-USER-004 — avatar-végpont hozzáférési útja

- Állítás: az avatar-végpontot a vizsgált controller nem jelöli `@AdminOnly` annotációval; a facade a kérésben kapott felhasználói azonosítóra végez hozzárendelést, és ott nem hasonlítja össze a kérést küldő felhasználót a célfiókkal.
- Érintett fejezet: `features/felhasznalok-es-szerepkorok.md`, „Jogosultság és hitelesítés”.
- Jelleg: megvalósítás.
- Állapot: részben igazolt; a controller/facade útvonalban ellenőrizve, további média/tulajdonosi szabályok nyitottak.
- Forrás: backend fenti commit; `features/user/UserController.java`, `updateAvatar`; `features/user/facade/impl/UserFacadeImpl.java`, `updateAvatar`.
- Futtatás: nem történt.
- Korlát: a médiaeszköz-facade további jogosultságai és a futó API-hozzáférés nem vizsgáltak.
- Teendő: a célfiók- és médiaeszköz-tulajdonosi szabály teljes kódútjának felülvizsgálata.

## BIZ-USER-005 — Jira-terv

- Állítás: az IM-23–IM-25 a felhasználóoldal táblázatát és a fő adminisztratív fiókműveleteket tervezi.
- Érintett fejezet: `features/felhasznalok-es-szerepkorok.md`, „Ellenőrzési bizonyíték”.
- Jelleg: követelmény.
- Állapot: ellenőrizve Jira-forrásként; nem implementációs bizonyíték.
- Forrás: Jira `IM-23`, `IM-24`, `IM-25`.
- Futtatás: nem alkalmazható.
- Korlát: a Jira-leírás nem igazolja a kód szerinti hozzáférést, cégszűrést vagy UI-állapotot.

## BIZ-PDF-001 — hitelesített renderelési végpont

- Állítás: a `POST /api/v1/render` bearer-tokent követel, JSON-kérést fogad, HTML-t és PDF-beállításokat ellenőriz, majd PDF-bájtként válaszol.
- Érintett fejezet: `features/pdf-renderelo-szolgaltatas.md`, „Renderelési kérés”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: `pdf-renderer` `develop` @ `082606d06e205ea86b9475cafe3dafdb7c1ad7ed`; `src/app.ts`, `createHttpApp`, `createApp`; `src/helpers/auth.ts`, `requireBearerToken`.
- Futtatás: nem történt.
- Korlát: a tényleges HTTP-választ és PDF-kimenetet nem ellenőriztem futtatással.

## BIZ-PDF-002 — böngészőkorlátozások és PDF-beállítások

- Állítás: a renderelő JavaScript nélküli böngészőkörnyezetet használ, kérései közül csak `data:` és `about:blank` URL-eket enged, továbbá validálja a formátumot, margókat és fejléc-/láblécbeállításokat.
- Érintett fejezet: `features/pdf-renderelo-szolgaltatas.md`, „Jogosultság és hitelesítés”, „Adatok és invariánsok”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: fenti repository/commit; `src/renderer.ts`, `createRenderer.render`; `src/helpers/pdf-options.ts`, `validatePdfOptions`.
- Futtatás: nem történt.
- Korlát: nem bizonyítja a Chromium izolációját vagy a telepítési környezet védelmét minden támadási helyzetben.

## BIZ-PDF-003 — párhuzamossági, méret- és időkorlátok

- Állítás: az alapértelmezések 4 párhuzamos renderelés, 16 várakozó kérés, 15 másodperces renderhatáridő, 1 MiB JSON-törzs és 10 MiB visszaküldhető PDF; a PDF-méretet a generálás után ellenőrzi.
- Érintett fejezet: `features/pdf-renderelo-szolgaltatas.md`, „Adatok és invariánsok”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: fenti repository/commit; `src/config.ts`, `DEFAULTS`, `loadConfig`; `src/app.ts`; `src/renderer.ts`.
- Futtatás: nem történt.
- Korlát: a környezeti változók felülírhatják az alapértékeket; a maximális PDF-méret nem előzi meg a Chromium generálás közbeni memóriahasználatát.

## BIZ-PDF-004 — Jira-terv és helyi dokumentáció

- Állítás: az IM-83 különálló renderelőszolgáltatást és a backend felé dokumentált API-szerződést ír le; a PDF-renderer README módosított munkafában van.
- Érintett fejezet: `features/pdf-renderelo-szolgaltatas.md`, „Ellenőrzési bizonyíték”.
- Jelleg: követelmény és helyi dokumentációs állapot.
- Állapot: Jira-/git-állapotként ellenőrizve; nem futási bizonyíték.
- Forrás: Jira `IM-83`; `pdf-renderer` `develop` @ `082606d06e205ea86b9475cafe3dafdb7c1ad7ed`, helyi `README.md` módosítás.
- Futtatás: nem alkalmazható.
- Korlát: a `Testing` Jira-állapot, a README leírása és a tesztfájlok jelenléte nem igazol sikeres tesztfutást.

## BIZ-SET-001 — cégadatok és számlázási adatok (korábbi snapshot)

> A `feature/IM-63` hivatkozás és a validáció hiányáról szóló megjegyzés elavult. A jelenlegi `develop` DTO-k és validáció a `features/cegbeallitasok-es-penznemek.md` leírásában szerepel.

- Állítás: a vállalati alapadatok külön, számlázási adatok külön végponton olvashatók/módosíthatók; a módosítások Admin szerepkört igényelnek a controller annotációja szerint.
- Érintett fejezet: `features/cegbeallitasok-es-penznemek.md`, „Backend-adatok és végpontok”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; `features/company/CompanyController.java`, `CompanyFacadeImpl.java` és a kapcsolódó DTO-k.
- Futtatás: nem történt.
- Korlát: a DTO-k és végpontok futó validációja nincs ellenőrizve; a DTO-kon nem találtam Bean Validation annotációt.

## BIZ-SET-002 — vállalati logó, pénznem és bizonylatelőtagok (korábbi snapshot)

> A prefix-végpontok jogosultságáról szóló régi megállapítás nem aktuális: a `POST` Admin-védett, a `GET` nem kap külön Admin annotációt a jelenlegi `develop` kódban.

- Állítás: a logó médiaeszköz-azonosítóval kapcsolódik a vállalathoz; a cég pénznemet választhat a közös pénznemtörzsből; a bizonylatelőtagok cégenként tároltak, alapértelmezésük és részleges konfigurációjuk eltérő lekérdezési ágat követ.
- Érintett fejezet: `features/cegbeallitasok-es-penznemek.md`.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban, a szerepkör-védelem egy részlete nyitott.
- Forrás: backend fenti commit; `CompanyController`, `CompanyFacadeImpl`, `CurrencyController`, `DocumentPrefixController`, `DocumentPrefixServiceImpl`, a számozási szolgáltatások. Frontend `feature/IM-63` @ `d237b0476ba8fbe149926dd1a85dfdacaf4cb8b0`; settings képernyők, cég- és pénznemszolgáltatások.
- Futtatás: nem történt.
- Korlát: a `document_prefix` controllerben nem látható `@AdminOnly`; a globális konfiguráció aktív felhasználót ír elő, külön szerepkör-korlátot nem igazoltam. A logó tulajdonosi ellenőrzését és ürítési folyamatát nem futtattam.

## BIZ-MEDIA-001 — közvetlen objektumtár-feltöltés

- Állítás: a backend a fájlmetaadatot és időkorlátos aláírt PUT URL-t készít elő, a böngésző közvetlenül az objektumtárba tölti fel a bájtokat; a vizsgált backend validáció JPEG/PNG/WebP típusra és legfeljebb 5 MiB méretre korlátoz.
- Érintett fejezet: `features/mediafeltoltes-elonezet-es-belyegkepek.md`, „Feltöltési folyamat”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; `MediaAssetController`, `MediaAssetFacadeImpl`, `MediaUploadInitRequest`. Frontend `feature/IM-63` @ `d237b0476ba8fbe149926dd1a85dfdacaf4cb8b0`; `MediaService.ts`, `ObjectStorageService.ts`.
- Futtatás: nem történt.
- Korlát: nem igazolja a tényleges objektumtár-konfigurációt, az aláírt kérések elfogadását vagy a fájl feltöltésének sikerét.

## BIZ-MEDIA-002 — aszinkron termékkép-bélyegkép

- Állítás: a termékképek bélyegképe outbox-feladatként készül; a kód 128 képpontos maximális méretet, WebP kimenetet és 0,82 minőségi paramétert állít be.
- Érintett fejezet: `features/mediafeltoltes-elonezet-es-belyegkepek.md`, „Bélyegképek előállítása”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend fenti commit; `ProductThumbnailService`, thumbnail outbox worker, `ThumbnailImageProcessor`.
- Futtatás: nem történt.
- Korlát: a queue és a worker tényleges futása, hibás fájlok kezelése és retry-eredménye nincs ellenőrizve.

## BIZ-MEDIA-003 — médiaeszköz törlése és takarítása

- Állítás: a közvetlen törlési út az eredeti és ismert bélyegkép-objektumot, majd a rekordot törli; az ütemezett takarító a 24 óránál régebbi, használat nélküli eszközöket keresi, de az áttekintett kódban a thumbnail útvonal külön törlése nem látható.
- Érintett fejezet: `features/mediafeltoltes-elonezet-es-belyegkepek.md`, „Törlés és takarítás”.
- Jelleg: megvalósítás és kódból levont korlátozott megfigyelés.
- Állapot: részben igazolt; statikus kódáttekintés.
- Forrás: backend fenti commit; `MediaAssetFacadeImpl.deleteAsset`, `MediaCleanupService`, médiahasználat-repository.
- Futtatás: nem történt.
- Korlát: objektumtár- és adatbázismellékhatások nem futtattak; a törlés teljes tranzakciós viselkedése nincs igazolva.

## BIZ-SHELL-001 — korábbi üres irányítópult-, jelentés- és értékesítésoldalak (történeti)

> Ez a frontend `d237b...` állapotára vonatkozó megfigyelés. A jelenlegi dashboard funkcionális; a Reports/Sales route-ok és képernyők törölve lettek. Lásd a `features/iranyitopult-jelentesek-es-ertekesites.md` aktuális leírását.

- Állítás: a három vizsgált frontend képernyő címsort renderel, de a komponensekben nem található lekérdezés vagy felhasználói funkció; a backend `src` területén nem találtam megfelelő önálló domént.
- Érintett fejezet: `features/iranyitopult-jelentesek-es-ertekesites.md`.
- Jelleg: megvalósítási állapot.
- Állapot: igazolt a vizsgált repository- és commitállapotra korlátozva.
- Forrás: frontend `feature/IM-63` @ `d237b0476ba8fbe149926dd1a85dfdacaf4cb8b0`; `DashboardScreen.tsx`, `ReportsScreen.tsx`, `SalesScreen.tsx` és route-ok. Backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; `src` modulok. Jira IM-19–IM-22 kizárólag terv/státuszforrásként.
- Futtatás: nem történt.
- Korlát: nem zárja ki más repository vagy külső rendszer adatforrását; a Jira-státusz nem tesztbizonyíték.

## BIZ-WH-001 — vállalati raktárkezelés

- Állítás: a raktárlista és a módosító műveletek az aktuális vállalathoz kötődnek; létrehozás, módosítás, archiválás és visszaállítás Admin szerepkört igényel.
- Érintett fejezet: `features/raktarak-kezelese.md`, „Működés részletesen”, „Jogosultság és hitelesítés”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend `feature/IM-63` @ `81c7b98f2bbde0093eaf62ba1b52f18724b88f44`; `WarehouseController`, `WarehouseFacadeImpl`, `WarehouseServiceImpl`, `WarehouseRepository`.
- Futtatás: nem történt.
- Korlát: nincs többvállalatos API-futtatási bizonyíték.

## BIZ-WH-002 — raktárarchiválás és karanténraktár

- Állítás: archiváláskor a nem nulla vagy null mennyiségű egyenleg blokkol; a `QUARANTINE` raktár szükség esetén létrejöhet, meglévő archivált példánya pedig automatikusan aktiválódhat.
- Érintett fejezet: `features/raktarak-kezelese.md`, „Működés részletesen”, „Adatok és invariánsok”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend fenti commit; `WarehouseFacadeImpl.archive`, `WarehouseServiceImpl.ensureQuarantineWarehouse`, `StockBalanceRepository.existsNonZeroOrNullQuantityByWarehouseId`, `StockMovementServiceImpl.validateWarehousePosting`.
- Futtatás: nem történt.
- Korlát: archiválás és egyidejű könyvelés viselkedése nincs futtatással ellenőrizve.

## BIZ-STOCK-001 — készletegyenleg olvasási út

- Állítás: a készletegyenleg-lista aktuális vállalatra, aktív termékekre és aktív raktárakra szűr; hiányzó egyenlegsor nulla értékként jelenik meg.
- Érintett fejezet: `features/keszletek-es-mozgastortenet.md`, „Működés részletesen”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend `feature/IM-63` @ `81c7b98f2bbde0093eaf62ba1b52f18724b88f44`; `StockController`, `StockFacadeImpl`, `StockBalanceServiceImpl`, `StockBalanceRepository.findCompanyStockRows`.
- Futtatás: nem történt.
- Korlát: a tényleges adatbázis-lekérdezés és válaszlap nem futott.

## BIZ-STOCK-002 — mozgástörténet időbélyege

- Állítás: a mozgástörténet API `createdAt` mezővel tölti a `date` válaszmezőt, erre alkalmazza a dátumszűrőt, és `createdAt` szerint rendez; az entitás külön `effectiveAt` mezőt tartalmaz.
- Érintett fejezet: `features/keszletek-es-mozgastortenet.md`, „Működés részletesen”, „Adatok és invariánsok”.
- Jelleg: megvalósítás.
- Állapot: igazolt a kódban.
- Forrás: backend fenti commit; `stock_movement/repository/StockMovementRepository.MOVEMENT_SELECT`, `MOVEMENT_ORDER`, dátumszűrő lekérdezések; `StockMovement.effectiveAt`; `StockFacadeImpl.toMovementResponse`.
- Futtatás: nem történt.
- Korlát: a dátummező felhasználói jelentése és az elvárt szűrés üzleti döntése nyitott.

## BIZ-STOCK-003 — Jira-terv és be nem fejezett kiterjesztés

- Állítás: az IM-55/56 az alap, csak olvasási egyenleg- és mozgásnézetet írja le; a nyitott IM-57/58 külön bejövő/kimenő előrejelzést tervez.
- Érintett fejezet: `features/keszletek-es-mozgastortenet.md`, „Ellenőrzési bizonyíték”.
- Jelleg: követelmény.
- Állapot: ellenőrizve Jira-forrásként; nem implementációs bizonyíték.
- Forrás: Jira `IM-55`, `IM-56`, `IM-57`, `IM-58`; IM-57/58 a lekérdezéskor `To Do`.
- Futtatás: nem alkalmazható.
- Korlát: a jegyek státusza idővel változhat, és a feladatleírás nem bizonyít implementációt.

## BIZ-PROD-001 — termék-katalógus kódút

- Állítás: a terméklista, terméklekérés, létrehozás, módosítás, archiválás és visszaállítás az aktuális vállalathoz kötődik; a módosító termékvégpontok `ADMIN` vagy `MANAGER` szerepkört követelnek.
- Érintett fejezet: `features/termektorzs-es-katalogusbeallitasok.md`, „Terméklista és termékadatlap”, „Létrehozás és módosítás”, „Jogosultság és hitelesítés”.
- Jelleg: megvalósítás.
- Állapot: igazolt a vizsgált kódban.
- Forrás: backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; `ProductController`, `ProductManagementFacadeImpl`, `ProductServiceImpl`, `ProductRequest`, `ProductListRequest`. Frontend `feature/IM-63` @ `07d40bf90140d88df760369994a331bc70893f34`; `ProductService`, `ProductFormDialog`, `ProductDetailsScreen`.
- Futtatás: nem történt.
- Korlát: a backend munkafa-diffet a git-státusz parancs környezeti streamhibája miatt nem sikerült megbízhatóan kiolvasni; a commiton felüli módosításokat ez a bejegyzés nem zárja ki. Jogosultságot és adatbázis-viselkedést nem ellenőriztem futtatással.

## BIZ-PROD-002 — termék-katalógus beállításai és képreferenciái

- Állítás: a termékkategóriák, attribútumok, márkák és mértékegységek vállalati kontextushoz kötött beállításokat használnak; a termékhez legfeljebb tíz sorrendezett képreferencia rögzíthető, fájltípus- és méretellenőrzéssel.
- Érintett fejezet: `features/termektorzs-es-katalogusbeallitasok.md`, „Kategóriák, attribútumok, márkák és mértékegységek”, „Képek”, „Adatok és invariánsok”.
- Jelleg: megvalósítás.
- Állapot: igazolt a vizsgált kódban.
- Forrás: backend fenti commit; `BrandFacadeImpl`, `ProductCategoryFacadeImpl`, `ProductAttributeFacadeImpl`, `UnitFacadeImpl`, `ProductManagementFacadeImpl.replaceImages`, `ProductManagementFacadeImpl.isSupportedProductImage`, `ProductManagementFacadeImpl.replaceAssignments`.
- Futtatás: nem történt.
- Korlát: a média feltöltési/tárolási teljes folyamata, a fájl MIME-típus hitelessége és a böngészős működés nincs ebben az ellenőrzésben lefedve. A backend munkafa-diff nem tisztázott.

## BIZ-PROD-003 — Jira termékfeladatok státusza

- Állítás: a termékoldal feladatcsaládja `IM-36`–`IM-38`, a termékképek `IM-50` és a termék készlet-/tevékenységszekciói `IM-49` a Jira-lekérdezéskor `Testing`; az `IM-86` a terméktáblázat thumbnail feladata `To Do` állapotú.
- Érintett fejezet: `features/termektorzs-es-katalogusbeallitasok.md`, „Ellenőrzési bizonyíték és korlátok”.
- Jelleg: követelmény és feladatállapot.
- Állapot: Jira-forrásként ellenőrizve; nem implementációs vagy tesztfuttatási bizonyíték.
- Forrás: Jira `IM-36`, `IM-37`, `IM-38`, `IM-49`, `IM-50`, `IM-86`, lekérdezés dátuma: 2026-11-07.
- Futtatás: nem alkalmazható.
- Korlát: a Jira státusza változhat; a `Testing` címke nem bizonyítja, hogy a teszt sikeresen lefutott.

## BIZ-PARTNER-001 — vállalati partner- és kapcsolattartó-kezelés

- Állítás: a partner- és kapcsolattartó-műveletek az aktuális vállalathoz kapcsolódnak; a partner- és kapcsolattartó-írási végpontok `ADMIN` szerepkört követelnek, az archiválás pedig logikai törlés.
- Érintett fejezet: `features/partnerek-es-kapcsolattartok.md`, „Partner módosítása és archiválása”, „Kapcsolattartók és címek”, „Jogosultság és vállalati hatókör”.
- Jelleg: megvalósítás.
- Állapot: igazolt a vizsgált kódban.
- Forrás: backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; `PartnerController`, `PartnerFacadeImpl`, `PartnerServiceImpl`, `PartnerRepository`, `ContactServiceImpl`, `ContactRepository`, `Partner`, `Contact`, `PartnerRequest`, `ContactRequest`. Frontend `feature/IM-63` @ `d237b0476ba8fbe149926dd1a85dfdacaf4cb8b0`; `PartnersScreen`, `PartnerService`, `partnerQueries`, `PartnerContactsDialog`, `PartnerFormDialog`, `ContactFormDialog`.
- Futtatás: nem történt.
- Korlát: jogosultság, adatbázis-integritás és felületi viselkedés nem került futtatással ellenőrzésre. Jira `Testing` státusza nem teszteredmény.

## BIZ-DOC-001 — dokumentumfeature bontása és Jira-terv

- Állítás: a dokumentumkezelési munkacsomagok a megbízható dokumentum-alapfolyamatot, a raktári műveleteket és a kereskedelmi kiegészítést külön Release 1–3 részekre bontják; a kereskedelmi számlák, jóváírások és jóváhagyási alfeladatok `To Do` állapotúak voltak a lekérdezéskor.
- Érintett fejezet: `features/dokumentumok/README.md`.
- Jelleg: követelmény és Jira-állapot.
- Állapot: Jira-forrásként ellenőrizve; nem implementációs bizonyíték.
- Forrás: Jira `IM-59`–`IM-63`, `IM-64`–`IM-81`; különösen `IM-59`, `IM-62`, `IM-63` leírásai és alfeladatai; lekérdezés dátuma: 2026-11-07.
- Futtatás: nem alkalmazható.
- Korlát: a státuszok idővel változhatnak; a Jira-leírások egy része eltérhet a jelenlegi kódtól. A funkcióleírásokhoz kódellenőrzés szükséges.

## BIZ-DOC-002 — dokumentum-piszkozat és rendelésteljesítés

- Állítás: a beszerzési és értékesítési rendelés megerősítése elkülönül a fizikai átvételtől és kiszállítástól; a teljesítési allokációk és indokolt maradéklezárás a rendelés sorain követhetők.
- Érintett fejezet: `features/dokumentumok/alapfolyamatok-es-teljesites.md`.
- Jelleg: megvalósítás.
- Állapot: igazolt a vizsgált kódban.
- Forrás: backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; `DocumentController`, `DocumentWorkflowFacadeImpl`, `DocumentDraftWorkflowService`, `DocumentFulfillmentWorkflowService`, `DocumentWorkflowAccessService`, `DocumentWorkflowWriterService`, `Document`.
- Futtatás: nem történt.
- Korlát: a `DocumentWorkflowFacadeImpl.list` a cég összes dokumentumát memóriába tölti és ott szűri/lapozza; a teljesítési és idempotencia-útvonalak nem futottak. A `Testing` Jira-státusz nem igazolja az elfogadási esetek sikerét.

## BIZ-DOC-003 — dokumentumfájlok és PDF-feladat

- Állítás: a dokumentumhoz feltöltött fájl médiaobjektumként kapcsolódik; a PDF-generálás nyelv- és státuszellenőrzés után outbox/üzenetsor-folyamatba kerül, a próbálkozások státuszát és hibáját rekord őrzi.
- Érintett fejezet: `features/dokumentumok/fajlok-pdf-es-esemenytortenet.md`.
- Jelleg: megvalósítás.
- Állapot: részben igazolt a kódban.
- Forrás: backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; `DocumentFileWorkflowService`, `DocumentPdfJobConsumer`, `DocumentPdfFactory`, `DocumentFile`, `DocumentActivityServiceImpl`.
- Futtatás: nem történt.
- Korlát: a frontend folyamat, objektumtár, outbox-dispatch és renderer-integráció futásban nem ellenőrzött; feltöltés méretkorlátja ebben a kódútban nem igazolt.

## BIZ-DOC-004 — raktári műveletek dokumentumfolyamatai

- Állítás: a kód külön átadási feladást/átvételt, tranzitfeloldást, fizikai visszárut, karantén-feloldást, cserekiszállítást, készletleltárat és könyvelt bizonylat korrekciót kezel.
- Érintett fejezet: `features/dokumentumok/raktari-muveletek.md`.
- Jelleg: megvalósítás.
- Állapot: részben igazolt a kódban.
- Forrás: backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; `DocumentController`, `WarehouseOperationCommandService`, `WarehouseOperationPreviewService`, `WarehouseTransferPreviewService`, `WarehouseOperationRecordService`, `WarehouseOperationSupportService`.
- Futtatás: nem történt.
- Korlát: tranzakciós, párhuzamossági, leltár-újraszámítási és készletegyenleg-hatások futtatásban nem ellenőrzöttek. Jira `Testing` állapota nem teszteredmény.

## BIZ-DOC-005 — kereskedelmi számlázás és Jira-eltérés

- Állítás: a vizsgált kódban léteznek szállítói számla, vevői számla, pénzügyi jóváírás, eltérésjóváhagyás/visszautasítás, véglegesítés és rendezésfelelős-választás folyamatai; ugyanakkor ezek Jira-alfeladatai `To Do` állapotúak voltak.
- Érintett fejezet: `features/dokumentumok/kereskedelmi-bizonylatok-es-egyeztetes.md`.
- Jelleg: megvalósítás és Jira-állapot.
- Állapot: a kódút és a Jira-státusz külön igazolt; a funkciókészültség nincs igazolva.
- Forrás: backend `feature/IM-63` @ `b4f7c883f4ee30cb9516cf6d5a2ecfea0e3ef058`; `CommercialDocumentWorkflowService`, `DocumentController`; frontend `feature/IM-63` @ `d237b0476ba8fbe149926dd1a85dfdacaf4cb8b0`; `CommercialDocumentDialog`, `DocumentDetailsDialog`, `DocumentService`. Jira `IM-63`, `IM-66`–`IM-67`, `IM-76`–`IM-79`, lekérdezés: 2026-11-07.
- Futtatás: nem történt.
- Korlát: hiányzik az elfogadási tesztek futtatása; Jira leírás/státusz és kód közti eltérést a szerzőnek kell rendeznie a projekttervben.
