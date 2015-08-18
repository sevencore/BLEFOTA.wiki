# BflUtil class

## Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|static boolean |checkFileName(java.lang.String fileVerName) |Check the format of the firmware file name: 00-00-00 ||
|static boolean |checkFileSize(java.lang.String filePath) |Check the maximum file size of the firmware data. ||
|static int |compareVersion(java.lang.String firmwareVersion, java.lang.String firmwareNewVersion) |Compare version information. ||
|static java.lang.String |extractVersionName(java.lang.String fileName) |Extract the firmware version information from the file name. ||
|static boolean	|isServiceRunning(android.content.Context context, java.lang.Class className) |Check service running status. ||

## Method Detail

### - checkFileName

|checkFileName |
|---|
|public static boolean checkFileName(java.lang.String fileVerName)|
| _Check the format of the firmware file name: 00-00-00_ |
|*Parameters* :|
|fileVerName - is the firmware version formed into file name.|
|*Returns* :|
|true, if the firmware name conforms to the rules. |

### - checkFileSize

|checkFileSize|
|---|
|public static boolean checkFileSize(java.lang.String filePath)|
| _Check the maximum file size of the firmware data._ |
|*Parameters* :|
|filePath - is the pull path of the firmware data saved.|
|*Returns* :|
|true, if the firmware file size is small than 100 KB. |

### - compareVersion

|compareVersion|
|---|
|public static int compareVersion(java.lang.String firmwareVersion, java.lang.String firmwareNewVersion)|
| _Compare version information. When version information format is AA-BB-CC, AA: Major update BB: Minor update CC: Minor update_ |
|*Parameters* :|
|firmwareVersion - is current firmware version of the target device.|
|firmwareNewVersion - is new firmware version from the server.|
|*Returns* :|
|the information of update type. |

### - extractVersionName

|extractVersionName|
|---|
|public static java.lang.String extractVersionName(java.lang.String fileName)|
| _Extract the firmware version information from the file name._ |
|*Parameters* :|
|fileName - is the full name including extension.|
|*Returns* :|
|file name without the extension. |

### - isServiceRunning

|isServiceRunning|
|---|
|public static boolean isServiceRunning(android.content.Context context, java.lang.Class className)|
|Check service running status.|
|*Parameters* :|
|context - is gettable from caller application.|
|className - is the name of service class.|
|*Returns* :|
|If service is running, return true. |