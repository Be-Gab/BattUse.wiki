# Test method and data for Companion

[Test data, download this!](https://github.com/Be-Gab/BattUseTest/raw/refs/heads/main/BattUse_test_data.zip)

## Install

It is expected that the latest Companion program is installed on your computer, with a created and setted TX16S radio.

Copy *BattUse* widget to companion SDcard /WIDGETS/BattUse directory. 

Copy *BattUse Log Viewer* to companion SDcard /SCRIPTS/TOOLS directory. 

Copy the *BUtest.lua* from the zip to companion SDcard /SCRIPTS/MIXES directory.
Soha ne használd, telepítsd ezt a programot éles használatba, ne töltsd a rádióadódra!

## Test data

Download the test data and uzip into /WIDGETS/BattUse, overwrite the files in next directories:

- /WIDGETS/BattUse/LOG

- /WIDGETS/BattUse/models

- /WIDGETS/BattUse/batfiles

## Use in companion

1. Start companion

2. Create new "Models and settings" file. Companion menu: File / New ( Ctrl+N )

3. Companion menu : Models / Import model ( Ctrl + Alt + O ). Select *BattUse Test.yml* file from the zip file and press Open button. (Ez a model a saját napi használatban lévő beállítasaimon alapul, érdemes megnézni, de módosítás nélkül ne használd a saját rádiódon.)

4. Companion menu : File / Save ( Ctrl + S ), save "Models and settings" file.

5. Right click on "BattUse Test" model, click on *Simulate Model* menu

## Test steps

A BUtest.lua létrehoz 3 szimulált telemetria csatornát:

BU_V néven az akkumulátor feszültsége, ami az **S1** tekerővel lehet állítani.

BUmA néven a repülés során fogyasztott miliAmper értéke. (állítható 0-5000 mA-ig) Értéke a ball oldali csuszkával (**LS**) állítható.

BU_A néven a repülés legmagasabb pillanatnyi fogyasztása, Amper. Véletlenszerű érték, kézzel nem módosítható.

A repülés mód változtatásához használd az **SE** kapcsolót.

Itt egy rövid videó egy teljes repülési ciklusról:
