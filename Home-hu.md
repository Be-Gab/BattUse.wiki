# BattUse

[To the English version](Home)

Widget verzió: 2026.10.01. 1.0 RC0 \- Teszt verzió  

A widget jelen állapotában, megfelelő számú teszt hiányában, élesben történő használata nem javasolt. Ugyanakkor nem tudok olyan helyzetről amikor a Widget hibája a repülés biztonságát befolyásolná. Hónapok óta használom minden probléma nélkül.

Minimum szükséges EdgeTx verzió: 2.11.5, Javasolt a legfrissebb.
A Widget LVGL grafikai megjelenítést használ. 
Fejlesztés során tesztelve Radiomaster TX16S rádión.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z2S529OZQP)

[Technikai leírás](TechDescription-hu)

[Gyakori hibák megoldásai](Solutions-hu)

## Alkalmazás célja / szolgáltatásai

- Akkumulátorok repülés számlálása
- Repülés napló készítése és megjelenítése 
- mAh értékre történő repülés személyre szabható támogatása  
- Backup fedélzeti akkumulátor kezelése  
- Csatlakoztatott akkumulátor töltöttségi százalékának bemondása
- Figyelmeztetések események bekövetkezésekor

![FullScreen akkumulátor választás](doc-img_BU/fullscr-showlog-A.png)
![FullScreen akkumulátor választás](doc-img_BU/scr-sample_b.png)

## Kapcsolódó Tools Script : BattUse Log Viewer

[BattUse Log Viewer wiki oldala](LogViewer-hu)

## Pár mondat rólam

Kizárólag helikoptereket reptetek, a widgetet magamnak készítettem. Most olyan állapotban van a BattUse widget, hogy úgy döntöttem megosztom, talán másnak is hasznára lehet. 
Az építő jellegű, kulturált kritikát szívesen meghallgatom. Ez az első publikált projektem, szóval csak kíméletesen :-)
Az angol nyelv nem a legnagyobb erősségem, ezért a dokumentáció nyelvi javításával kapcsolatban is megköszönöm a segítséget.

## Telepítés és használatba vétel lépései

Telepíteni a megszokott módon, a többi widgethez hasonlóan a letöltött zip tartalmát a /WIDGETS/BattUse mappába kell kicsomagolni.

### Beállítási feltételek

A rádión a repülési módokat (FM-0, FM-1,..) kötelező használni, ez fogja megmutatni a repülés kezdetét és végét. Ha van telemetria adat az akkumulátor feszültségről, akkor az a repülés napló készítést támogatja.
A **Visszaszámláló** időzítő használata kötelező.

### Input értékek

A widget teljes körű működéséhez több telemetria csatorna használatára is szükség van, ám ezek nélkül is használható.  

Használható telemetria csatornák:

- Akkumulátor pillanatnyi feszültsége  
- Repülés során felhasznált mAh érték  
- Repülés során elért legnagyobb pillanatnyi fogyasztás (+AMP) 

## Működés

Telemetriai értékek és kiválasztott akkumulátor mellett használható a felhasznált mAmper értéken alapuló repülés. Beállítható a leszállási akkumulátor töltöttségi cél százaléka.
Ha van beállított telemetria csatorna akkor a repülés az akkumulátor széthúzásáig tart, így normal mode-ba lépés nem jelenti a repülés végét.

### Működés telemetria nélkül

A telemetriától érkező adatok nélkül is készül bejegyzés a repülésnaplóba. A repülés végét a Normal mode-ba történő visszakapcsolás jelenti.
Nem használható a fogyasztott mAmper értéken alapuló repülés.

### Működés kiválasztott akkumulátor nélkül

Akkumulátor nélküli repülés során nem használható a mAmp alapú repülés időzítés, az akkumulátor ciklusszámának növelése sem történik meg.

Ha nincs kiválasztott akkumulátor, akkor az akkumulátor csatlakoztatásakor vagy az első alkalommal történő FM-1 kapcsoláskor figyelmeztető hangüzenet érkezik az akkumulátor választásra.

## Beállítások

A BattUse működését befolyásoló valamennyi beállítási lehetőség a Widget teljes képernyős módjában érhető el. A teljes képernyős módba lépéshez tartsd az ujjad a képernyőn bármely BattUse widget-en és a megjelenő menüben válaszd a “Full screen” menüt. (Mint bármely más widget esetében szokásos.)  

### Input beállítások

A widget teljes képernyős módjában a “Input” képernyőn elérhető beállítások:  

**Battery Voltage temeletry sensor** : Az a kiválasztott Telemetria csatorna, ami a fő akkumulátor feszültségét adja vissza.  

**Current telemetry sensor** : Az a kiválasztott Telemetria csatorna, ami a repülés során felhasznált mAh-t adja vissza.  

