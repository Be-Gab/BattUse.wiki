# BattUse

[To the English version](Home.md)

Widget verzió: 2026.10.01. 1.0 RC0 \- Teszt verzió  
A widget jelen állapotában, megfelelő számú teszt hiányában, élesben történő használata nem javasolt. Ugyanakkor nem tudok olyan helyzetről amikor a Widget hibája a repülés biztonságát befolyásolná.

Minimum szükséges EdgeTx verzió: 2.11.5, Javasolt a legfrissebb. 
A Widget LVGL grafikai megjelenítést használ.  
Fejlesztés során tesztelve Radiomaster TX16S rádión.

## Alkalmazás célja / szolgáltatásai

- Akkumulátorok repülés számlálása
- Repülés napló készítése  
- mAh értékre történő repülés személyre szabható támogatása  
- Backup fedélzeti akkumulátor kezelése  
- Figyelmeztetések események bekövetkezésekor

![FullScreen akkumulátor választás](doc-img_BU/fullscr-showlog-A.png)
![FullScreen akkumulátor választás](doc-img_BU/scr-sample_b.png)

## Kapcsolódó Tools Script : BattUse Log Viewer

[BattUse Log Viewer wiki oldala](https://www.example.com)

## Pár mondat rólam

Kizárólag helikoptereket reptetek, a widgetet magamnak készítettem. Most olyan állapotban van a BattUse widget, hogy úgy döntöttem megosztom, talán másnak is hasznára lehet. 
Az építő jellegű, kulturált kritikát szívesen meghallgatom. Ez az első publikált projektem, szóval csak kíméletesen :-)
Az angol nyelv nem a legnagyobb erősségem, ezért a dokumentáció nyelvi javításával kapcsolatban is megköszönöm a segítséget.

## Telepítés és használatba vétel lépései

Telepíteni a megszokott módon, a többi widgethez hasonlóan a letöltött zip tartalmát a /WIDGETS/BattUse mappába kell kicsomagolni.

### Beállítások

A rádión repülési módokat kötelező használni (Normal mode)
**Visszaszámláló** időzítő beállítása

## Input értékek

A widget teljes körű működéséhez több telemetria csatorna használatára is szükség van, ám ezek nélkül is használható.  

Használható telemetria csatornák:

- Akkumulátor pillanatnyi feszültsége  
- Repülés során felhasznált mAh érték  
- Repülés során elért legnagyobb pillanatnyi fogyasztás (+AMP)

## Beállítási feltételek

Normal mód használata  
Visszaszámláló időzítő beállítása

## Működés

Telemetriai értékek és kiválasztott akkumulátor mellett használható a felhasznált mAmper értéken alapuló repülés. Beállítható a leszállási akkumulátor töltöttségi cél százaléka.
A repülés az akkumulátor széthúzásáig tart, így normal mode-ba lépés nem jelenti a repülés végét.

### Működés telemetria nélkül

A telemetriától érkező adatok nélkül is készül bejegyzés a repülésnaplóba. A repülés végét a Normal mode-ba történő visszakapcsolás jelenti.
Nem használható a fogyasztott mAmper értéken alapuló repülés.

### Működés kiválasztott akkumulátor nélkül

Akkumulátor nélküli repülés során nem használható a mAmp alapú repülés időzítés, az akkumulátor ciklusszámának növelése sem történik meg.

## Repülési napló

Minden repülés végén bejegyzést készít a BattUse ami az alább ismertetett adatokat tartalmazza. Napi repülés napló készül az egyszerűbb kezelhetőség érdekében.  
Mentési helye beállítható a "Behavier” / “Log Path" mezőben.  
A repülés napló CSV típusú, az oszlopokat “,” választja el a sorvég jel \\n\\r, kötelezően tartalmazza a fejléc sort. Bármely táblázat kezelővel beolvasható, feldolgozható.  
A repülés naplót tartalmazó file neve: "FlyLog\_"\[YYYYMMDD\]\_\[model name\].csv Például: "FlyLog\_20260131\_TRex 700X.csv"  


