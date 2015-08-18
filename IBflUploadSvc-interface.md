# IBflUploadSvc interface

## Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat, double aDouble, java.lang.String aString) |Demonstrates some basic types that you can use as parameters and return values in AIDL. ||
|boolean |checkProperty(int serviceIdx, int characteristicIdx) | BLE property check. ||
|void |close() |Close BLE connection. ||
|boolean |connect(java.lang.String address) | Create connection with the BLE device. ||
|void |disconnect() | Disconnect with the BLE device. ||
|void |executeReadCharacteristic(int serviceIdx, int characteristicIdx) |Execute read property of BLE. ||
|void |executeWriteChecksumData(int serviceIdx, int characteristicIdx, java.lang.String filePath) |Execute write checksum data. ||
|void |executeWriteFirmwareData(int serviceIdx, int characteristicIdx, java.lang.String filePath, int sequenceNumber) |Execute write firmware data. ||
|void |executeWriteFirmwareNewVersion(int serviceIdx, int characteristicIdx, java.lang.String firmwareVersion) |Execute write firmware new version information. ||
|void |executeWriteFirmwareUpgradeType(int serviceIdx, int characteristicIdx, byte typeFlag) |Execute write firmware upgrade type. ||
|void |executeWriteReset(int serviceIdx, int characteristicIdx, byte resetFlag) |Execute write reset. ||
|void |executeWriteSequenceNumber(int serviceIdx, int characteristicIdx, int index) |Execute write sequence number ||
|boolean |initUploader() |Execute uploader initialization ||
|void |updateGatt() |Update GATT ||

## Method Detail

### - basicTypes

|basicTypes |
|---|
|void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat, double aDouble, java.lang.String aString) throws android.os.RemoteException|
| _Demonstrates some basic types that you can use as parameters and return values in AIDL._ |
|*Throws* :|
|android.os.RemoteException |

### - checkProperty

|checkProperty |
|---|
|boolean checkProperty(int serviceIdx, int characteristicIdx) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - close

|close |
|---|
|void close() throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - connect

|connect |
|---|
|boolean connect(java.lang.String address) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - disconnect

|disconnect |
|---|
|void disconnect() throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - executeReadCharacteristic

|executeReadCharacteristic |
|---|
|void executeReadCharacteristic(int serviceIdx, int characteristicIdx) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - executeWriteChecksumData

|executeWriteChecksumData |
|---|
|void executeWriteChecksumData(int serviceIdx, int characteristicIdx, java.lang.String filePath) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - executeWriteFirmwareData

|executeWriteFirmwareData |
|---|
|void executeWriteFirmwareData(int serviceIdx, int characteristicIdx, java.lang.String filePath, int sequenceNumber) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - executeWriteFirmwareNewVersion

|executeWriteFirmwareNewVersion |
|---|
|void executeWriteFirmwareNewVersion(int serviceIdx, int characteristicIdx, java.lang.String firmwareVersion) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - executeWriteFirmwareUpgradeType

|executeWriteFirmwareUpgradeType |
|---|
|void executeWriteFirmwareUpgradeType(int serviceIdx, int characteristicIdx, byte typeFlag) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - executeWriteReset

|executeWriteReset |
|---|
|void executeWriteReset(int serviceIdx, int characteristicIdx, byte resetFlag) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - executeWriteSequenceNumber

|executeWriteSequenceNumber |
|---|
|void executeWriteSequenceNumber(int serviceIdx, int characteristicIdx, int index) throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - initUploader

|initUploader |
|---|
|boolean initUploader() throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |

### - updateGatt

|updateGatt |
|---|
|void updateGatt() throws android.os.RemoteException|
|*Throws* :|
|android.os.RemoteException |