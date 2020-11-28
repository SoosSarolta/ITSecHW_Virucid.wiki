# Bevezetés
TBD

# Natív komponens (Parser)
<p align="justify">A natív komponenst C++ nyelven valósítottuk meg, különös figyelmet fordítva a biztonsági követelményekre. Az implementáció során például nem az egyszerű integer típust, hanem a specifikusabb, <i>uint64_t</i> változótípust alkalmaztuk, mivel ez minden platformon ugyanannyi bitet reprezentál, így a platformfüggetlenség is támogatott. Többek között erre azért is szükségünk volt, mert magát a parser komponenst Windows operációs rendszeren fejlesztettük, viszont Linux konténerben futtattuk és teszteltük, tehát multiplatform tulajdonságát többszörösen is biztosítottuk.</p>
 
<p align="justify">A tesztelés során a kódot a G++ fordító segítségével fordítottuk, amely egy szigorú compiler, így olyan hibákat is felfedeztünk, illetve ki is javítottunk, melyeket a VisualStudio eredetileg nem jelzett.</p>

<p align="justify">A teljesítménynövelés érdekében a SonarQube nevezetű statikus analíziseszközt is futtattunk a kódon, mely legtöbbször az egyes metódusparaméterek konstans referencia szerinti átadását, illetve a konstruktor helyettesítő inicializációs paraméterek használatát javasolta. Mindezek mellett még több, különböző programozási stílussal kapcsolatos ajánlását is figyelembe vettük.</p>

<p align="justify">A natív komponens működését a Valgrind memóriaszivárgás-elemzővel is kipróbáltuk, mely elsősorban fel nem szabadított változókra figyelmeztetett. Ezen hibákat kijavítottuk, így a végső állapotban az eszköz már nem talált több memóriaszivárgást.</p>

<p align="justify">A parsert végül elsősorban Windows környezetre fejlesztettük, így a végső futtatható fájl .exe kiterjesztésű, melyet release módban, VisualStudio-ból buildeltünk.</p> 

<p align="justify">A korábban már leadott natív komponenshez képest a végleges program több kisebb változtatást is tartalmaz: Egyrészt a parser a bemeneti CAFF fájlból nem az összes tartalmazott, hanem csupán egyetlen előnézeti bitmap-képet generál, illetve magát az animált GIF állományt készíti el. Másrészt pedig kimenete a bemeneti fájlnév helyett a második parancssori argumentum lett.</p>

# Backend
TBD

# Frontend
TBD