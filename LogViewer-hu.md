# BattUse Log Viewer

[To the English version](LogViewer)

Widget verzió: 2026.10.01. 1.0 RC0 \- Teszt verzió  
A widget jelen állapotában, megfelelő számú teszt hiányában, élesben történő használata nem javasolt. Ugyanakkor nem tudok olyan helyzetről amikor a Widget hibája a repülés biztonságát befolyásolná. Hónapok óta használom minden probléma nélkül.

Minimum szükséges EdgeTx verzió: 2.11.5, Javasolt a legfrissebb. 
A Widget LVGL grafikai megjelenítést használ.  
Fejlesztés során tesztelve Radiomaster TX16S rádión.

[Technikai leírás](TechDescription-hu)

[Gyakori hibák megoldásai](Solutions-hu)

## Kapcsolódó Widget Script : BatUse

[BattUse Widget wiki oldala](Home-hu)
Telepített BatUse Widget nélkül Log Viewer nem használható.

## Alkalmazás célja / szolgáltatásai

- Akkumlátor lista szerkesztése (Új, Szerkesztés, Nyugdíjazás, Modelhez rendelés)
- Repülés napló lekérdezése
- Repülések adatainak időszakos összesítése

## Telepítés és használatba vétel lépései

Telepíteni megszokott módon, a többi OneTime scripthez hasonlóan a letöltött zip tartalmát a /SCRIPTS/TOOLS/BattUseView mappába kell kicsomagolni.

## Scrip indítása

![appstart](doc-img_BUV/BUV_App_Start_tx16s_26-09-27_14-54-47.png "App Start")

## Repülési napló lekérdezése

A "Log" gombra kattintva érhetők el a korábbi repülési adatok.

![logmonths](doc-img_BUV/BUV_Flight_Logs_Months_tx16s_26-09-27_14-55-44.png "Month logs")

A év-hónap sorára kattintva megjelennek a hónapban azok a napok amikor naplózott repülés történt a kiválasztott modellel.

![logdays](doc-img_BUV/BUV_Flight_Logs_Days_tx16s_26-09-27_14-56-14.png "Flight logs days")

A dátumra kattintva a nap repülései láthatók fontosabb adataikkal.

![oneday](doc-img_BUV/BUV_Flight_Logs_OneDay_tx16s_26-09-27_14-56-48.png "Flight logs one day")

A napi repülésre kattitva a repülés összes elérhető adata látható.

![flightlogs](doc-img_BUV/BUV_Flight_Logs_Flight_tx16s_26-09-27_14-58-44.png "Flight logs flight")

## Repülések összesített adatai

A model kiválasztása után (ha vannak log bejegyzések) az előre beállított időszakokra vagy egyedileg beállított kezdő és zárodátummal lehet összesítést készíteni.

![stat](doc-img_BUV/BUV_Stat_tx16s_26-09-27_14-59-35.png "Stat")

A kijelölt időszak összesített adatai.

![total](doc-img_BUV/BUV_Stat_Total_tx16s_26-09-27_15-00-23.png "Stat total")

A BatStat gombra kattintva az összesített adatok a használt akkumlátoronként is elérhető. Az akkumulátor neve alatti sáv az adott akkumulátor használati arányát mutatja meg a leggyakrabban használt akkumulátorhoz képest.

![batstat](doc-img_BUV/BUV_Stat_Total_BatStat_tx16s_26-09-27_15-01-27.png "Stat batteries")

Az akkumulátorra kattintva az akkumulátor összesített adatai láthatók.

![batdetails](doc-img_BUV/BUV_Stat_Total_BatDetails_tx16s_26-09-27_15-02-34.png "Stat battery details")

## Akkumulátor lista

A használatban lévő akkumulátorok listája. 

![bat](doc-img_BUV/BUV_Batteries_tx16s_26-09-27_15-04-02.png "Battery list")

A listát szűrni lehet az akkumulátor cella számára és az akkumulátor állapotára is. Lehetséges állapotok **A használatban** és a **Használatból kivont**.

![filter](doc-img_BUV/BUV_Batteries_Filter_tx16s_26-09-27_15-16-47.png "Filter battery")

