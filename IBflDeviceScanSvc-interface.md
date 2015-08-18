# IBflDeviceScanSvc interface

## Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat, double aDouble, java.lang.String aString) |Demonstrates some basic types that you can use as parameters and return values in AIDL. ||
|boolean |initScan() |Scanning initialization ||
|void |setScanPeriod(long period) |Set scanning period by given period ||
|void |setScanState(boolean enable) |Set scan state ||

## Method Detail

### - basicTypes

|basicTypes |
|---|
|void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat, double aDouble, java.lang.String aString) throws android.os.RemoteException|
| _Demonstrates some basic types that you can use as parameters and return values in AIDL._ |
|*Throws* :|
|android.os.RemoteException |

### - initScan

|initScan |
|---|
|boolean initScan() throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - setScanPeriod

|setScanPeriod |
|---|
|void setScanPeriod(long period) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - setScanState

|setScanState |
|---|
|void setScanState(boolean enable) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |