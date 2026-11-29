# Fiókaktiválás és hitelesítés

## Rövid leírás

A hitelesítési folyamat a meghívott felhasználói fiók jelszóbeállítását, kétfaktoros hitelesítését (2FA), későbbi bejelentkezését és a tokenes munkamenet fenntartását kezeli. A backend Spring Security-vel ellenőrzi a hitelesítést; a böngésző a hozzáférési és frissítési JSON Web Tokeneket (JWT) HTTP-only sütikben kapja meg. A fiók létrehozását és a meghívók adminisztrációját a [felhasználó-adminisztrációs leírás](felhasznalok-es-szerepkorok.md) tárgyalja.

## Felhasználói folyamat

### Meghívólink és jelszóbeállítás

1. Az adminisztrátor új felhasználót hoz létre, vagy jelszó-visszaállítást/aktiválást kezdeményez. A backend 32 hexadecimális karakteres, véletlen meghívó tokent készít, a SHA-256 lenyomatát tárolja, a nyers tokent pedig a felhasználó nyelvi környezetében összeállított emailben küldi ki.
2. A meghívó a `/setup-password?setupToken=…` útvonalra mutat. A token 30 percig érvényes. A frontend beolvassa, majd eltávolítja az URL-ből, mielőtt a felhasználó megadja és megerősíti a jelszót.
3. A `POST /api/v1/auth/setup-password` kérés a tokent és a két jelszómezőt küldi. A backend SHA-256 lenyomat alapján zárolt rekordot keres, ellenőrzi a lejáratot, hogy a jelszó még nincs beállítva, és hogy a korábbi setupállapot nem teljesült. Ezután BCrypttel kódolja a jelszót, beállítja az `otcSetupComplete` mezőt, majd törli az egyszer használatos rekordot.
4. A vizsgált `PasswordSetupRequest` backend-validációja és a `PasswordValidator` szabályai irányadók; a részletes jelszószabályokat az „Adatok és invariánsok” rész rögzíti. A beállítás után a felhasználó a bejelentkezési oldalra kerül.

### Jelszavas bejelentkezés és 2FA

1. A felhasználó emailcímmel és jelszóval hívja a `POST /api/v1/auth/login` végpontot. A backend a felhasználónevet a megadott emailcímhez tartozó felhasználóból veszi, majd a Spring Security `AuthenticationManager` segítségével ellenőrzi a jelszót. A nem létező emailcím és a hibás jelszó a vizsgált facade-ban azonos `INVALID_CREDENTIALS` alkalmazáshibára fut.
2. Sikeres jelszóellenőrzés után a backend ideiglenes bejelentkezési tokent hoz létre Redisben, és visszaadja a tokent, annak lejárati időpontját, valamint a fiók 2FA-állapotát. A Redis TTL alapértelmezése 8 perc; a `REDIS_SESSION_TTL_MINUTES` környezeti változó felülírhatja.
3. A frontend az állapotot a böngésző tartósított `auth-storage` tárolójában őrzi. Beállított 2FA esetén a felhasználó a kódbeviteli oldalra jut; enélkül a beállító oldalra. A két oldal a lejárati visszaszámlálót is megjeleníti.
4. A beállító végpont az emailcím alapján titkot állít elő és ment a felhasználóhoz, majd QR-kód adat URI-t ad vissza. A QR-kód TOTP-kompatibilis hitelesítő alkalmazásba olvasható be.
5. A `POST /api/v1/auth/2fa/login` végpont az emailcímet, az ideiglenes tokent és a hatjegyű kódot együtt kapja meg. A backend ellenőrzi, hogy a Redisben tárolt token emailcíme egyezik-e a kérés emailcímével, majd TOTP-kóddal ellenőrzi a titkot.
6. Sikeres első 2FA-ellenőrzéskor, ha az egyszer használatos kódos beállítási állapot teljesült, a backend engedélyezi a 2FA-t és `ACTIVE` állapotba teszi a fiókot. Ezután hozzáférési és frissítési JWT-t bocsát ki, a tokeneket HTTP-only sütikben küldi, és visszaadja a felhasználó alapadatait.

### Munkamenet-ellenőrzés, frissítés és kilépés

A Next.js proxy a védett és hitelesítési útvonalaknál a backend `check-session` végpontjával ellenőrzi a sütiket. Lejárt hozzáférési token esetén frissítési tokent próbál használni. A hitelesítetlen védett oldalról a bejelentkezés kezdőoldalára irányít; a hitelesített felhasználót a hitelesítési oldalakról az irányítópultra irányítja.

