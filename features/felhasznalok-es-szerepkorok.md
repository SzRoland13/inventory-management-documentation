# Felhasználó-adminisztráció és szerepkörök

## Rövid leírás

A felhasználói felület az adminisztrátoroknak fiókok létrehozását, adatainak és szerepkörének módosítását, felfüggesztését, aktiválását, meghívó-újraküldését, valamint a jelszó és a kétfaktoros hitelesítés visszaállítását teszi elérhetővé. A backend a legtöbb ilyen műveletet `ADMIN` szerepkörhöz köti. A szerepkör- és fiókállapot-változtatás a későbbi hitelesítési folyamatra is hat.

## Felhasználói folyamat

### Fiók létrehozása és módosítása

Az adminisztrátor a felhasználóoldal táblázatából új fiókot nyithat vagy egyetlen kijelölt sort szerkeszthet. A párbeszédablak felhasználónevet, emailcímet és szerepkört kér. A frontend Zod-séma ellenőrzi, hogy a mezők ki vannak-e töltve, az emailcím formátuma megfelelő, a szerepkör pedig a három ismert érték egyike.

Az új fiókhoz a backend `SETUP_REQUIRED` állapotot és az éppen hitelesített adminisztrátor cégét rendeli, majd a kéréssel kapott `ADMIN`, `MANAGER` vagy `SALES` szerepkört menti. Ezután meghívó tokent hoz létre, annak SHA-256 lenyomatát 30 perces lejárattal tárolja, és emailben küld jelszóbeállító hivatkozást. A jelszóbeállítás részleteit a [hitelesítési leírás](fiokaktivalas-es-hitelesites.md) tartalmazza.

Szerkesztéskor a backend frissíti a felhasználónevét, emailcímét és szerepkörét. Ha az emailcím megváltozik, törli a jelszóbeállítást és az egyszer használatos kódos beállítás állapotát, valamint eltávolítja a TOTP-titkot és kikapcsolja a 2FA-t. A vizsgált metódus a fiók státuszát ekkor nem módosítja.

### Lista és fiókműveletek

Az adminisztrátori oldal betölti a `GET /api/v1/user/all` válaszát, és a felhasználókat azonosító, felhasználónév/avatar, emailcím, szerepkör, 2FA-állapot, setupállapot és fiókállapot oszlopokkal jeleníti meg. A táblázat egyszerre egy sort enged kijelölni. A toolbar a kijelölt fiókon szerkesztést, felfüggesztést vagy aktiválást, a jelszóbeállító meghívó újraküldését, jelszó-visszaállítást és 2FA-visszaállítást indít.

A backend műveletei:

- **Felfüggesztés:** a státuszt `SUSPENDED` értékre állítja, törli a jelszót, az egyszer használatos kódos beállítás állapotát és – ha be volt állítva – a 2FA-titkot/állapotot.
- **Aktiválás:** csak felfüggesztett fiókra engedélyezett; `SETUP_REQUIRED` állapotba helyezi. A felfüggesztés által törölt hitelesítési adatok újrabeállítása ezután a hitelesítési folyamat feladata.
- **Jelszó-visszaállítás:** csak már beállított fióknál engedélyezett; törli a jelszót és az aktivációs állapotot, eltávolítja a TOTP-beállítást, majd a fiókot `SETUP_REQUIRED` állapotba teszi.
- **Meghívó újraküldése:** csak `SETUP_REQUIRED` státuszú felhasználónál érhető el. A backend új tokent ad ki és sorba állítja a lokalizált meghívó emailt; a korábbi tokenrekordot előtte törli.
- **2FA-visszaállítás:** törli a TOTP-titkot és kikapcsolja a 2FA-t. Ha a titok hiányzik és a 2FA sincs engedélyezve, a backend hibát ad.

