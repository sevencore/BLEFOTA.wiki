# IBflFwDownloadSvc interface

## Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat, double aDouble, java.lang.String aString) |Demonstrates some basic types that you can use as parameters and return values in AIDL. ||
|void |getFirmwareUrl() |Get firmware download URL ||
|boolean |initDownloader() |Initialize Firmware downloader ||

## Method Detail

### - basicTypes

|basicTypes |
|---|
|void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat, double aDouble, java.lang.String aString) throws android.os.RemoteException|
| _Demonstrates some basic types that you can use as parameters and return values in AIDL._ |
|*Throws* :|
|android.os.RemoteException |

### - getFirmwareUrl

|getFirmwareUrl |
|---|
|void getFirmwareUrl() throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - initDownloader

|initDownloader |
|---|
|boolean initDownloader() throws android.os.RemoteException|
|*Throws* :|
android.os.RemoteException |