![](C:\Users\Gábor\Documents\EdgeTX212\SdCard\WIDGETS\BattUse\documents\BattUse.wiki\doc-img_BU\fullscr-showlog-A.png)

A repülés napló az alábbi oszlopokat tartalmazza.  

| Mező            | Leírás                                                                                    |
|:--------------- |:----------------------------------------------------------------------------------------- |
| startFly        | A repülés kezdetének dátuma, ideje.                                                       |
| endFly          | A repülés befejezésének dátuma, ideje.                                                    |
| flyTime         | A repülés aktív ideje, ameddig a model nem Normal Mode-ban volt. Timer alapján.           |
| batteryID       | A kiválasztott, használt akkumulátor egyedi azonosítója.                                  |
| batteryProduct  | A kiválasztott, használt akkumulátor gyártójának megnevezése.                             |
| startCount      | Hányadik repülése volt az akkumulátornak ( batteryfile.earlyCount \+ batteryfile.count )  |
| startBatVolt    | Az akkumulátor feszültsége csatlakoztatása pillanatában.                                  |
| startBatPercent | Az akkumulátor töltöttségi százaléka a  feszültsége alapján csatlakoztatása pillanatában. |
| endBatVolt      | Az akkumulátor feszültsége leválasztása pillanatában.                                     |
| endBatPercent   | Az akkumulátor töltöttségi százaléka a  feszültsége alapján leválasztása pillanatában.    |
| mAmpFly         | A start során kirepült mAh mennyisége.                                                    |
| maxAmp          | A start során a legnagyobb pillanatnyi fogyasztás, Amperben.                              |

## Beállítások

A BattUse működését befolyásoló valamennyi beállítási lehetőség a Widget teljes képernyős módjában érhető el. A teljes képernyős módba lépéshez tartsd az ujjad a képernyőn bármely BattUse widget-en és a megjelenő menüben válaszd a “Full screen” menüt. (Mint bármely más widget esetében szokásos.)  
*Technikai megjegyzés*: A beállítások a widget mappájában (/WIDGETS/BattUse/batfiles),  “\[MODELL\_NEVE\].cfg” nevű, csv típusú állományban kerülnek tárolásra. Ennek az állománynak a másolásával könnyen hozhatod létre hasonló modellek azonos beállításait, illetve a beállítások mentését, archiválását is megvalósíthatod. Tartalmát soha ne módosítsd kézzel\!

### Input beállítások

A widget teljes képernyős módjában a “Input” képernyőn elérhető beállítások:  

**Battery Voltage temeletry sensor** : Az a kiválasztott Telemetria csatorna, ami a fő akkumulátor feszültségét adja vissza.  
**Current telemetry sensor** : Az a kiválasztott Telemetria csatorna, ami a repülés során felhasznált mAh-t adja vissza.  
**Peak current telemetry sensor** : Az a kiválasztott Telemetria csatorna, ami a repülés során maximum mAh-t adja vissza.  
**Battery quick selector channel**: Az akkumulátor választás módját meghatározza meg. Ha nincs kiválasztott csatorna akkor a teljes képernyős módban lehet akkumulátort választani.  
Részletes leírás alább a *Quick Select* cím alatt ebben a leírásban
Ha van csatorna (célszerűen valamelyik potméter: S1,S2,LS,RS) akkor azzal lehet akkumulátort választani a “*Quick Select*” widget megjelenítéssel..  
**Backup battery Volt**: Amikor a fő akkumulátor leválasztásra kerül, az akkumulátor feszültsége nem 0-ra esik vissza, hanem az itt megadott szint alá. Amennyiben használsz Backup akkumulátort, fontos hogy a maradék fedélzeti feszültséghez közeli, annál magasabb értéket adj meg.  
**Battery Cell**: Ha nincs kiválasztott akkumulátor, akkor BattUse ezzel számol. A model repült cella száma. Ha van kiválasztott akkumulátor, akkor az akkumulátorokat tartalmazó táblázatban szereplő cella számot használja.  
**Timer**: Kötelezően kiválasztandó timer, aminek visszaszámlálónak kell lennie. A repülési idő használata a mAh-ra történő repülés mellett is kötelező. Az aktuális idő bemondatása egyéni felelősség, a kezdeti időben feltétlenül javasolt. Elhagyható ha a mA-ra történő repülés idő meghatározás megfelelően működik.

