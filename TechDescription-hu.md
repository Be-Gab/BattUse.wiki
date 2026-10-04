# BattUse

# BattUse Log Viewer

[To the English version](TechDescription)

Ebben a szakaszban olyan leírásokat találsz melyek bizonyos esetekben könnyebbé tehetik a használatot, ugyanakkor minimális informatikai tapasztalatot és nagy odafigyelést igényelő műveletek.

**Mindig készíts mentést, tanulmányozd a minta állományokat!**

## Technikai adatok

Az akkumulátorok és model kapcsolataik a BattUse Widget ./batfiles mappájában található fájlokban vannak tárolva.

*batteries.csv* : Az akkumulátorok listája és adatai.

*batmodel.csv* : A model és akkumulátor kapcsolatokat tartalmazza.

Figyelem a fájlok a sorok Unix sorvég jelekkel (**LF**) vannak határolva. Kézzel módosítani körültekintést igényel. **Mindig készíts mentést!** 

<u>A scriptek a hibás állományokat, hibásan kitöltött mezőket nem tolerálják.</u>

**Ezeket a fájlokat biztonsági okokból érdemes időnként archiválni!**

## Model beállítások

A model beállítások (Inputs,Behavier) a widget mappájában /WIDGETS/BattUse/models/\[MODELL\_NEVE\].cfg nevű, csv típusú állományban kerülnek tárolásra. Ennek az állománynak a másolásával könnyen hozhatod létre hasonló modellek azonos beállításait, illetve a beállítások mentését, archiválását is megvalósíthatod. A file nevében a model nevének pontosnak kell lennie!

Tartalmát soha ne módosítsd kézzel\!

## Repülési napló

Minden repülés végén bejegyzést készít a BattUse ami az alább ismertetett adatokat tartalmazza. Napi repülés napló készül az egyszerűbb kezelhetőség érdekében.

Mentési helye beállítható a "Behavier” / “Log Path" mezőben.  

A repülés napló CSV típusú, az oszlopokat “,” választja el, sorvég jel **LF** , kötelezően tartalmazza a fejléc sort. Bármely táblázat kezelővel beolvasható, feldolgozható. 

A repülés naplót tartalmazó file neve: 
"FlyLog\_"\[YYYYMMDD\]\_\[model name\].csv 
Például: "FlyLog\_20260131\_TRex 700X.csv"

A repülés napló az alábbi oszlopokat tartalmazza.

| Mező            | Leírás                                                                                   |
| --------------- | ---------------------------------------------------------------------------------------- |
| startFly        | A repülés kezdetének dátuma, ideje.                                                      |
| endFly          | A repülés befejezésének dátuma, ideje.                                                   |
| flyTime         | A repülés aktív ideje, ameddig a model nem Normal Mode-ban volt. Timer alapján.          |
| batteryID       | A kiválasztott, használt akkumulátor egyedi azonosítója.                                 |
| batteryProduct  | A kiválasztott, használt akkumulátor gyártójának megnevezése.                            |
| startCount      | Hányadik repülése volt az akkumulátornak ( batteryfile.earlyCount \+ batteryfile.count ) |
| startBatVolt    | Az akkumulátor feszültsége csatlakoztatása pillanatában.                                 |
| startBatPercent | Az akkumulátor töltöttségi százaléka a feszültsége alapján csatlakoztatása pillanatában. |
| endBatVolt      | Az akkumulátor feszültsége leválasztása pillanatában.                                    |
| endBatPercent   | Az akkumulátor töltöttségi százaléka a feszültsége alapján leválasztása pillanatában.    |
| mAmpFly         | A start során kirepült mAh mennyisége.                                                   |
| maxAmp          | A start során a legnagyobb pillanatnyi fogyasztás, Amperben.                             |

## Akkumulátorokat és tulajdonságaikat tartalmazó táblázatról

A legjobb mód a "BattUse Log Viewer" tool scrip használatával kialakítani az akkumulátorokat tartalmazó listát, de kézzel is megteheted, ami az első használatba vétel során lehet gyorsabb.
A táblázat bármely táblázat kezelővel, de akár egy szövegszerkesztővel is elkészíthető, formátuma csv, az oszlopokat "," választja el, sor végjel **LF** (Unix),  kötelezően az alábbi fejlécet tartalmazza:  *“id,maxCapacity,product,cells,maxVolt,earlyCount,count,firstStartDate,retireDate,lastStartDate,capacity"*

Az oszlopokban szereplő karakteres adatok kötelezően idézőjelek között szerepelnek. Nézd a minta állományt!

Az elkészített táblázatot a /WIDGETS/Battuse/batfiles mappába kell tenni, kötelezően **batfiles.csv** néven.
Az akkumulátorok a táblázatban található sorrendben jelennek meg a kiválasztás során.

### Akkumulátorokat tartalmazó minta táblázat

[Egy minta táblázatot letölthetsz innen.](https://github.com/Be-Gab/BattUseTest/raw/refs/heads/main/demo_batteries.zip)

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

A táblázatban kötelezően használandó dátum formátum : 
**YYYYMMDDHHMMSS** példa: 20260314103505

## Akkumulátorokat modelekhez kapcsoló táblázatról

A legjobb mód a "BattUse Log Viewer" tool scrip használatával kialakítani az akkumulátorokat modelekkel összekapcsoló listát, de kézzel is megteheted. Ez az első használatba vétel során lehet gyorsabb.
A táblázat bármely táblázat kezelővel, de akár egy szövegszerkesztővel is elkészíthető, formátuma csv, az oszlopokat "," választja el, sor végjel **LF** (Unix),  kötelezően az alábbi fejlécet tartalmazza:  

*"batID,modelName"*

A mezők tartalma karakteres ezért idézőjelek között szerepelnek az adatok, lásd a minta táblát!

### Akkumulátorokat modelekhez kapcsoló táblázat oszlopainak leírása

**Figyelem!** A program nem ellenőrzi az adatokat, azokat helyesnek várja el. Hibás adatok hibás működést eredményeznek.
Egy akkumulátorhoz több model is kapcsolható, több sorban.

| Mező neve     | Leírás                                                                                                                                                                                       |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **batID**     | Az akumulátor táblában megadott akkumulátor "id" mező értéke.                                                                                                                                |
| **modelName** | Az akkumulátorhoz kapcsolt model neve. Csak azok a modelek értelmezettek, melyek képernyőjén beállításra került a BattUse Widget (létezik a [model neve].cfg file a BattUse/models mappában) |

### Akkumulátorokat modelekhez kapcsoló minta táblázat

[Egy minta táblázatot letölthetsz innen.](https://github.com/Be-Gab/BattUseTest/raw/refs/heads/main/demo_batmodel.zip)