A backend a frissítési token rekordját adatbázisban keresi meg. Lejárt token esetén törli a rekordot és a frissítési sütit; érvényes token esetén új hozzáférési tokent ad, de a vizsgált kód nem cseréli le a frissítési tokent. Kijelentkezéskor törli a megadott frissítési token rekordját, és lejáratja mindkét sütit. A hozzáférési JWT külön visszavonási rekord nélkül, lejáratáig önmagában érvényes marad; minden API-kérésnél a fiók aktuális státuszát is betölti a backend.

## Bemenetek és kimenetek

- Bemenetek: meghívó token, jelszó és megerősítése; bejelentkezéskor emailcím és jelszó; 2FA esetén emailcím, ideiglenes Redis-token és hatjegyű TOTP-kód; munkamenetfrissítéskor frissítési süti.
- Sikeres kimenet: beállított jelszó; ideiglenes bejelentkezési token; 2FA-beállításhoz QR-kód; végleges bejelentkezéskor HTTP-only hozzáférési és frissítési sütik, valamint felhasználói adatok.
- Hibák és elutasítások: hiányzó, hibás vagy lejárt meghívó token, már beállított fiók, hibás jelszó, hiányzó/lejárt ideiglenes token, hibás TOTP-kód, lejárt vagy ismeretlen frissítési token, felfüggesztett fiók.

## Jogosultság és hitelesítés

Az `AuthController` végpontjai a `/check-session` kivételével nyilvánosként szerepelnek a Spring Security útvonal-szabályaiban. A `check-session` `ACTIVE` vagy `SETUP_REQUIRED` státuszt fogad el; minden más API-útvonal csak `ACTIVE` státuszú felhasználónak engedélyezett. A hitelesítési szűrő az access tokent sütiből olvassa ki, ellenőrzi az aláírást és a lejáratot, majd a felhasználói adatbázisból betöltött státusz és szerepkör alapján állítja be a biztonsági kontextust. A felfüggesztett fiók letiltott és zárolt állapotúnak számít.

Az access és refresh sütik `HttpOnly` és `Path=/` attribútumot kapnak; a `Secure` attribútumot környezeti konfiguráció szabályozza. A vizsgált sütikészítő kód nem állít be `SameSite` attribútumot. A JWT-k aláírása HS256 algoritmussal történik; az access- és refresh-token lejáratát kötelező környezeti változók adják meg, ezért ezek konkrét időtartama a vizsgált forrásból önmagában nem állapítható meg.

## Adatok és invariánsok

- A `users` rekord emailcímet, jelszóhash-t, szerepkört, státuszt, 2FA-titkot és setupállapotot tárol. A felhasználói entitás a TOTP-titkot `String` mezőként modellezi; az áttekintett bejelentkezési útvonalon nem találtam alkalmazásszintű titkosítást ehhez a mezőhöz.
- A meghívó nyers tokenje nem kerül adatbázisba: a `one_time_codes` rekord a SHA-256 hexadecimális lenyomatát, felhasználót és lejárati időt tárol. A sikeres jelszóbeállítás a rekordot törli; új meghívó küldésekor a korábbi felhasználói kódrekordot törlik és új tokent hoznak létre.
- A jelszavak legalább 8 karakteresek; kis- és nagybetűt, számot és speciális karaktert tartalmaznak; három egymást követő azonos karaktert és négy karakter hosszú növekvő vagy csökkenő ASCII betű-/számsorozatot nem tartalmazhatnak. Ezeket a backend `PasswordValidator` is ellenőrzi, nem kizárólag a frontend.
- A TOTP-kód hatjegyű, SHA-1 alapú, 30 másodperces periódusú, és az ellenőrző egy időlépés eltérést engedélyez.
- Az access és refresh JWT-titok, lejárat és sütibeállítás konfigurációból érkezik. A frissítési token adatbázisban tárolt rekorddal és lejárati dátummal rendelkezik.

## Kapcsolódó funkciók

- [Felhasználó-adminisztráció](felhasznalok-es-szerepkorok.md) — fiókok létrehozása, meghívó újraküldése, felfüggesztése és jelszó-/2FA-visszaállítása.
- [Levelezés és aszinkron feldolgozás](levelezes-es-aszinkron-feldolgozas.md) — a meghívó email összeállítása és sorba állítása.

## Kódhelyek