![](C:\Users\Gábor\Documents\EdgeTX212\SdCard\WIDGETS\BattUse\documents\BattUse.wiki\doc-img_BU\fullscr-set%20inputs.png)

### Viselkedés beállítások

A widget teljes képernyős módjában a “Behavior” képernyőn elérhető beállítások:  
**Landing percent** : Az akkumulátorból annyi mAmp kirepülése a cél, hogy az akkumulátor leszálláskor az itt megadott százalékra merüljön. A meximálisan kirepülhető  (100%) mAh az akkumulátor capacity mezőjében megadott érték.
**Log Path** : A repülési napló az itt kiválasztott mappában kerül mentésre: /LOG vagy /WIDGETS/Battuse/LOGS/. Modellenként lehet eltérő. Ne módosítsd az LOG útvonalat anélkül hogy a korábbi napló fájlokat is át mozgatnád, mert gondot okoz a későbbi napló feldolgozások során\!  (lásd *BattUse Log Viewer*, Stat és Log összesítések)
**Dátum formátum** : A képernyőn megjelenített dátumok formátuma. (Jelezd, ha olyan formátumra van szükséged, amit a listában nem találsz.)  
**Battery warning when connect**: Az akkumulátor csatlakoztatásakor figyelmeztet, ha nincs még kiválasztott akkumulátor.  
**Battery warning when disconnect on fly**: Figyelmeztetés ha repülés közben az akkumulátor feszültség eltűnik. (Backup battery Volt szintre esik).  
**Battery warning when fly begin**: Figyelmeztetés a repülés kezdetén, ha nincs akkumulátor kiválasztva.  
**Warning when Battery connecting and Volt under**: Figyelmeztetés ha az akkumulátor csatlakoztatásakor annak töltöttsége (feszültsége) a megadott százalék alatt van.  
**Battery over use warning**: Ha leszálláskor az akkumulátor töltöttsége (feszültsége) az itt megadott százalék alatt van, akkor az “mAh Percent” display-en az akkumulátor töltöttség százaléka figyelmeztető színnel jelenik meg.  
**Say percent when fly mAh reach**: Az itt megadott fogyasztott mAh százalék értéknél, a százalék bemondásra kerül \- a rádió beállított nyelvén. 
**Haptic sign when Fly mAh reach**: Az itt megadott fogyasztott mAh százalék értéknél a rádió rezgéssel jelez.  
**Haptic warning when overuse in every sec**: Ha felhasználásra került a leszállási cél eléréséhez felhasználható mAh, akkor a megadott másodpercenként rezgéssel és bemondással jelez a rádió.

![](C:\Users\Gábor\Documents\EdgeTX212\SdCard\WIDGETS\BattUse\documents\BattUse.wiki\doc-img_BU\fullscr-behavior-A.png)

![](C:\Users\Gábor\Documents\EdgeTX212\SdCard\WIDGETS\BattUse\documents\BattUse.wiki\doc-img_BU\fullscr-behavior-B.png)

### Beállítási lépések

1. BattUse Widget elhelyezése a model képernyőjén
2. Model Timer beállítása visszaszámlálóra (Direction : "Show remain").
3. Akkumulátorokat tartalmazó táblázat állomány létrehozása a megadott minta alapján.  -> *BattUse Log Viewer*
4. Akkumulátor és modellek kapcsolat beállítása -> *BattUse Log Viewer*
5. Input csatornák és értékek beállítása a Widget teljes képernyős módján, a “Input” képernyőn.  
6. Viselkedés beállítása a Widget teljes képernyős módján, a “Behavior” képernyőn.