Emailcím módosításakor a backend új setupmeghívót küld. A felhasználói beállítások oldala az avatar kezelését és a magyar/angol felületi nyelv kiválasztását is tartalmazza. A nyelvváltó az aktuális útvonalat és lekérdezési paramétereket megtartva navigál a másik locale-ra; a vizsgált kódban a választás nem kerül felhasználói adatként adatbázisba.

A listaválasz az egyes felhasználói avatarokhoz előnézeti URL-t keres. A backendben létezik `POST /api/v1/user/{id}/avatar` végpont és frontend szolgáltatáshívás is, de a vizsgált felhasználólista-komponensekben nem találtam ezt meghívó kezelőfelületi műveletet.

## Bemenetek és kimenetek

- Bemenetek: létrehozáskor felhasználónév, emailcím és szerepkör; módosításkor ugyanezek az adatok és azonosító; fiókműveleteknél felhasználói azonosító; avatar-hozzárendelésnél médiaeszköz-azonosító.
- Sikeres kimenet: felhasználói DTO, avatar URL-lel kiegészített lista vagy műveleti visszaigazolás.
- Hibák és elutasítások: hibás szerepkör, nem létező fiók, ismételt felfüggesztés, nem felfüggesztett fiók aktiválása, már visszaállított 2FA vagy még be nem állított jelszó visszaállításának kérése.

## Jogosultság és hitelesítés

A létrehozás, módosítás, lista, 2FA-visszaállítás, felfüggesztés, aktiválás és jelszó-visszaállítás végpontján `@AdminOnly` annotáció szerepel; ez szerveroldali `ADMIN` szerepkör-ellenőrzést jelent. Az avatar-végponton ilyen annotáció nincs. A vizsgált `updateAvatar` útvonal az URL-ben kapott felhasználóazonosítóval frissíti az avatar-hozzárendelést, és nem hasonlítja össze ezt az azonosítót a hitelesített felhasználóéval. A Spring Security alapértelmezett szabálya szerint így a végpont eléréséhez `ACTIVE` fiók szükséges, de az azonosítók közötti hozzáférési korlát a vizsgált kódban nem látható.

Ez a megállapítás kódellenőrzésből származik; a médiaeszköz-tulajdonlás teljes szabályát és az alkalmazás többi rétegében érvényes ellenőrzéseket külön kell vizsgálni, mielőtt a dolgozatban következtetésként szerepelne.

## Adatok és invariánsok

- A felhasználónév és emailcím egyedi az adatbázismodellben; a felhasználó céghez tartozik.
- A backend felhasználói szerepkörei: `ADMIN`, `MANAGER`, `SALES`. Fiókállapotai: `ACTIVE`, `SUSPENDED`, `SETUP_REQUIRED`.
- Új felhasználó a bejelentkező adminisztrátor cégét örökli. A lista lekérdezése a vizsgált `UserFacadeImpl.getAllUsers()` metódusban `userService.findAll()` hívást használ, nem ad át cégazonosítót.
- A jelenlegi `getAllUsers()` útvonal `userService.findAll()` hívást használ, nem ad át cégazonosítót. A lista vállalati korlátozása ezért a vizsgált kód alapján nem igazolt.
- A `PUT /{id}` vezérlőmetódus nem használja a létrehozásnál megadott `@Valid` annotációt. A DTO validációjának tényleges érvényesülését erre a kérésre nem állítom.

## Kapcsolódó funkciók

- [Fiókaktiválás és hitelesítés](fiokaktivalas-es-hitelesites.md) — új, jelszó-visszaállított vagy 2FA-visszaállított fiók további beállítása.
- [Médiafeltöltés, előnézet és bélyegképek](mediafeltoltes-elonezet-es-belyegkepek.md) — a felhasználói avatar médiaeszközének közös feltöltési és előnézeti útja.

## Kódhelyek

