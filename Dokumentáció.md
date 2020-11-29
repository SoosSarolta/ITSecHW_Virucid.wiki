# Bevezetés
<p align="justify">A Számítógép-biztonság tárgy keretein belül a félév során egy speciális fájltípussal (CAFF) dolgozó webshopot implementáltunk. Első lépésben az eredeti fájl tartalmának bitmappé, illetve animált gif állománnyá történő konvertálása volt a cél, melyeket a továbbiakban az internetes alkalmazásunkban használtunk fel. A böngészőből elérhető program főoldalán lehetőség van a regisztrált felhasználók által feltöltött CAFF-fájlok közötti tallózásra, az egyes előnézeti képekre kattintva pedig megtekinthetők az adott fájl részletei, amely letölthető, illetve hozzászólás is írható mellé. Mindezek mellett a felhasználók a profil oldalon érhetik el az általuk feltöltött fájlokat, illetve az általuk írt kommenteket, illetve lehetőségük nyílik személyes adataik módosítására is. Az alkalmazásban egy előre definiált adminisztrátor is szerepel, akinek fő feladata a felhasználók és a fájlok menedzselése.</p>

# Natív komponens (Parser)
<p align="justify">A natív komponenst C++ nyelven valósítottuk meg, különös figyelmet fordítva a biztonsági követelményekre. Az implementáció során például nem az egyszerű integer típust, hanem a specifikusabb, <i>uint64_t</i> változótípust alkalmaztuk, mivel ez minden platformon ugyanannyi bitet reprezentál, így a platformfüggetlenség is támogatott. Többek között erre azért is szükségünk volt, mert magát a parser komponenst Windows operációs rendszeren fejlesztettük, viszont Linux konténerben futtattuk és teszteltük, tehát multiplatform tulajdonságát többszörösen is biztosítottuk.</p>
 
<p align="justify">A tesztelés során a kódot a G++ fordító segítségével fordítottuk, amely egy szigorú compiler, így olyan hibákat is felfedeztünk, illetve ki is javítottunk, melyeket a VisualStudio eredetileg nem jelzett.</p>

<p align="justify">A teljesítménynövelés érdekében a SonarQube nevezetű statikus analíziseszközt is futtattunk a kódon, mely legtöbbször az egyes metódusparaméterek konstans referencia szerinti átadását, illetve a konstruktor helyettesítő inicializációs paraméterek használatát javasolta. Mindezek mellett még több, különböző programozási stílussal kapcsolatos ajánlását is figyelembe vettük.</p>

<p align="justify">A natív komponens működését a Valgrind memóriaszivárgás-elemzővel is kipróbáltuk, mely elsősorban fel nem szabadított változókra figyelmeztetett. Ezen hibákat kijavítottuk, így a végső állapotban az eszköz már nem talált több memóriaszivárgást.</p>

<p align="justify">A parsert végül elsősorban Windows környezetre fejlesztettük, így a végső futtatható fájl .exe kiterjesztésű, melyet release módban, VisualStudio-ból buildeltünk.</p> 

<p align="justify">A korábban már leadott natív komponenshez képest a végleges program több kisebb változtatást is tartalmaz: Egyrészt a parser a bemeneti CAFF fájlból nem az összes tartalmazott, hanem csupán egyetlen előnézeti bitmap-képet generál, illetve magát az animált GIF állományt készíti el. Másrészt pedig kimenete a bemeneti fájlnév helyett a második parancssori argumentum lett.</p>

# Backend
<p align="justify">Backend-en a program biztonságának érdekében token alapú authentikációt vezettünk be, melynek során a backend egy JWT tokent generál, melybe többek között a következők kerülnek bele:</p>

- A felhasználó neve
- A felhasználó egyedi azonosítója
- A felhasználóhoz tartozó 'role', amely az authorizációban játszik szerepet
- A token kiadásának időpontja
- A token lejáratának időpontja

<p align="justify">A fent említett a tokent a felhasználó bejelentkezés után kapja meg, és nagyjából 10 percig tudja használni. Az idő lejártával újbóli bejelentkezés szükséges.</p>

<p align="justify">Az alkalmazásunk szerep alapú authorizációt használ, mely során a felhasználókat 2 csoportra (USER, ADMIN) bontjuk, és ezen csoportokhoz különböző engedélyeket rendelünk. A felhasználó szerepköre a már említett JWT token-ben található, melyet a Spring automatikusan felfejt, hogy elérje belőle a szerepkört. A szerepkörnek egyeznie kell a végponton megjelölt, engedélyezett szerepkörök egyikével a kért funkcionalitások elérése érdekében. Ezen funkcionalitások, illetve a hozzájuk rendelt szerepkörök a következők:</p>