Javasolt a BattUse widget használatával az EdgetTX Companion \-ban ismerkedni.

## Akkumulátor választási lehetőségek

Azokból az akkumulátorokból lehet választani melyek a "BattUse Log Viewer" script-ben a modelhez hozzá lettek rendelve.
Két akkumulátor választási lehetőséget kínál BattUse.Ha a “Input” képernyőn nincs kiválasztott “Qucik Battery select channel” akkor a kiválasztás a Teljes képernyőre váltással tehető meg.

### Full Screen

A “Select Bat” képernyőn görgethető módon megjelennek az akkumulátorok és fontosabb adataik. Az utolsó használat dátuma és ideje piros, ha az akkumulátor utolsó használata az aktuális napon történt.(Fontos információ ha nem a reptéren töltöd az akkumulátoraid. )  
Kattints az akkumulátorra és a kiválasztás megtörténik, BattUse kilép a teljes képernyős módból.

![FullScreen akkumulátor választás](doc-img_BU/fullscr-select_battery.png)

### Quick Select

Ha az Input oldalon a "Quick select" csatorna be van állítva, (célszerűen egy másra nem használt görgethető csatorna) akkor a teljes képernyős módban eltűnik a “Select bat” képernyő és a választást csak a Widget, “Quick Select” display-en keresztül lehet elvégezni.  
A beállított csatorna (például S2 tekerő) értékének változtatásával lehet akkumulátort választani.   
A tekerő használata nem jelent akkumulátor változást, ha a repülés megkezdődött. Az akkumulátor választást úgy is zárolni lehet, ha olyan képernyőre kerül ami jelenleg nem aktív.
A képernyőn megjelenő négyzetek egy-egy az akkumulátor listában szereplő akkumulátort jelölnek, abban a sorrendben ahogy a táblázatban szerepelnek.
Célszerű “Quick Select”  BattUse-Display mellé olyan BattUse-Display-t elhelyezni ami az aktuális akkumulátor adatait mutatja, például: “Battery Name” , “Product, Capacity”, “LastUse”  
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
| Last Use           | Nem                            |
| Remanining charge  | Igen                           |
| Peak current       | Nem                            |
| Battery properties | Nem                            |
| Quick Select       | Nem                            |
| Flight Count       | Nem                            |

## Repülési napló lekérdezése

Teljes képernyős módban a "Log" gombra kattintva érhetők el a repülési napló file-ból a napi repülési adatok. A sorra kattintva részletes repülési adatok is megtekinthetők.
A widget korlátos futási ideje miatt csak az aktuálsi nap repülései tekinthetők meg. 
A bővebb részletes adatok lekérdezése a "*BattUse Log Viewer*" OneTime scripttel történik.

# Technikai adatok

## Akkumulátorokat és tulajdonságaikat tartalmazó táblázatról

A legjobb mód a "BattUse Log Viewer" tool scrip használatával kialakítani az akkumulátorokat tartalmazó listát, de kézzel is megteheted. Ez az első használatba vétel során lehet gyorsabb.
A táblázat bármely táblázat kezelővel, de akár egy szövegszerkesztővel is elkészíthető, formátuma csv, az oszlopokat "," választja el, sor végjel **LF** (Unix),  kötelezően az alábbi fejlécet tartalmazza:  

*“id,maxCapacity,product,cells,maxVolt,earlyCount,count,firstStartDate,retireDate,lastStartDate,capacity"*

Az elkészített táblázatot a /WIDGETS/Battuse/batfiles mappába kell tenni, kötelezően **batfiles.csv** néven.
Az akkumulátorok a táblázatban található sorrendben jelennek meg a kiválasztás során.

### Akkumulátorokat tartalmazó minta táblázat

[Egy minta táblázatot letölthetsz innen.](files/demo_batteries.csv)

### Akkumulátorokat tartalmazó táblázat oszlopainak leírása

