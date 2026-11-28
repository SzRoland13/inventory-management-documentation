# Fiókaktiválás és hitelesítés

## Rövid leírás

A hitelesítési folyamat a már létrehozott felhasználói fiók első belépését, jelszóbeállítását, kétfaktoros hitelesítését (2FA), későbbi bejelentkezését és a tokenes munkamenet fenntartását kezeli. A backend Spring Security-vel ellenőrzi a hitelesítést; a böngésző a hozzáférési és frissítési JSON Web Tokeneket (JWT) HTTP-only sütikben kapja meg. A fiók létrehozását és a felhasználói szerepkörök adminisztrációját külön funkcióleírás tárgyalja majd.

## Felhasználói folyamat

### Első belépés és emailkód

1. A felhasználó megadja az emailcímét a bejelentkezés kezdőoldalán. A frontend email-formátumot ellenőriz, majd eltárolja az emailcímet a böngésző `auth-storage` nevű, tartósított Zustand-állapotában, és meghívja a `POST /api/v1/auth/check-first-login` végpontot.
2. Ha a címhez tartozó fiókban még nincs jelszó, a frontend az első belépési oldalra navigál. A felhasználó itt emailkódot kérhet, majd megadhatja a kapott kódot.
3. A backend az emailcímhez tartozó, jelszó nélküli fiókhoz UUID-ből képzett, 32 hexadecimális karakterből álló kódot rendel. A kód lejárati ideje a létrehozástól számított 30 perc. A kódot emailküldésre továbbítja.
4. A kód ellenőrzésekor a backend egyező kódot keres, összeveti a hozzá tartozó emailcímmel és ellenőrzi a lejárati időt. Sikeres egyezés után törli a kód rekordját.
5. Az első belépési felület sikeres kódellenőrzés után a jelszóbeállító oldalra navigál. A frontend és a backend is ellenőrzi a jelszó követelményeit és a két mező egyezését. A backend BCrypt kódolással menti a jelszót, majd `otcSetupComplete` értékét igazra állítja. A backend nem kér a korábbi kódellenőrzésből származó bizonyítékot; ezt a sorrendet jelenleg csak a felület követi (lásd IM-39).

### Jelszavas bejelentkezés és 2FA

1. A felhasználó emailcímmel és jelszóval hívja a `POST /api/v1/auth/login` végpontot. A backend a felhasználónevet a megadott emailcímhez tartozó felhasználóból veszi, majd a Spring Security `AuthenticationManager` segítségével ellenőrzi a jelszót.
2. Sikeres jelszóellenőrzés után a backend ideiglenes bejelentkezési tokent hoz létre Redisben, és visszaadja a tokent, annak lejárati időpontját, valamint a fiók 2FA-állapotát. A Redis TTL alapértelmezése 8 perc; a `REDIS_SESSION_TTL_MINUTES` környezeti változó felülírhatja.
3. A frontend az állapotot a böngésző tartósított `auth-storage` tárolójában őrzi. Beállított 2FA esetén a felhasználó a kódbeviteli oldalra jut; enélkül a beállító oldalra. A két oldal a lejárati visszaszámlálót is megjeleníti.
4. A beállító végpont az emailcím alapján titkot állít elő és ment a felhasználóhoz, majd QR-kód adat URI-t ad vissza. A QR-kód TOTP-kompatibilis hitelesítő alkalmazásba olvasható be.
5. A `POST /api/v1/auth/2fa/login` végpont az emailcímet, az ideiglenes tokent és a hatjegyű kódot együtt kapja meg. A backend ellenőrzi, hogy a Redisben tárolt token emailcíme egyezik-e a kérés emailcímével, majd TOTP-kóddal ellenőrzi a titkot.
6. Sikeres első 2FA-ellenőrzéskor, ha az egyszer használatos kódos beállítási állapot teljesült, a backend engedélyezi a 2FA-t és `ACTIVE` állapotba teszi a fiókot. Ezután hozzáférési és frissítési JWT-t bocsát ki, a tokeneket HTTP-only sütikben küldi, és visszaadja a felhasználó alapadatait.

### Munkamenet-ellenőrzés, frissítés és kilépés

A Next.js proxy a védett és hitelesítési útvonalaknál a backend `check-session` végpontjával ellenőrzi a sütiket. Lejárt hozzáférési token esetén frissítési tokent próbál használni. A hitelesítetlen védett oldalról a bejelentkezés kezdőoldalára irányít; a hitelesített felhasználót a hitelesítési oldalakról az irányítópultra irányítja.

A backend a frissítési token rekordját adatbázisban keresi meg. Lejárt token esetén törli a rekordot és a frissítési sütit; érvényes token esetén új hozzáférési tokent ad, de a vizsgált kód nem cseréli le a frissítési tokent. Kijelentkezéskor törli a megadott frissítési token rekordját, és lejáratja mindkét sütit. A hozzáférési JWT külön visszavonási rekord nélkül, lejáratáig önmagában érvényes marad; minden API-kérésnél a fiók aktuális státuszát is betölti a backend.

