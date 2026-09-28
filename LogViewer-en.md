# BattUse Log Viewer
[Magyar nyelvű változat](Home-hu.md)

Widget version: 2026.10.01. 1.0 RC0 \- Test version  
The widget is not recommended for use in production in its current state due to the insufficient amount of testing.

Minimum required EdgeTx version: 2.11.5, recommended: 2.12.0 or newer
The Widget uses LVGL for graphical rendering.  
Tested during development on a Radiomaster TX16S radio.

## Related Widget Script : BatUse
[BattUse Widget wiki page](https://www.example.com)
Log Viewer cannot be used without the BatUse Widget installed.


## Application purpose / features
- Battery list management (Add, Edit, Retire, Assign to Model)
- Flight log query
- Periodic summaries of flight data	

## Installation and setup
Install in the usual way. As with the other OneTime scripts, extract the contents of the downloaded zip file into the /SCRIPTS/TOOLS folder.

## Starting the script
![main](doc-img_BUV/BUV_App_Start_tx16s_26-09-27_14-54-47.png "App start" )



## Flight log query
Click the "Log" button to access previous flight data.

![main](doc-img_BUV/BUV_Flight_Logs_Months_tx16s_26-09-27_14-55-44.png "Flight logs months" )

Clicking the year-month row displays the days in that month on which a logged flight was recorded with the selected model.

![main](doc-img_BUV/BUV_Flight_Logs_Days_tx16s_26-09-27_14-56-14.png "Flight logs days" )

Clicking the date displays the flights for that day with their most important data.

![main](doc-img_BUV/BUV_Flight_Logs_OneDay_tx16s_26-09-27_14-56-48.png "Flight logs one day" )

Clicking a flight for the selected day displays all available data for that flight.

![main](doc-img_BUV/BUV_Flight_Logs_Flight_tx16s_26-09-27_14-58-44.png "Flight logs flight" )

## Flight statistics
After selecting a model (if log entries are available), a summary can be generated for the predefined periods or for a custom start and end date.

![main](doc-img_BUV/BUV_Stat_tx16s_26-09-27_14-59-35.png "Stat" )

Summary of the selected period.

![main](doc-img_BUV/BUV_Stat_Total_tx16s_26-09-27_15-00-23.png "Stat total" )

By clicking the BatStat button, the summary data is also available for each battery used. The bar below the battery name shows the usage ratio of that battery relative to the most frequently used battery.

![main](doc-img_BUV/BUV_Stat_Total_BatStat_tx16s_26-09-27_15-01-27.png "Stat batteries" )

Clicking a battery displays its summary data.

![main](doc-img_BUV/BUV_Stat_Total_BatDetails_tx16s_26-09-27_15-02-34.png "Stat battery details" )

## Battery list
List of batteries currently in use. 

![main](doc-img_BUV/BUV_Batteries_tx16s_26-09-27_15-04-02.png "Battery list" )

The list can be filtered by the number of battery cells and by battery status. The available statuses are **In use** and **Retired**.

![main](doc-img_BUV/BUV_Batteries_Filter_tx16s_26-09-27_15-16-47.png "Filter battery" )

A new battery can be added using the "Add Battery" button.
The battery ID is the name of the battery, which should preferably also be marked on the battery itself. The ID must be unique and cannot be modified later.

![main](doc-img_BUV/BUV_Batteries_Add_tx16s_26-09-27_15-09-25.png "Add battery" )

The battery's additional data can be modified later.
Important fields:
- Product: the battery manufacturer
- Capacity: The battery capacity specified by the manufacturer, as indicated on the battery.
- Use Capacity: The maximum capacity intended to be used from the battery. Its value should be determined and adjusted as necessary based on the condition of the battery and the number of starts performed. It cannot be higher than the "Capacity" field.
- Before Flight: the number of starts performed by the battery before the BattUse Widget started counting flights
- Flight Count: The number of starts counted by the BatUse Widget. The actual number of flights (displayed by the widget) is the sum of the _Before Flight_ and _Flight Count_ fields.
Changes must be saved using the **Save** button.
![main](doc-img_BUV/BUV_Batteries_Edit_tx16s_26-09-27_15-07-05.png "Edit battery" )

Batteries must be linked to models so that the BatUse Widget only displays batteries that can be assigned to the selected model. Only models whose screen (Model UI) has the BatUse widget configured are displayed. Multiple models can be assigned to one battery. The setting must be saved using the **Save** button.

![main](doc-img_BUV/BUV_Batteries_Assign_tx16s_26-09-27_15-12-09.png "Assign battery" )

Batteries cannot be deleted, but they can be retired. The models linked to the battery remain unchanged, so when you want to put a retired battery back into service, it will be available for selection with the previously assigned models.

![main](doc-img_BUV/BUV_Batteries_Retire_tx16s_26-09-27_15-13-10.png "Retire battery" )
![main](doc-img_BUV/BUV_Batteries_UnDelete_tx16s_26-09-27_15-17-06.png "Battery Undelete " )

### Technical data
The battery-to-model assignments are stored in files located in the BattUse Widget ./batfiles folder. 
- batteries.csv : List and data of the batteries.
- batmodel.csv : Location of the model-to-battery assignments.
Please note that the files use Unix line endings (LF). Manual modification requires caution. Always make a backup! The scripts do not tolerate corrupted or missing files.
**For safety reasons, it is recommended to archive these files periodically!**

## Meaning and handling of error messages
### You have to install BattUse Widget.
LogVewer script cannot be used without the BatUse Widget installed. The two applications work closely together.

### You have to model settings in BattUse Widget. (Have to be .cfg file there.)
There is currently no model whose screen contains a configured BattUse Widget.

### Missing file(s) from batfiles dir.
One or both of the following files is missing:
- batmodel.csv
- batteries.csv