| Réteg | Fájl és szimbólum | Szerep |
|---|---|---|
| Frontend oldal | `frontend/src/app/[locale]/(protected)/users/page.tsx`, `features/users/screens/UsersScreen.tsx` | Felhasználóoldali képernyő belépési pontja. |
| Frontend folyamat | `frontend/src/features/users/components/UsersTable.tsx`, `AddEditUserDialog.tsx`, `UsersToolbar.tsx`, `hooks/useUsersColumns.tsx` | Lista, szerkesztő űrlap, meghívó-újraküldés és fiókműveletek. |
| Frontend API | `frontend/src/features/users/services/UserService.ts`, `queries/userQueries.ts`, `schemas/userSchemas.ts` | API-hívások, React Query cache-frissítés és űrlapvalidáció. |
| Backend HTTP | `backend/.../features/user/UserController.java`, `common/annotation/AdminOnly.java` | REST-végpontok és Admin szerepkör-ellenőrzés. |
| Backend folyamat | `backend/.../features/user/facade/impl/UserFacadeImpl.java`, `service/impl/UserServiceImpl.java`, `mail/UserInvitationMailable.java` | Fiók létrehozása, meghívó küldése/újraküldése, lista, állapotváltás és hitelesítési beállítások visszaállítása. |
| Saját beállítások | `frontend/src/features/settings/components/user/LanguageCard.tsx`, `UserTab.tsx` | Avatar és kliensoldali felületi nyelvváltás. |
| Adatok | `backend/.../features/user/User.java`, `dto/AddEditUserRequest.java`, `dto/UserDto.java`, `enumeration/UserRole.java`, `enumeration/UserStatus.java` | Fiókmezők, kérés/válasz és szerepkör-/státuszértékek. |
| Adattárolás | `backend/.../features/user/repository/UserRepository.java` | Felhasználói lekérdezések; az aktuális lista facade `findAll()` hívással kér adatot. |

## Ellenőrzési bizonyíték

- Repository / ág / commit: frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b`; backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e`.
- Munkafa: a frontend és backend munkafája tiszta volt. A backend `UserFacadeImpl` meghívó emailt állít össze fiók létrehozásakor, emailcím-módosításkor, aktiváláskor, jelszó-visszaállításkor és újraküldéskor. Az aktuális listázó út továbbra is `findAll()`-t használ.
- Jira: az [IM-23](https://szaboroland1213.atlassian.net/browse/IM-23)–[IM-25](https://szaboroland1213.atlassian.net/browse/IM-25) feladatok a felhasználói oldal, a táblázat és az adminisztratív API-k tervezett funkcióit sorolják. Ezek nem bizonyítják a jelenlegi API-hozzáférést.
- Futtatás: nem történt. A funkcióhoz kapcsolódó tesztfájlok sikeres futásáról nincs bizonyíték.
- Korlát: statikus kódáttekintés; nem vizsgáltam futó többcéges adatkészletet, avatar API-hívást vagy médiaeszköz-tulajdonlási szabályt.

## Nyitott kérdések és hiányok

- [ELLENŐRIZENDŐ: a felhasználólista cég szerinti korlátozásának követelménye; a jelenlegi facade `findAll()` hívást végez.]
- [ELLENŐRIZENDŐ: az avatar-végpont csak saját fiók módosítására szolgál-e, illetve a médiaeszköz cég-/tulajdonosi ellenőrzése melyik kódrétegben történik.]
- [ELLENŐRIZENDŐ: a felhasználó adatainak szerkesztésekor a kérésvalidációt a controllerben is ki kell-e kényszeríteni; a `PUT /{id}` metóduson nincs `@Valid`.]
- [FUTTATÁS SZÜKSÉGES: a role-alapú végpontok, státuszváltások, újraaktiválás és többcéges lista izolációjának teszteredménye.]

## Dolgozati felhasználás

A felhasználói fiókok és szerepkörök adminisztratív kezelését az eredmények fejezetben lehet bemutatni. Az `ADMIN` végpontvédelmet, az avatar-útvonal és a cég szerinti listázás kódjában látható korlátokat a megvitatásban, a futtatott jogosultsági és izolációs eseteket pedig az eredmények tesztrészében kell tárgyalni.
