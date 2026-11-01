# BattUse Log Viewer

[To the Hungarian version](LogViewer-hu)

Widget version: 2026.10.01. 1.0 RC0 - Test version
In its current state, due to insufficient testing, the use of the widget in live operation is not recommended. At the same time, I am not aware of any situation where a Widget error would affect flight safety. I have been using it for months without any problems.

Minimum required EdgeTx version: 2.11.5, the latest is recommended.
The Widget uses LVGL graphical display.
Developed and tested on a Radiomaster TX16S radio.

[Technical description](TechDescription)

[Solutions for common errors](Solutions)

## Related Widget Script : BatUse

[BattUse Widget wiki page](Home)
Without the installed BatUse Widget, Log Viewer cannot be used.

## Purpose of the application / services

- Editing the battery list (New, Edit, Retire, Assign to Model)
- Querying the flight log
- Periodic summarization of flight data

## Installation and commissioning steps

Install in the usual way, similar to other OneTime scripts, unpack the contents of the downloaded zip into the /SCRIPTS/TOOLS/BattUseView folder.

## Starting the Script

![appstart](doc-img_BUV/BUV_App_Start_tx16s_26-09-27_14-54-47.png "App Start")

## Querying the flight log

By clicking the "Log" button, previous flight data can be accessed.

![logmonths](doc-img_BUV/BUV_Flight_Logs_Months_tx16s_26-09-27_14-55-44.png "Month logs")

By clicking on the year-month row, the days in the month when logged flights occurred with the selected model are displayed.

![logdays](doc-img_BUV/BUV_Flight_Logs_Days_tx16s_26-09-27_14-56-14.png "Flight logs days")

By clicking on the date, the flights of the day are visible with their more important data.

![oneday](doc-img_BUV/BUV_Flight_Logs_OneDay_tx16s_26-09-27_14-56-48.png "Flight logs one day")

By clicking on the daily flight, all available data of the flight are visible.

![flightlogs](doc-img_BUV/BUV_Flight_Logs_Flight_tx16s_26-09-27_14-58-44.png "Flight logs flight")

## Summarized flight data

After selecting the model (if there are log entries), a summary can be prepared for the pre-set periods or with individually set start and end dates.

![stat](doc-img_BUV/BUV_Stat_tx16s_26-09-27_14-59-35.png "Stat")

The summarized data of the selected period.

![total](doc-img_BUV/BUV_Stat_Total_tx16s_26-09-27_15-00-23.png "Stat total")

By clicking the BatStat button, the summarized data are also available per used battery. The bar under the battery name shows the usage ratio of the given battery compared to the most frequently used battery.

![batstat](doc-img_BUV/BUV_Stat_Total_BatStat_tx16s_26-09-27_15-01-27.png "Stat batteries")

By clicking on the battery, the summarized data of the battery are visible.

![batdetails](doc-img_BUV/BUV_Stat_Total_BatDetails_tx16s_26-09-27_15-02-34.png "Stat battery details")

## Battery list

The list of batteries in use.

![bat](doc-img_BUV/BUV_Batteries_tx16s_26-09-27_15-04-02.png "Battery list")

The list can be filtered by the number of battery cells and by the battery status. Possible statuses are **In use** and **Withdrawn from use**.

![filter](doc-img_BUV/BUV_Batteries_Filter_tx16s_26-09-27_15-16-47.png "Filter battery")

With the "**Add Battery**" button, a new battery can be registered
The battery ID is the name of the battery that you should preferably also display on the battery. (Tip: place the identifier on the battery so that you can still read it when it is already in place in the model.)

**The battery identifier must be unique and cannot be modified later!**

![add](doc-img_BUV/BUV_Batteries_Add_tx16s_26-09-27_15-09-25.png "Add battery")

The further data of the battery can be modified later.

More important fields:

| Field         | Field content                                                                                                                                                                                                                    |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Product       | the manufacturer of the battery                                                                                                                                                                                                  |
| Capacity      | The capacity of the battery given as factory data, which can be read on the battery.                                                                                                                                             |
| Use Capacity  | The maximum capacity intended to be used from the battery. Its value should be determined based on the condition of the battery, the starts completed, and modified if necessary. It cannot be higher than the "Capacity" field. |
| Before Flight | the number of starts of the battery before the BattUse Widget started counting the number of flights                                                                                                                             |
| Flight Count  | The number of starts counted by the BatUse Widget. The real (displayed by the widget) number of flights is the sum of the _Before Flight_ and _Flight Count_ fields.                                                             |

The modifications must be saved with the **Save** button.

![main](doc-img_BUV/BUV_Batteries_Edit_tx16s_26-09-27_15-07-05.png "Edit battery")

The batteries must be linked to models so that the BatUse Widget only displays those batteries that can be connected to that model. Only those models appear on whose screen (Model UI) the BatUse widget has been set up. Multiple models can be linked to one battery. The setting must be saved with the **Save** button.

![assign](doc-img_BUV/BUV_Batteries_Assign_tx16s_26-09-27_15-12-09.png "Assign battery")

The battery cannot be deleted, but it can be withdrawn from use. The models linked to the battery remain unchanged, so when you want to put the retired battery back to work, it will be selectable for the previous models.

![retire](doc-img_BUV/BUV_Batteries_Retire_tx16s_26-09-27_15-13-10.png "Retire battery")

![towork](doc-img_BUV/BUV_Batteries_UnDelete_tx16s_26-09-27_15-17-06.png "Battery Undelete")

## Technical data

[Description of the content, location, and structure of the used files](TechDescription)

## Meaning and handling of error messages

### You have to install BattUse Widget.

BattUse Log Viewer script cannot be used without the installation of the BatUse Widget. The two applications work closely together.

### You have to model settings in BattUse Widget. (Have to be .cfg file there.)

Currently there is not a single model on whose screen a configured BattUse Widget is present.

### Missing file(s) from batfiles dir.

One (or both) of the following files is missing. Place the BattUse widget on the screen of any of your models. This operation automatically creates (empty) the missing files below.

- batmodel.csv
- batteries.csv

## License & Disclaimer

This project is licensed under the terms of the **GNU General Public License v3.0**. 

The full text of the license is available in the `LICENSE` file. Please note that the software is provided "as is", without warranty of any kind. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.