## Bemenetek és kimenetek

- Bemenetek: emailcím; első belépéskor emailkód; jelszó és annak megerősítése; bejelentkezéskor jelszó; 2FA esetén emailcím, ideiglenes Redis-token és hatjegyű TOTP-kód; munkamenetfrissítéskor frissítési süti.
- Sikeres kimenet: első belépési emailkód-ellenőrzés; beállított jelszó; ideiglenes bejelentkezési token; 2FA-beállításhoz QR-kód; végleges bejelentkezéskor HTTP-only hozzáférési és frissítési sütik, valamint felhasználói adatok.
- Hibák és elutasítások: ismeretlen emailcím, hibás vagy lejárt kód, már aktivált fiók, hibás jelszó, hiányzó/lejárt ideiglenes token, hibás TOTP-kód, lejárt vagy ismeretlen frissítési token, felfüggesztett fiók.

## Jogosultság és hitelesítés

Az `AuthController` végpontjai a `/check-session` kivételével nyilvánosként szerepelnek a Spring Security útvonal-szabályaiban. A `check-session` `ACTIVE` vagy `SETUP_REQUIRED` státuszt fogad el; minden más API-útvonal csak `ACTIVE` státuszú felhasználónak engedélyezett. A hitelesítési szűrő az access tokent sütiből olvassa ki, ellenőrzi az aláírást és a lejáratot, majd a felhasználói adatbázisból betöltött státusz és szerepkör alapján állítja be a biztonsági kontextust. A felfüggesztett fiók letiltott és zárolt állapotúnak számít.

Az access és refresh sütik `HttpOnly` és `Path=/` attribútumot kapnak; a `Secure` attribútumot környezeti konfiguráció szabályozza. A vizsgált sütikészítő kód nem állít be `SameSite` attribútumot. A JWT-k aláírása HS256 algoritmussal történik; az access- és refresh-token lejáratát kötelező környezeti változók adják meg, ezért ezek konkrét időtartama a vizsgált forrásból önmagában nem állapítható meg.

## Adatok és invariánsok

- A `users` rekord emailcímet, jelszóhash-t, szerepkört, státuszt, 2FA-titkot és két aktivációs állapotjelzőt tárol. A felhasználói entitás a TOTP-titkot `String` mezőként modellezi; az áttekintett bejelentkezési útvonalon nem találtam alkalmazásszintű titkosítást ehhez a mezőhöz.
- Az emailkódot az adatbázis `one_time_codes` rekordja tárolja a felhasználóhoz és lejárati időhöz kötve. Új kód kérése meglévő rekord esetén annak kódját és lejáratát írja felül.
- A jelszavak legalább 8 karakteresek; kis- és nagybetűt, számot és speciális karaktert tartalmaznak; három egymást követő azonos karaktert és négy karakter hosszú növekvő vagy csökkenő ASCII betű-/számsorozatot nem tartalmazhatnak. Ezeket a backend `PasswordValidator` is ellenőrzi, nem kizárólag a frontend.
- A TOTP-kód hatjegyű, SHA-1 alapú, 30 másodperces periódusú, és az ellenőrző egy időlépés eltérést engedélyez.
- Az access és refresh JWT-titok, lejárat és sütibeállítás konfigurációból érkezik. A frissítési token adatbázisban tárolt rekorddal és lejárati dátummal rendelkezik.

## Kapcsolódó funkciók

- Felhasználó-adminisztráció — a fiókok létrehozása, szerepkörbeállítása, felfüggesztése és 2FA-visszaállítása külön kódút; dokumentálása későbbi lépés.
- Levelezés és aszinkron feldolgozás — az első belépési kód emailjének összeállítása és kézbesítése; dokumentálása későbbi lépés.

## Kódhelyek

