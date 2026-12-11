# System Setting

>Introduction

![System](_images/setting/setting_1.png) 

In `System`, the administrator can modify the IPTV system information, including the import of authorization information, the database being backed up, and the security settings of external API interface.

## Setting

>Introduction

![Setting - Setting ](_images/setting/setting_2.png) 

In `Setting`, the administrator configures the basic information that needs to be synchronized to the terminal, the background image of each hierarchical page, Time Format and some other detailed parameters.

<font color="red">**Monetary Unit**</font>: In the `Monetary Unit`, the administrator enters the local equivalent of the dollar sign, which is used to display the local dollar sign in Shopping.

<font color="red">**Paid Days**</font>: In `Paid Days`, When the guest clicks to purchase a live package or an movie, it is the set expiration time.

<font color="red">**Consumption Mode**</font>: In `Consumption Mode`, In Consumption Mode, the administrator selects the guest's payment method. In `Prepaid consumption`, when the guest consumes, they need to recharge the amount to the account first. Only when there is enough amount in the account can they consume. If the amount is insufficient, they cannot consume. In `Advance Consumption`, guests can consume without recharge, and the consumption is recorded in the room amount in the form of accounts receivable.

<font color="red">**Home Page Show**</font>: In `Home Page Show`, the administrator selects the way the home page background is displayed in the drop-down list. When Image is selected, the uploaded background image is displayed. When Video is selected, the uploaded video file is displayed.

<font color="red">**Time Format**</font>: In `Time Format`, the administrator manually sets the time format displayed on the front end.

<font color="red">**Favorite Operation**</font>: In `Favorite Operation`, Administrators set whether to clear the favorite list saved by the guest when checking out.

<font color="red">**Request ring**</font>: In `Request ring`, the administrator uploads the corresponding order alert tone. Currently deprecated due to browser technical factors.

<font color="red">**Welcome Background**</font>: In `Welcome Background`, the administrator needs to upload the welcome background picture which will be synchronized to the TV side.

<font color="red">**Home Background**</font>: In `Home Background`, the administrator needs to upload the home background picture which will be synchronized to the TV side.

<font color="red">**Secondary Menu Background**</font>: In `Secondary Menu Background`, the administrator needs to upload the secondary menu background picture which will be synchronized to the TV side.

<font color="red">**LOGO**</font>: In `LOGO`, the administrator needs to upload the logo picture which will be synchronized to the TV and mobile side.

<font color="red">**Live Player Watermark**</font>: This feature is currently deprecated.

<font color="red">**Vod Player Watermark**</font>: This feature is currently deprecated.

<font color="red">**City**</font>: In `City`, the administrator inputs the corresponding city name, and the IPTV server will get the weather information and forward it to different terminals.

<font color="red">**Enable Remote Assistance**</font>: This feature is currently deprecated.

<font color="red">**Protocol**</font>: In `Protocol`, select the live streaming protocol used by the terminal devices (e.g. `http`, `udp`, `rtsp`).

<font color="red">**Operator Number**</font>: In `Operator Number`, enter the unique operator number required for system maintenance and technical support. **Once filled in, it cannot be modified.**

<font color="red">**PMS**</font>: In `PMS`, select the PMS (Property Management System) integration mode:
- `None`: PMS integration is disabled.
- When a PMS type is selected, fill in the `PMS Server Info` (the PMS server address). The IPTV system will integrate with the PMS (e.g. for automatic check-in/check-out and bill synchronization). The switch, address and port of the PMS are configured by the administrator.

## Server Information

> Introduction

![Server Information](_images/setting/server_1.png ':size=80%')

`Server Information` shows the live status of the server that hosts the IPTV system. The page reads the values from the server and refreshes automatically every 3 seconds:

- **OS**: architecture, data model, description, vendor and version of the operating system.
- **CPU**: model, frequency and cache of each core, with user / system / combined / idle usage.
- **Rigid Disk**: used, total and available space of each partition, with a usage bar.
- **Net**: address, type, current download/upload rate, MAC address and cumulative traffic of each network interface.

> **Note**: a dash means the value is not available at that moment. Refreshing pauses while the browser tab is in the background and resumes when it becomes visible again.


## Version

>Introduction

![APK Version Management](_images/setting/setting_3.png) 

In APK Version Management. Administrators can configure upgrade policies for different terminals, supporting both mandatory and non-mandatory upgrade methods.

Press `APK Upgrade` button will upload the apk, After clicking the APK upgrade button, an upload page will pop up. After selecting the APK file to be upgraded, the system will automatically process the file version information and display it in the upgrade list. The administrator needs to check if it is correct.

> **Note**: The APK upload supports chunked (resumable) upload with progress display, so large APK files can be uploaded reliably even on unstable networks; an interrupted upload can continue instead of restarting.

## Streaming Media Setting

![Streaming Media Setting](_images/setting/streaming_1.png ':size=80%')

In `Streaming Media Setting`, the administrator configures the streaming media server used by the terminal devices to play live streams.

> **Note**: this page is normally not modified after deployment. Change it only when the streaming server has been moved - the warning at the top of the page is shown for that reason.

<font color="red">**Streaming IP**</font>: In `Streaming IP`, enter the IP address of the streaming media server.

<font color="red">**Streaming Port**</font>: In `Streaming Port`, enter the port of the streaming media server.

The timeshift (time-shifted TV) fields are not shown on this page in the current version.


## Data Charts

> Introduction

![Data Charts](_images/setting/charts_1.png ':size=50%')


In `Data Charts`, administrators can view the operating statistics of the IPTV system, including:

- **Turnover Statistics**: the total business revenue statistics.
- **VOD Statistics**: statistics of the video-on-demand plays.
- **Consumption Type**: statistics grouped by consumption type.
- Monthly bar charts and pie charts, filterable by year.
