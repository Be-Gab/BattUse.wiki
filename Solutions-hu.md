# Felmerült problémák és megoldásaik

## [Hibás akkumulátor betöltés] (#1)

## [Model nevének módosítása] (#2)

---

## Hibás akkumulátor betöltés {#1}

Az SD kártyán az akkumulátorokat valamint a modelekkel való kapcsolatokat tartalmazó állományok helye a <mark>\WIDGETS\BattUse\batfiles</mark> mappa.
Fontos hogy a mezőket "," választja el a szöveges adatok idézőjelek között vannak (") és Linuxos (**LF**) sorvég jeleket kell használni. (NEM a Windows-os CRLF!)

## Model nevének módosítása {#2}

Ha a model nevét megváltoztatod azzal BattUse szempontjából egy új modelt hozol létre. Ha folytatni akarod a korábbi logolást és megőrizni a beállításokat át kell nevezned a ./models/[model neve].cfg állományt, a log állományokat (cserélni a régi model neveket az újra), valamint javítani kell a ./batfiles/batmodel.csv -ben a model nevét. Olvasde el az ide vonatkozó [Technikai leírást](TechDescription-hu)
