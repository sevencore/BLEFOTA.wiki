# BflFwVerChecker class

## Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|private int |checkUpdate(android.content.Context context, java.lang.String targetVersion, java.lang.String serverVersion) |Check firmware update is needed. ||
|private void |initVersionInfo() |Initialize version information values. ||
|void |onReceive(android.content.Context context, android.content.Intent intent) |Compare firmware version information of the target device and the server updated asynchronously. ||

## Method Detail

### - checkUpdate

|checkUpdate |
|---|
|private int checkUpdate(android.content.Context context, java.lang.String targetVersion, java.lang.String serverVersion)|
| _Check firmware update is needed. TODO: Version information control by ascending order and so on._ |
|*Parameters* :|
|targetVersion - is firmware version information of the target device.|
|serverVersion - is firmware version information from the server. |

### - initVersionInfo

|initVersionInfo |
|---|
|private void initVersionInfo()|
| _Initialize version information values._ |

### - onReceive

|onReceive |
|---|
|public void onReceive(android.content.Context context, android.content.Intent intent)|
| _Compare firmware version information of the target device and the server updated asynchronously._ |
|*Specified by* :|
|onReceive in class android.content.BroadcastReceiver|
|*Parameters* :|
|context - is used to check running state of the firmware download service.|
|intent - identify each action of the broadcast. |