| Réteg | Fájl és szimbólum | Szerep |
|---|---|---|
| Frontend oldalak | `frontend/src/app/[locale]/(auth)/*/page.tsx` | Bejelentkezési és aktivációs oldalak belépési pontjai. |
| Frontend folyamat | `frontend/src/features/auth/screens/SetupPasswordScreen.tsx`, `LoginScreen.tsx`, `TwoFaSetupScreen.tsx`, `TwoFaLoginScreen.tsx` | Meghívó tokenes jelszóbeállítás, bejelentkezés és kétfaktoros lépések. |
| Frontend API és validáció | `frontend/src/features/auth/services/AuthService.ts`, `queries/authQueries.ts`, `schemas/authSchemas.ts` | Backend-hívások, React Query műveletek, kliensoldali validáció. |
| Frontend session | `frontend/src/proxy.ts`, `features/auth/session/resolveSession.ts`, `routeGroups.ts`, `authStore.ts` | Útvonalcsoportok és proxy-alapú munkamenet-ellenőrzés; a rövid életű token tárolása. |
| Backend HTTP | `backend/.../features/auth/AuthController.java` | Végpontok és cookie-válaszok. |
| Backend folyamat | `backend/.../features/auth/facade/impl/AuthFacadeImpl.java`, `service/impl/AuthServiceImpl.java` | Jelszóbeállítás, bejelentkezés, 2FA, token- és kijelentkezési folyamatok. |
| Backend biztonság | `backend/.../security/SecurityConfiguration.java`, `AuthenticationFilter.java`, `common/service/CustomUserDetailsService.java` | Útvonal-hozzáférés, JWT-ellenőrzés és fiókstátusz. |
| Tokenek és 2FA | `backend/.../common/service/LoginSessionService.java`, `JwtService.java`, `HttpOnlyCookieService.java`, `TwoFactorAuthService.java` | Redis-ideiglenes token, JWT-k, sütik és TOTP. |
| Adatok és tokenek | `backend/.../features/user/User.java`, `features/one_time_code/OneTimeCode.java`, `OneTimeCodeTokens.java`, `features/refresh_token/RefreshToken.java` | Fiók, hash-elt setup-token és refresh-token adatszerkezete. |
| Jelszóvalidáció | `backend/.../common/annotation/validator/PasswordValidator.java`, `PasswordsMatchValidator.java` | Backend-oldali szabályok és mezőegyezés. |

## Ellenőrzési bizonyíték

- Repository / ág / commit: frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b`; backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`.
- Statikus kódút: frontend `LoginScreen`, `SetupPasswordScreen`, `AuthService`; backend `AuthController`, `AuthFacadeImpl`, `AuthServiceImpl`, `OneTimeCodeTokens`, `UserFacadeImpl` és a beállítási/token rekordok. A vizsgálat a régi emailkód-ellenőrző képernyőket és endpointokat eltávolító fejlesztést is figyelembe vette.
- Futtatás: nem történt. Az authhoz tartozó backend tesztfájlok jelen vannak, de sikeres futásuk nincs igazolva.
- Korlát: a tokenek kiküldését, lejáratát és fogyasztását, a bejelentkezési hibaválaszokat, valamint a Redis-, email- és adatbázis-integrációt nem ellenőriztem futó környezetben.

## Nyitott kérdések és hiányok

- [ELLENŐRIZENDŐ: a TOTP-titok aktív telepítésben használt titkosítása és kulcskezelése; a vizsgált entitás szöveges mezőként tárolja, alkalmazásszintű titkosítás nem látható az áttekintett úton.]
- [ELLENŐRIZENDŐ: a 2FA ideiglenes Redis-token hibás kód vagy párhuzamos kérés után történő újrafelhasználása; a kód lekérdezi, majd csak sikeres befejezéskor törli.]
- [ELLENŐRIZENDŐ: a bejelentkezési és 2FA-próbálkozások backendoldali korlátozása, valamint a futó környezetben érvényesülő hibaválasz-egyezés.]
- [FUTTATÁS SZÜKSÉGES: a jelszóbeállítás, lejárt/ismételt token, hibás TOTP, felfüggesztett fiók és munkamenetfrissítés teszteredménye rögzített commiton.]

## Dolgozati felhasználás

Az adminisztrátori meghívólink és a hitelesítési folyamat kódbeli felépítése az eszközök és módszerek fejezetében, a jelenlegi végpontok, állapotok és tokenkezelés az eredmények fejezetében mutatható be. A korábbi Jira-feladatok emailkódos elsőbelépési terve a vizsgált `develop` képernyő- és API-útvonallal már nem egyezik; a korábbi IM-39 állapot ezért nem bizonyíték a mostani meghívófolyamat hibájára. A tényleges tesztfuttatások eredményeit külön eredményrészben kell közölni.
