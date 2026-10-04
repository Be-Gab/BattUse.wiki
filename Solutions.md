# Problems that have arisen and their solutions

---

## Incorrect battery loading

The location of the files containing the batteries as well as the connections with the models on the SD card is the <mark>\WIDGETS\BattUse\batfiles</mark> folder.
It is important that the fields are separated by ",", the textual data are between quotation marks (") and Linux (**LF**) line endings must be used. (NOT the Windows CRLF!)

## Changing the model name

If you change the name of the model, from the perspective of BattUse you create a new model. If you want to continue the previous logging and preserve the settings, you must rename the ./models/[model name].cfg file, the log files (replace the old model names with the new one), and also correct the model name in ./batfiles/batmodel.csv. Read the related [Technical description](TechDescription)