Az "**Add Battery**" gombbal új akkumulátort lehet rögzíteni
Az akkumulátor ID, az akkumulátor neve amit célszerűen az akkumulátoron is szerepeltess. (Tipp: az akkumulátorra az azonsítót úgy helyezd el, hogy akkor is el tudd olvasni ha már a modelben a helyén van.)

**Az akkumulátor azonosítónak egyedinek kell lennie és a későbbiekben nem módosítható!**

![add](doc-img_BUV/BUV_Batteries_Add_tx16s_26-09-27_15-09-25.png "Add battery")

Az akkumulátor további adatai később módosíthatók.

Fontosabb mezők:

| Mező          | Mező tartalma                                                                                                                                                                                                    |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Product       | az akkumulátor gyártója                                                                                                                                                                                          |
| Capacity      | Az akkumulátor gyári adatként megadott kapacitása, ami az akkumulátoron olvasható.                                                                                                                               |
| Use Capacity  | Az akkumulátornak használni kívánt legnagyobb kapacitása. Értékét az akkumulátor állapota, teljesített startjai alapján kell meghatározni és módosítani szükség esetén. Nem lehet magasabb a "Capacity" mezőnél. |
| Before Flight | az akkumulátor startjainak száma, mielött a repülések számát a BattUse Widget számolni kezdte                                                                                                                    |
| Flight Count  | A BatUse Widget által számolt startok száma. A valódi (a widget-el megjelenített) repülések száma a _Before Flight_ és _Flight Count_ mezők összege.                                                             |

A módosításokat a **Save** gombbal kell elmenteni.

![main](doc-img_BUV/BUV_Batteries_Edit_tx16s_26-09-27_15-07-05.png "Edit battery")

Az akkumlátorokat össze kell kapcsolni modellekkel, hogy a BatUse Widget csak azokat az akkumulátorokat jelenítse meg melyek ahhoz a modelhez kapcsolhatók. Csak azok a modellek jelennek meg amelyek képernyőjén ( Model UI) a BatUse widget beállításra került. Egy akkumulátorhoz több model is kapcsolható. A beállítást a **Save** gombbal menteni kell.

![assign](doc-img_BUV/BUV_Batteries_Assign_tx16s_26-09-27_15-12-09.png "Assign battery")

Az akkumulátort nem lehet törölni, de használatból ki lehet vonni. Az akkumulátorhoz kapcsolt modelek változatlanok maradnak, így amikor ismét munkára akarod fogni a nyugdíjazott akkumulátort a korábbi modeleknél kiválasztható lesz.

![retire](doc-img_BUV/BUV_Batteries_Retire_tx16s_26-09-27_15-13-10.png "Retire battery")

![towork](doc-img_BUV/BUV_Batteries_UnDelete_tx16s_26-09-27_15-17-06.png "Battery Undelete")

## Technikai adatok

[Leírás a használt állományok tartalmáról, helyéről, felépítéséről](TechDescription-hu)

## Hibaüzenetek jelentése, kezelése

### You have to install BattUse Widget.

BattUse Log Viewer script nem használható a BatUse Widget telepítése nélkül. A két alkalmazás szorosan együttműködik.

### You have to model settings in BattUse Widget. (Have to be .cfg file there.)

Jelenleg nincs egyetlen olyan model sem, aminek a képernyőjén szerepelne beállított BattUse Widget.

### Missing file(s) from batfiles dir.

Hiányzik a következő állományok egyike (vagy mindkettő). Tedd bármelyik modeled képernyőjére a BattUse widget-et. Ez a művelet automatikusan létrehozza (üresen) az alábbi hiányzó állományokat.

- batmodel.csv
- batteries.csv


## Licenc és felelősség

Ez a projekt a **GNU General Public License v3.0** feltételei szerint érhető el. A licenc teljes szövege a `LICENSE` fájlban található, amely többek között rögzíti, hogy a szoftver garancia nélkül („úgy, ahogy van”) kerül átadásra, és a fejlesztők nem vonhatók felelősségre a program használatából eredő esetleges károkért.
