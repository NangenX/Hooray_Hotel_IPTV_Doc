# Client Management Setting

>Introduction

![Client Menu](_images/client/client_1.png ':size=40%')

In `Client Menu`, the administrator needs to configure the corresponding equipment information in `Room Category`, `Room Information` and `Room Status` and operate the check-in and check-out of visitors.

## Room Category

>Introduction

![Room Category](_images/client/client_2.png ':size=80%')

In `Room Category`, the administrator needs to set the logical classification name, in Hooray hotel IPTV logical classification named for distinguishing equipment belonging to different floors or different usage, for example, there are more than one piece of equipment placed on the 1st floor, then set the classification name for L1, and so on.

Press `Add` button to create the `Room Category`

![Room Category - Add](_images/client/client_3.png ':size=80%')

1. <font color="red">**Group Name**</font>: In `Group Name`, the administrator sets the logical category name.

## Room Information

>Introduction

![Room Information](_images/client/client_4.png ':size=80%')

In `Room Information`, this page displays all the current online and offline devices, the administrator can manage the device name and `WIFI hotspot status` (abandoned) through this page, and in the device list, you can view the classification to which the device belongs, the corresponding room number and other device information and so on.

Press `Add` button to create the `Room Information`

![Room Information - Add](_images/client/client_5.png ':size=40%') ![Room Information - Edit](_images/client/client_6.png ':size=40%')

<font color="red">**MAC Address**</font> In `Mac Address`, if the device is not in Room Information, then it can be added manually by entering the MAC address, and if the device has been discovered by the hotel IPTV server, the MAC can only be viewed.

<font color="red">**IP**</font> In `IP`, displays information about the IP address of the last time the device was online.

<font color="red">**Room Name**</font> In `Room Name`, enter the name of the room to which the device belongs.

<font color="red">**Room Category**</font> In `Room Category`, select the room category to which the device belongs.

<font color="red">**WiFi**</font> In `WIFI`, the administrator can ON and OFF the device hotspot function, and can set the hotspot function WIFI name and password. Due to Google's protection for Android this feature can no longer be enabled.


## Room Status

>Introduction

![Room Status](_images/client/client_7.png ':size=80%')

In the Room Status page, the administrator can operate the check-in and check-out of the corresponding equipment, and the unchecked-in equipment can view the information of the previously checked-in customers and their consumption records. The checked-in devices can operate online orders, consumption records, edit guest information, view previous check-in records and check-out operations.

![Room Status Check-In Status](_images/client/client_8.png ':size=50%')

<font color="red">**Request**</font> Click the `request` button, will jump to the guest's current booking operation page, in the page, administrator can view the guest's booking of the room, the administrator through the operation button to confirm the order or delete the order. After the corresponding operation, the result will be returned to the guest and presented status of the hotel app.

<font color="red">**Consume**</font> Click `Consume` button will redirect you to the guest's current consumption record page, which displays the current guest's completed order from app.

<font color="red">**Edit**</font> Click `Edit` button, the administrator can reset the name of the check-in guest and the welcome message.

<font color="red">**Records**</font> Click `Record` button, administrator can view the device check-in record, including the name of the occupant, check-in time, check-out time and consumption record.

<font color="red">**Check-Out**</font> After clicking the `Check-Out` button, the device automatically enters the Check-Out state, in which all services are unavailable.

![Room Status Check-In Status](_images/client/client_9.png ':size=80%')

<font color="red">**Check-In**</font> Click the `Check-In` button, the administrator needs to fill in the name of the check-in customer and the welcome message displayed on the big screen. The greetings available in the list are configured in `Custom Setting` → `Welcome Words`.

## Device Management

> Introduction

![Device Management](_images/client/client_10.png ':size=80%')

In `Room Information`, the device list is enhanced with device management capabilities. When a set-top box reports its status, the administrator can remotely operate the device without entering the guest room, which greatly reduces the IT maintenance cost.

### Device Telemetry

The device list shows the real-time telemetry reported by each set-top box, including **CPU usage** and **memory usage**, so that the administrator can quickly spot devices with performance problems (e.g. stuck or high memory usage).

### Device Detail

![Device Detail](_images/client/client_11.png ':size=80%')

Click the device `Detail` button to open the device detail dialog. The information is grouped so that the administrator can read it quickly:

- **Device information**: room name, MAC address, IP address, APK version and device model.
- **Status**: whether the box is online, the last online time and the last command.
- **Command history**: the latest 10 commands with their status and time. A command that returned a log shows a `View Log` button.
- **View Log**: opens the returned log text in a separate dialog, so the detail dialog keeps its height.
- **CPU / memory**: gauges with the usage reported by the box.

### Device Commands

With the command button on a device row, the administrator can control the box without entering the guest room:

| Command | Description |
|---|---|
| **reboot** | Remotely restart the set-top box. |
| **clear_guest_data** | Clear the guest data of third-party apps on the device (e.g. Netflix/YouTube login state and cache). The packages to be cleaned are controlled by the check-out cleaning whitelist configured on the `Room Information` page (see `Check-Out Cleaning Whitelist`). |
| **get_telemetry** | Ask the device to immediately report its current running status (CPU/memory usage). |
| **get_logs** | Ask the device to return its log text (up to 100KB). The returned content can be viewed with `View Log` in the command history. |

**Command status**: `Pending` (queued, not yet picked up by the box) -> `Sent` (delivered) -> `Success` or `Failed`. A command that is never picked up becomes `Expired`.

> **Note**: the buttons for functions the box has not declared are disabled; `reboot` is always available. The declared functions are reported by the box itself, so a box that never reported them shows only `reboot` as usable.

> **Note**: checking a room in cancels the pending commands of that room, so an operation prepared for the previous guest is not executed for the new one.

### Manual Batch Cleaning

![Manual Batch Clean](_images/client/client_12.png ':size=80%')

On the device list, the administrator can select multiple devices and perform **manual batch cleaning** (`clear_guest_data`), which is usually used before a new guest checks in to protect the privacy of the previous guest. After the command is sent, the result of each device is listed in a separate dialog.

### Check-Out Cleaning Whitelist

![Check-Out Cleaning Whitelist](_images/client/client_13.png ':size=80%')

The check-out cleaning whitelist is configured on the `Room Information` page: press the `Whitelist` button to open the whitelist dialog, and enter the package names of the third-party apps to be cleaned (separated by commas, e.g. `com.netflix.ninja,com.google.android.youtube`). When a guest checks out (or a cleaning command is triggered), the terminal will clear the data of these packages locally. Leave it empty to disable automatic check-out cleaning.