**Peak current telemetry sensor** : Az a kiválasztott Telemetria csatorna, ami a repülés során maximum mAh-t adja vissza.  

**Battery quick selector channel**: Az akkumulátor választás módját meghatározza meg. Ha nincs kiválasztott csatorna akkor a teljes képernyős módban lehet akkumulátort választani.  
Ha van csatorna (célszerűen valamelyik potméter: S1,S2,LS,RS) akkor azzal lehet akkumulátort választani a “*Quick Select*” widget megjelenítéssel..  
Részletes leírás alább a *Quick Select* cím alatt ebben a leírásban.

**Backup battery Volt**: Fontos, ha használsz Backup akkumulátort, kondenzátort. Amikor a fő akkumulátor leválasztásra kerül, a fedélzeti feszültség nem 0-ra esik vissza, hanem az itt megadott szint <u>alá</u>. Fontos hogy a maradék fedélzeti feszültséghez közeli, annál magasabb értéket adj meg. 

**Battery Cell**: Ha nincs kiválasztott akkumulátor, akkor BattUse ezzel számol. A model repült cella száma. Ha van kiválasztott akkumulátor, akkor az akkumulátorokat tartalmazó táblázatban szereplő cella számot használja. 

**Timer**: Kötelezően kiválasztandó timer, aminek visszaszámlálónak kell lennie. A repülési idő használata a mAh-ra történő repülés mellett is kötelező. Az aktuális idő bemondatása egyéni felelősség, a kezdeti időben feltétlenül javasolt. A hang vagy egyéb időzítő jelzés elhagyható, ha a mA-ra történő repülés idő meghatározás megfelelően működik.

![setinputs](doc-img_BU/fullscr-setInputs.png "Set Inputs")

### Viselkedés beállítások

A widget teljes képernyős módjában a “Behavior” képernyőn elérhető beállítások: 

**Landing percent** : Az akkumulátorból annyi mAmp kirepülése a cél, hogy az akkumulátor leszálláskor az itt megadott százalékra merüljön. A maximálisan kirepülhető  (100%) mAh az akkumulátor capacity mezőjében megadott érték. Nézd meg a BatUse Log Viewer scrip leírásában az akkumulátor mezőinek leírását!

**Log Path** : A repülési napló az itt kiválasztott mappában kerül mentésre: /LOG vagy /WIDGETS/Battuse/LOGS/. Modellenként lehet eltérő. Ne módosítsd az LOG útvonalat anélkül hogy a korábbi napló fájlokat is át mozgatnád, mert gondot okoz a későbbi napló feldolgozások során\!  (lásd *BattUse Log Viewer*, Stat és Log összesítések)

**Dátum formátum** : A képernyőn megjelenített dátumok formátuma. (Jelezd, ha olyan formátumra van szükséged, amit a listában nem találsz.)

**Battery warning when connect**: Az akkumulátor csatlakoztatásakor figyelmeztet, ha nincs még kiválasztott akkumulátor.

**Battery warning when disconnect on fly**: Figyelmeztetés ha repülés közben az akkumulátor feszültség eltűnik. (Backup battery Volt szintre esik).

**Battery warning when fly begin**: Figyelmeztetés a repülés kezdetén (FM-1), ha nincs akkumulátor kiválasztva.

**Warning when Battery connecting and Volt under**: Figyelmeztetés ha az akkumulátor csatlakoztatásakor annak töltöttsége (feszültsége) a megadott százalék alatt van.

**Battery over use warning**: Ha leszálláskor az akkumulátor töltöttsége (feszültsége) az itt megadott százalék alatt van, akkor az “mAh Percent” display-en az akkumulátor töltöttség százaléka figyelmeztető színnel jelenik meg.

**Say percent when fly mAh reach**: Az itt megadott fogyasztott mAh százalék értéknél, a százalék bemondásra kerül \- a rádió beállított nyelvén.

**Haptic sign when Fly mAh reach**: Az itt megadott fogyasztott mAh százalék értéknél a rádió rezgéssel jelez.

**Haptic warning when overuse in every sec**: Ha felhasználásra került a leszállási cél eléréséhez felhasználható mAh, akkor a megadott másodpercenként rezgéssel és bemondással jelez a rádió.

![behavior](doc-img_BU/fullscr-behavior-A.png "Behavior")

![behaviorB](doc-img_BU/fullscr-behavior-B.png "Behavior")

### Beállítási lépések

1. BattUse Widget elhelyezése a model képernyőjén
2. Model Timer beállítása visszaszámlálóra (Direction : "Show remain").
3. Akkumulátor és modellek kapcsolat beállítása -> *BattUse Log Viewer* (Akkumulátorokat és kapcsolatokat tartalmazó táblázat állomány létrehozása a megadott minta alapján.)
4. Input csatornák és értékek beállítása a Widget teljes képernyős módján, a “Input” képernyőn.
5. Viselkedés beállítása a Widget teljes képernyős módján, a “Behavior” képernyőn.

