# Cégbeállítások és pénznemek

## A funkció célja és hatóköre

Ez a terület a bejelentkezett vállalathoz tartozó alap- és számlázási adatokat, a vállalati logót, a preferált pénznemet, valamint a bizonylatok sorszám-előtagjait kezeli. A pénznemek közös törzsadatok; a vállalat ezek közül választhat. A cégadatok és a bizonylatelőtagok adminisztratív beállítások, amelyek más funkciókban – például a dokumentumok megjelenítésében és az új bizonylatok számozásában hasznosulnak.

## Felhasználói felület és működési út

A frontend beállítási felülete külön kártyákon jeleníti meg a logó, az alapadatok, a számlázási adatok, a bizonylatelőtagok és a pénznem beállítását. Az alapadatok szerkesztésekor a felület a lekért vállalati adatokból tölti fel az űrlapot; mentéskor a sikeres válasz alapján frissíti a kliensoldali cégállapotot. A számlázási adatok mentése hasonlóan külön művelet. A frontend a telefonszámhoz legfeljebb 100 karakteres ellenőrzést tartalmaz, az alapadatok email- és webcímmezői azonban a vizsgált sémában egyszerű szöveges mezők. A számlázási űrlaphoz nem találtam külön Zod-sémát.

A pénznemválasztó a közös pénznemlistát kéri le, a vállalati beállításban tárolt azonosítót jeleníti meg, és üres választást is kínál. Mentéskor a frontend a vállalat azonosítóját és a kiválasztott pénznem azonosítóját küldi a backendnek. A kártyák mentés után értesítést jelenítenek meg; a lekérdezési gyorsítótár frissítését a kapcsolódó mutation-kezelők végzik.

A bizonylatelőtagok kártyája a dokumentumtípusokhoz rendelt szöveges előtagokat szerkeszti. A válaszban kapott rekordazonosítók rejtett űrlapmezőkben maradnak, így a mentés meglévő rekordot tud frissíteni. A felület támogatja az előtagok visszaállítását és mentését. A bizonylat létrehozásakor a backend a típushoz tartozó számozási konfigurációt használja; ha nincs mentett előtag, a sorszámkezelés alapértelmezett előtagot adhat.

## Backend-adatok és végpontok

A `GET /api/v1/company` végpont a vállalat minimális profilját adja vissza. A bővített profil a `GET /api/v1/company/extended` végponton kérhető le. Az alapadatok módosítása `PUT /api/v1/company`, a számlázási adatoké `PUT /api/v1/company/billing`. Ezek a végpontok a `CompanyController` kódjában `@AdminOnly` annotációval védettek; a minimális profil lekérése nem kap ilyen annotációt. A globális Spring Security szabály minden nem nyilvános végponthoz aktív felhasználót követel, de ez önmagában nem jelent Admin szerepkör-követelményt.

A vállalati adatok között név, leírás, email, telefon, cím és weboldal szerepel. A számlázási adatcsoport adószámot, közösségi adószámot, cégjegyzékszámot, bankszámlaszámot és IBAN-t tartalmaz. A `CompanyBillingDataUpdateRequest` a mezőhosszakat, a magyar belföldi adószám alakját, az EU-adószám ismert országprefixeihez tartozó formátumot és az IBAN ellenőrzőösszegét validálja; a controller `@Valid` annotációval érvényesíti ezeket. A cégjegyzékszám és a bankszámlaszám esetén a vizsgált DTO hosszkorlátot tartalmaz, de külön formátumvalidátort nem.

A vállalati logó beállítása `POST /api/v1/company/logo` útvonalon, egy médiaeszköz-azonosító megadásával történik; ezt a végpontot is Admin hozzáféréshez köti a kód. A facade a korábbi logóhasználatot eltávolítja, és ha annak nincs további használata, a régi médiaeszközt is törli. Ezután az új médiaeszközt vállalati logóként kapcsolja be, és stabil vállalati objektumútvonalra helyezi át. Null azonosító esetén a vizsgált metódus nem hajt végre módosítást, így a logó ezen az útvonalon nem üríthető ki. A logó előnézete időkorlátos aláírt letöltési URL-t használ.

A pénznemek a közös `currency` törzstáblában szerepelnek; a `GET /api/v1/currency` a teljes listát adja vissza. Az adatmodell az azonosítót, egyedi pénznemkódot, nevet és jelet tartalmazza. A vállalati preferencia módosítása `POST /api/v1/company/currency` végponton történik. A szolgáltatás ellenőrzi, hogy a kérésben szereplő vállalatazonosító megegyezik-e az aktuális vállalattal, majd a közös pénznemrekordot keresi ki. A végpont `@AdminOnly` annotációval védett. A pénznem törzsadatainak létrehozására vagy módosítására ebben a funkcióban nem találtam végpontot.

A bizonylatelőtagok a `GET` és `POST /api/v1/prefix` útvonalon kérdezhetők le, illetve menthetők. A szolgáltatás a jelenlegi vállalat rekordjait olvassa. Ha egyetlen előtag sincs tárolva, minden dokumentumtípushoz alapértéket ad vissza. Ha már van legalább egy tárolt rekord, a lekérdezés a tárolt sorokat adja vissza, és nem egészíti ki automatikusan a hiányzó típusokat alapértékkel. Mentéskor a megadott azonosítókat a szolgáltatás vállalati tulajdon alapján ellenőrzi. A `POST` végponton `@AdminOnly` szerepel; a `GET` végpont csak a globális, aktív felhasználói követelmény alatt áll, külön Admin annotáció nem látható.

## Kapcsolódó funkciók

- A logók és termékképek közös feltöltési és előnézeti útját a [médiafeltöltés és előnézet](mediafeltoltes-elonezet-es-belyegkepek.md) írja le.
- A bizonylatelőtagok a [dokumentumkezelés](dokumentumok/README.md) sorszámozási és létrehozási folyamataihoz kapcsolódnak.
- A vállalati pénznem a termékek és bizonylatsorok megjelenítését is befolyásolhatja; az itt leírt funkció kizárólag a pénznem kiválasztását dokumentálja, nem állít árfolyamváltási vagy számviteli funkciót.

## Ellenőrzési bizonyíték és korlátok

Statikus kódáttekintés történt a frontend `develop` @ `8b1eb3658165a097364d02475249644134b5fa1b` és backend `develop` @ `2989cd5e1e3d2dd81f6621d54f7f7e10a1420f1e` verzióján. A fejlesztési verzió a számlázási DTO-khoz backend-validációt és a frontendhez közös számlázásiazonosító-mezőkomponenst ad. A dokumentum a kapcsolódó controller-, DTO-, űrlap- és validátorkód alapján frissült.

Nem futtattam alkalmazást vagy tesztet. Nem ellenőriztem futó környezetben a jogosultsági válaszokat, a médiaobjektum tulajdonjogát, a pénznem nélküli vállalati állapot minden felhasználását, illetve a részleges bizonylatelőtag-konfiguráció felületi kezelését. A nyitott kérdéseket a `munkajegyzetek/hianyok-es-kerdesek.md` rögzíti.