| Réteg | Fájl és szimbólum | Szerep |
|---|---|---|
| Frontend oldalak | `frontend/src/app/[locale]/(auth)/*/page.tsx` | Bejelentkezési és aktivációs oldalak belépési pontjai. |
| Frontend folyamat | `frontend/src/features/auth/screens/LoginStartScreen.tsx`, `FirstLoginScreen.tsx`, `SetupPasswordScreen.tsx`, `LoginScreen.tsx`, `TwoFaSetupScreen.tsx`, `TwoFaLoginScreen.tsx` | Űrlapok, lépések, navigáció és felhasználói visszajelzés. |
| Frontend API és validáció | `frontend/src/features/auth/services/AuthService.ts`, `queries/authQueries.ts`, `schemas/authSchemas.ts` | Backend-hívások, React Query műveletek, kliensoldali validáció. |
| Frontend session | `frontend/src/proxy.ts`, `features/auth/session/resolveSession.ts`, `routeGroups.ts`, `authStore.ts` | Útvonalcsoportok és proxy-alapú munkamenet-ellenőrzés; a rövid életű token tárolása. |
| Backend HTTP | `backend/.../features/auth/AuthController.java` | Végpontok és cookie-válaszok. |
| Backend folyamat | `backend/.../features/auth/facade/impl/AuthFacadeImpl.java`, `service/impl/AuthServiceImpl.java` | Aktivációs, jelszó-, 2FA-, token- és kijelentkezési folyamatok. |
| Backend biztonság | `backend/.../security/SecurityConfiguration.java`, `AuthenticationFilter.java`, `common/service/CustomUserDetailsService.java` | Útvonal-hozzáférés, JWT-ellenőrzés és fiókstátusz. |
| Tokenek és 2FA | `backend/.../common/service/LoginSessionService.java`, `JwtService.java`, `HttpOnlyCookieService.java`, `TwoFactorAuthService.java` | Redis-ideiglenes token, JWT-k, sütik és TOTP. |
| Adatok | `backend/.../features/user/User.java`, `features/one_time_code/OneTimeCode.java`, `features/refresh_token/RefreshToken.java` | Fiók, emailkód és refresh-token adatszerkezete. |
| Jelszóvalidáció | `backend/.../common/annotation/validator/PasswordValidator.java`, `PasswordsMatchValidator.java` | Backend-oldali szabályok és mezőegyezés. |

## Ellenőrzési bizonyíték

- Repository / ág / commit: frontend `feature/IM-63` @ `07d40bf90140d88df760369994a331bc70893f34`; backend `feature/IM-63` @ `81c7b98f2bbde0093eaf62ba1b52f18724b88f44`; dokumentáció `feature/structure` @ `92f3d1393c3e4127a88edf4e2a98a01363d263f8`.
- Munkafa: a frontendben dokumentumkezelési módosítások vannak; az auth-útvonalak és -modulok nem módosultak. A backendben dokumentumkezelési módosítások, valamint a felhasználók cég szerinti listázásához tartozó, ettől elkülönített módosítások vannak. A PDF-renderer munkafája módosított README-t tartalmaz.
- Futtatás: nem történt. Az authhoz tartozó tesztfájlok jelen vannak, például `AuthControllerTest`, `AuthFacadeImplTest`, `AuthServiceImplTest`, `PasswordValidatorTest`, `LoginSessionServiceTest`, `TwoFactorAuthServiceTest` és `AuthenticationFilterTest`; a sikeres futásuk nincs igazolva.
- Jira: a tervezett képernyő-/API-folyamatokat az [IM-4](https://szaboroland1213.atlassian.net/browse/IM-4)–[IM-18](https://szaboroland1213.atlassian.net/browse/IM-18) jegyekben ellenőriztem. Az aktivációs ellenőrzés hiányára vonatkozó, pontosan egyező [IM-39 hibajegy](https://szaboroland1213.atlassian.net/browse/IM-39) jelenleg `To Do` állapotú; új duplikátum nem készült.
- Korlátok: a leírás statikus kódáttekintésen alapul. A viselkedést nem futtattam, a tesztek eredményéről és a tényleges levelező-/Redis-/adatbázis-környezet állapotáról nincs futtatási bizonyíték.

## Nyitott kérdések és hiányok

- [ELLENŐRIZENDŐ: a jelszóbeállítás ténylegesen megköveteli-e a korábbi emailkód-ellenőrzést — a kódban jelenleg nem látszik a két lépés szerveroldali összekötése; lásd IM-39.]
- [ELLENŐRIZENDŐ: az ismeretlen emailcím bejelentkezési kezdőoldalról eltérő választ kap-e; a Jira ezt az emailcím-felderítés elkerülésével indokolta, a backend jelenleg `findUserByEmailOrThrow` útvonalon hibára fut.]
- [ELLENŐRIZENDŐ: szükséges-e külön kód-újraküldési végpont és felületi művelet; a Jira IM-9 külön újraküldést említ, a jelenlegi végpontlista csak új kód kérését tartalmazza.]
- [ELLENŐRIZENDŐ: a rövid életű Redis-token újrafelhasználhatósága és párhuzamos 2FA-kérések viselkedése; a `consumeSessionToken` jelenleg lekérdez, a törlés a sikeres 2FA-folyamat végén történik.]
- [ELLENŐRIZENDŐ: a TOTP-titok titkosítása tároláskor, a tokenek pontos lejárati értékei és a hitelesítési próbálkozások korlátozása az aktív környezetben.]
- [FUTTATÁS SZÜKSÉGES: az authhoz tartozó automatizált tesztek futási eredménye és a releváns hibautak integrációs ellenőrzése.]

## Dolgozati felhasználás

Az első belépési és hitelesítési folyamat kódbeli felépítése az eszközök és módszerek fejezetében, a jelenlegi végpontok, állapotok és tokenkezelés az eredmények fejezetében mutatható be. A tényleges tesztfuttatások eredményeit külön eredményrészben kell közölni. A Jira-tervtől eltérő működést, a nyitott IM-39 hibát és a statikus áttekintés korlátait a megvitatásban kell értékelni.