Javasolt a BattUse widget használatával az EdgetTX Companion \-ban ismerkedni.

## Akkumulátor választási lehetőségek

Azokból az akkumulátorokból lehet választani melyek a "BattUse Log Viewer" script-ben a modelhez hozzá lettek rendelve.
Két akkumulátor választási lehetőséget kínál BattUse. Ha az “Input” képernyőn nincs kiválasztott “*Qucik Battery select channel*” akkor a kiválasztás a Teljes képernyőre váltással tehető meg.

### Full Screen

A “Select Bat” képernyőn görgethető módon megjelennek az akkumulátorok és fontosabb adataik. Az utolsó használat dátuma és ideje piros, ha az akkumulátor utolsó használata az aktuális napon történt.(Fontos információ ha nem a reptéren töltöd az akkumulátoraid. )  

Kattints az akkumulátorra és a kiválasztás megtörténik, BattUse kilép a teljes képernyős módból.

![FullScreen akkumulátor választás](doc-img_BU/fullscr-select_battery.png)

### Quick Select

Ha az Input oldalon a "Quick select" csatorna be van állítva, (célszerűen egy másra nem használt görgethető csatorna) akkor a teljes képernyős módban eltűnik a “Select bat” képernyő és a választást csak a Widget, “Quick Select” display-en keresztül lehet elvégezni.  A beállított csatorna (például S2 tekerő) értékének változtatásával lehet akkumulátort választani. 

Repülés közben az akkumulátor választás nem működik ( #FM-0 ). A tekerővel nem lehet akkumulátort választani ha a Quick Select widget nincs képernyőn. Így képernyő váltással zárolni is lehet a választási lehetőséget.

A képernyőn megjelenő négyzetek egy-egy az akkumulátor listában szereplő akkumulátort jelölnek, abban a sorrendben ahogy a táblázatban szerepelnek.
Célszerű “Quick Select”  BattUse-Display mellé olyan BattUse-Display-t elhelyezni ami az aktuális akkumulátor adatait mutatja, például: “Battery Name” , “Battery properties”, “LastUse”. 

Ha nincs kiválasztott Quick select csatorna, de a Quick Select  BattUse-Display képernyőre kerül, hibaüzenet jelenik meg.


![Quick select - akkumulátor választás](doc-img_BU/scr-quick-select.png)

## Megjelenítő Widgetek

BattUse többféle megjelenítést is kínál. Ennek kihasználására a BattUse widget-et többször is képernyőre teheted, majd a “Widget settings” menüben kiválaszthatod az adott widget példány által kiírt adatot.

A widgetek az előző repülés befejező adatait mutatják mindaddig amíg új akkumulátor nem kerül kiválasztásra vagy csatlakoztatásra.

A BattUse-Display-ek igazodnak a rendelkezésre álló helyhez, néhány a "Top Bar" területre is helyezhető.

Jelenleg a következő kijelzők érhetők el:

| Display            | "Top Bar" területre helyezhető |
|:------------------ |:------------------------------ |
| Battery Name       | Nem                            |
| Battery status     | Igen                           |
| Fly Time           | Igen                           |
| Landing target %   | Nem                            |
| Last used          | Nem                            |
| Remanining charge  | Igen                           |
| Peak current       | Nem                            |
| Battery properties | Nem                            |
| Quick Selector     | Nem                            |
| Flight Count       | Igen                           |

## Repülési napló lekérdezése

Teljes képernyős módban a "Log" gombra kattintva érhetők el a repülési napló file-ból a napi repülési adatok. A sorra kattintva részletes repülési adatok is megtekinthetők.
A widget korlátos futási ideje miatt csak az aktuálsi nap repülései tekinthetők meg. 
Bővebb, részletes adatok lekérdezése a "*BattUse Log Viewer*" OneTime scripttel történik.

![showlogA](doc-img_BU/fullscr-showlog-A.png "Show log")

![showlogB](doc-img_BU/fullscr-showlog-B.png "Show log")

Minden repülés végén BattUse bejegyzést készít a napi repüléseket tartalmazó napló állományba.

Mentési helye beállítható a "Behavier” menü “Log Path" mezőben.

A repülés naplót tartalmazó file neve:

"FlyLog\_"\[YYYYMMDD\]\_\[model name\].csv

Például: "FlyLog\_20260131\_TRex 700X.csv"

## Licenc és felelősség

Ez a projekt a **GNU General Public License v3.0** feltételei szerint érhető el. A licenc teljes szövege a `LICENSE` fájlban található, amely többek között rögzíti, hogy a szoftver garancia nélkül („úgy, ahogy van”) kerül átadásra, és a fejlesztők nem vonhatók felelősségre a program használatából eredő esetleges károkért.