**Figyelem!** A program nem ellenőrzi az adatokat, azokat helyesnek várja el. Hibás adatok hibás működést eredményeznek!!

| Mező neve          | Leírás                                                                                                                                                                                                                                                                 |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **id**             | Az akkumulátor egyedi azonosítója, **kötelezően kitöltendő**. Célszerű az akkumulátoron feltüntetni. Alfa numerikus, max 6 karakter, **egyedinek kell lennie** a táblában.                                                                                             |
| **maxCapacity**    | Az akkumulátor kapacitása mAh-ban. Numerikus egész szám, 1-99999, kötelezően kitöltendő. Gyári érték ami az akkumulátoron fel van tüntetve.                                                                                                                            |
| **product**        | Az akkumulátor gyártója, 12 karakter                                                                                                                                                                                                                                   |
| **cells**          | Az akkumulátor cella száma, 1-99, numerikus egész, kötelezően kitöltendő.                                                                                                                                                                                              |
| **maxVolt**        | Az akkumulátor 100%-ra töltött cella feszültsége. Álltalában “4.2”, ha ennél nagyobb az akkumulátor “HV” jelzést kap.                                                                                                                                                  |
| **earlyCount**     | A BattUse használata előtti startok száma.                                                                                                                                                                                                                             |
| **count**          | A BattUse által számolt startok száma, kezdeti értéke 0 . Az akkumulátor startjainak száma \= count \+ earlyCount.                                                                                                                                                     |
| **firstStartDate** | Az első start dátuma, adminisztratív céllal, dátum formátumban.Lásd formátumát a leírás végén. Sosem használt akkumulátor esetén üres, BattUse kitölti.                                                                                                                |
| **retireDate**     | Használatból kivonás dátuma. Ha ki van töltve az akkumulátor nem lesz kiválasztható, kezdetben üres.                                                                                                                                                                   |
| **lastStartDate**  | utolsó start dátuma és ideje, kezdetben üres mező a BattUse tölti automatikusan.                                                                                                                                                                                       |
| **capacity**       | <= maxCapacity, Numerikus egész szám, 1-99999, **kötelezően kitöltendő**. Az a kapacitás mAh-ban ami az akkumulátorból maximálisan kihasználható. Függ az akkumulátor korától, teljesített startoktól, állapotától. Ez az alapja a %-os merítési cél meghatározásának. |

A táblázatban kötelezően használandó dátum formátum : **YYYYMMDDHHMMSS** példa: 20260314103505

## Akkumulátorokat modelekhez kapcsoló táblázatról

A legjobb mód a "BattUse Log Viewer" tool scrip használatával kialakítani az akkumulátorokat modelekkel összekapcsoló listát, de kézzel is megteheted. Ez az első használatba vétel során lehet gyorsabb.
A táblázat bármely táblázat kezelővel, de akár egy szövegszerkesztővel is elkészíthető, formátuma csv, az oszlopokat "," választja el, sor végjel **LF** (Unix),  kötelezően az alábbi fejlécet tartalmazza:  
*"batID,modelName"*

### Akkumulátorokat modelekhez kapcsoló minta táblázat

[Egy minta táblázatot letölthetsz innen.](files/demo_batmodel.csv)

### Akkumulátorokat modelekhez kapcsoló táblázat oszlopainak leírása

**Figyelem!** A program nem ellenőrzi az adatokat, azokat helyesnek várja el. Hibás adatok hibás működést eredményeznek.
Egy akkumulátorhoz több model is kapcsolható, több sorban.

| Mező neve     | Leírás                                                                                                                                                                                       |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **batID**     | Az akumulátor táblában megadott akkumulátor "id" mező értéke.                                                                                                                                |
| **modelName** | Az akkumulátorhoz kapcsolt model neve. Csak azok a modelek értelmezettek, melyek képernyőjén beállításra került a BattUse Widget (létezik a [model neve].cfg file a BattUse/models mappában) |
