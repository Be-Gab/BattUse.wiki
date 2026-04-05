# BattUse

**Widget version:** 2026.04.04 - 1.0 RC0 - Test version  
Due to the lack of sufficient testing, the use of this widget in live flights is **not recommended** at this stage.

**Minimum required EdgeTx version:** 2.11.5 (recommended: 2.12.0)  
This widget uses LVGL for its graphical interface.  
Tested during development on a Radiomaster TX16S radio.

## Purpose / Features

- Flight count per battery  
- Flight logging  
- Customizable mAh-based flight time support  
- Backup battery management  
- Warnings on specific events

![FullScreen battery selection](doc-images/fullscr-showlog-A.png)
![FullScreen battery selection](doc-images/scr-sample_b.png)

## A few words about me

I only fly helicopters, and I created this widget for my own use.  
I have now reached a stage with the BattUse widget where I decided to share it — maybe it will be useful for others too.  
I see several possibilities for further development.  
I welcome constructive and polite feedback.  
This is my first published project, so please be gentle :-)

## Installation

Install the widget the same way as any other EdgeTx widget:  
Extract the contents of the downloaded `.zip` file into the `/WIDGETS/BattUse` folder on your radio.

### Prerequisites
- Flight modes must be used (Normal mode is mandatory)  
- A countdown timer must be configured

### Battery Files
Create your battery definition table(s) and place them in the `/WIDGETS/Battuse/batfiles` folder.

## Required Input Values

For full functionality the widget needs several telemetry channels, but it can also be used without telemetry.

Supported telemetry channels:
- Battery voltage  
- mAh consumed during flight  
- Peak current consumption (+AMP)

## Operation

With telemetry and a selected battery, the widget supports mAh-based flight timing.  
You can set a target landing battery percentage.  
The flight continues until the battery is physically disconnected — switching back to Normal mode does **not** end the flight.

### Operation without Telemetry
Flight log entries are still created. The end of the flight is detected when the model returns to Normal mode.  
mAh-based flight timing is not available.

### Operation without Selected Battery
mAh-based timing and automatic cycle counting are disabled.

## Widget Display-s

- Battery Name
- Battery Percent
- Fly Time
- Landing target	
- Last Use
- mAh Percent
- MAX Amp
- Product, Capacity
- Quick Select
- Start Count		

Sample pages:

![FullScreen battery selection](doc-images/scr-sample.png)

![FullScreen battery selection](doc-images/scr-sample_b.png)


## Battery Definition Table

The battery table can be created with any spreadsheet software or even a text editor.  
Format: **CSV**, columns separated by commas (`,`), line ending: **LF** (Unix).  
The file **must** contain the following header:

`"id,capacity,product,cells,maxVolt,earlyCount,count,firstStartDate,retireDate,lastStartDate"`

It is recommended to create one battery file per model (or one shared file if multiple models use the same batteries).  
File name is free (preferably model name), but the extension **must** be `.csv`.

Place the file in: `/WIDGETS/Battuse/batfiles/`

### Sample Battery File

[Download sample battery file here](files/demo_battery_file.csv)

You can select this file in Full Screen mode on the **Inputs** page under **Battery File**.

### Column Descriptions

- **id**: Unique battery identifier (max 6 alphanumeric characters, **must be unique**)  
- **capacity**: Battery capacity in mAh (1–99999, required)  
- **product**: Manufacturer name (max 12 characters)  
- **cells**: Number of cells (1–99, required)  
- **maxVolt**: Voltage of a fully charged cell (usually `4.2`, use higher for HV batteries)  
- **earlyCount**: Number of flights before using BattUse  
- **count**: Number of flights counted by BattUse (starts at 0)  
- **firstStartDate**: Date of first flight (admin field, format: YYYYMMDDHHMMSS)  
- **retireDate**: Retirement date (if filled, battery becomes unavailable)  
- **lastStartDate**: Date and time of last flight (automatically filled by BattUse)

**Date format used:** `YYYYMMDDHHMMSS`  
Example: `20260314103505`

## Flight Log

At the end of every flight, BattUse creates a log entry.  
Logs are saved monthly for easier handling.  
Log location can be set in **Behavior → Log Path**.

File name format: `FlyLog_[YYYYMM]_[model name].csv`  
Example: `FlyLog_202601_TRex 700X.csv`

### Log Columns

| Column            | Description |
|-------------------|-----------|
| startFly          | Flight start date and time |
| endFly            | Flight end date and time |
| flyTime           | Active flight time (based on timer) |
| batteryID         | Selected battery ID |
| batteryProduct    | Battery manufacturer |
| startCount        | Total flights on this battery (earlyCount + count) |
| startBatVolt      | Battery voltage at connection |
| startBatPercent   | Battery percentage at connection |
| endBatVolt        | Battery voltage at disconnection |
| endBatPercent     | Battery percentage at disconnection |
| mAmpFly           | mAh consumed during the flight |
| maxAmp            | Peak current (Amps) during the flight |

## Settings

All widget settings are available in **Full Screen** mode.  
To enter Full Screen: long-press any BattUse widget → select **Full screen**.

### Input Settings
- **Battery file**: Select your battery definition CSV file  
- **Battery Volt**: Telemetry channel for main battery voltage  
- **Used mAh**: Telemetry channel for consumed mAh  
- **Max Amp**: Telemetry channel for peak current  
- **Quick battery select channel**: Potentiometer (S1, S2, LS, RS, etc.) for quick battery selection  
- **Backup battery Volt**: Voltage threshold when main battery is disconnected  
- **Battery Cell**: Fallback cell count when no battery is selected  
- **Timer**: Must be a **countdown** timer

### Behavior Settings
- **Landing percent**: Target remaining battery percentage at landing  
- **Log Path**: Location of flight logs (`/LOG` or `/WIDGETS/Battuse/LOGS/`)  
- **Date format**: Display format for dates  
- Various warning and haptic settings

## Battery Selection Methods

### 1. Full Screen Selection
In Full Screen mode → **Select Bat** screen shows all batteries with details.

![FullScreen battery selection](doc-images/fullscr-select_battery.png)

### 2. Quick Select
If a **Quick battery select channel** is assigned, you can change batteries by turning a potentiometer while the Quick Select display is visible.

![Quick Select](doc-images/scr-quick-select.png)

## Available Displays

You can place multiple BattUse widgets on the same screen and assign different displays to each:

| Display                | Can be placed in Top area |
|------------------------|---------------------------|
| Battery Name           | No                        |
| Battery Percent        | Yes                       |
| Fly Time               | Yes                       |
| Landing target         | No                        |
| Last Use               | No                        |
| mAh Percent            | Yes                       |
| MAX Amp                | No                        |
| Product, Capacity      | No                        |
| Quick Select           | No                        |
| Start Count            | No                        |

## Flight Log Viewing

In **Full Screen** mode, tap the **Log** button to access the flight log.  
The most recent flights from the current month's log file are displayed.  
Tapping on any row shows detailed information about that specific flight.

Due to the widget’s limited runtime, only the most recent few flights are shown.

A more comprehensive and detailed log viewer will be available later as a separate **OneTime script**, which is currently in the planning stage.