- GET login - Bárki (nem csak USER vagy ADMIN)
- POST register - Bárki (nem csak USER vagy ADMIN)
- GET get all caffs - USER és ADMIN
- GET get caff details by id - USER
- GET download caff - USER
- POST upload caff - USER
- DEL delete caff - ADMIN
- GET get all users - ADMIN
- GET get user details by id - USER és ADMIN
- PUT update username - USER és ADMIN
- DEL delete user - ADMIN
- POST add comment - USER

<p align="justify">A backend MySQL adatbázishoz kapcsolódik. A kapcsolódáshoz szükséges paramétereket az src/main/resources csomag application.properties nevezetű fájljában adtuk meg. Az ebben található legfontosabb paraméterek az alábbiak:</p>

- spring.jpa.database
- spring.datasource.url
- spring.datasource.username
- spring.datasource.password

<p align="justify">A backend által kiajánlott, elérhető végpontokról készült dokumentáció elérhető itt:</p>

[Végpontok](https://documenter.getpostman.com/view/8140951/TVep8Sss)

<p align="justify">A backend-et a unit tesztek mellett a SonarQube statikus analíziseszközzel is ellenőriztük. Az elsőre javasolt módosítások után az analízis kimenete a következő volt:</p>

[SonarQube1](https://imgur.com/7IBMkp3) 

<p align="justify">Ez alapján látható, hogy a szoftver egy ponton bukik el, ami pedig a kódlefedettség, azonban ezen feltételt a házi feladaton belül nem volt lehetőség kielégíteni, mivel ehhez end-to-end, vagy integrációs tesztek írására lett volna szükség, hiszen a kontroller és az adattár réteget nem szokás unit tesztek segítségével tesztelni, mivel azok nem tartalmaznak valódi üzleti logikát. A service rétegbeli osztályok, melyek az üzleti logika legnagyobb részét tartalmazzák, viszont részletesen tesztelve lettek:</p>

[SonarQube2](https://imgur.com/Cd6Offe)

# Frontend
<p align="justify">Ahogy azt már a backend oldal leírásában is említettük, az authentikációt token segítségével oldjuk meg. Belépéskor a felhasználó a szervertől kap egy tokent, melyet a local storage-ba mentünk és a header fájlban küldjük el, mivel a regisztráción és a belépésen kívül minden API-híváshoz szükséges.</p>

<p align="justify">A jogosultságkezelést kétféle módon valósítjuk meg:</p> 
<p align="justify">Egyrészt a backend felől érkező HTTP response alapján, a státuszkód vizsgálatával ellenőrizzük, hogy a hívó fél jogosult-e hozzáférni az adott oldalhoz, illetve végrehajtani az adott HTTP műveletet. Amennyiben kliens oldali hibakódot kaptunk vissza (4xx), úgy átirányítjuk a felhasználót vagy az adminisztrátort egy error page-re. Külön esetként kezeljük a 400, 403 és a 404 válaszokat, egyéb esetekben pedig visszatérünk a bejelentkező oldalra.</p>
<p align="justify">Másrészt a local storage-ban tárolt 'role' mező alapján, amely az aktuálisan bejelentkezett fél szerepkörét jelöli. Többször előfordul, hogy egy adott oldalhoz USER és ADMIN egyaránt hozzáférhet, viszont bizonyos műveleteket csak egyikük végezhet el az oldalon. Ilyen például a fájlfeltöltés a főoldalon, melyhez csak a USER-nek van joga. Ezeket a frontend oldali elemeket - a hozzájuk rendelt eseménykezelő függvényekkel együtt - elrejtjük az arra nem jogosult felek elől, vagyis renderelési időben döntünk a kérdéses elemek megjelenítéséről.</p>

<p align="justify">Azt, hogy az egyes komponensek között azonos adatok jelenjenek meg, szintén local storage segítségével oldjuk meg. Itt szerepel például a felhasználó azonosítója, a hozzá tartozó token, illetve a szerepkör, amely lehet USER vagy ADMIN. A szerepkör segítségével tudunk különböző hálózati hívásokhoz hozzáférni.</p>

<p align="justify">Az egyedi formátumú CAFF fájlokat tömörített ZIP állományban, bináris alakban kapjuk a szerver oldalról, melyet a FileSaver.js külső library segítségével álltunk vissza eredeti formájába. Erre azért volt szükség, mert úgy vettük észre, hogy ha a CAFF fájl eredeti bináris alakban jön át a hálózaton, akkor a nem megfelelő kódolás elrontja a tartalmát.</p>