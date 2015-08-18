# BflFwUploader class

## Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|private boolean |checkSequence(java.lang.String filePath, int sequenceNumber) |Check more data is needed to be transmitted to the target device. ||
|void |close() |After closing connection by disconnect method, system resources have to be released properly by close method. ||
|void |connect(java.lang.String address) |Create connection with the BLE device. ||
|void |connectUploadSvc(java.lang.String address, boolean initAutoProgress) |BLE FOTA firmware upload service connection. ||
|void |disconnect() |Close connection with the BLE device. ||
|void |disconnectUploadSvc() |BLE FOTA firmware upload service disconnection. ||
|void |executeFirmwareUpgrade(java.lang.String filePath, int sequenceNumber) |18FF FOTA service. 2AF2 Firmware data characteristic. ||
|boolean |executeProperty(int serviceIdx, int characteristicIdx) |Execute the specific BLE property. ||
|void |executeReadFirmwareCurrentVersion() |18FF FOTA service. 2AF0 Firmware version characteristic. ||
|void |executeReadFirmwareDataCheck() |18FF FOTA service. 2AF6 Firmware data check characteristic. ||
|void |executeReadFirmwareNewVersion() |18FF FOTA service. 2AF1 Firmware new version characteristic READ (WRITE) property function of FOTA profile. ||
|void |executeReadFirmwareStatus() |18FF FOTA service. 2AF7 Firmware status characteristic. ||
|void |executeReadManufacturerName() |180A Device information which is included service. 2A29 Manufacturer name characteristic. ||
|void |executeReadModelNumber() |180A Device information which is included service. 2A24 Model number characteristic. ||
|void |executeReadSequenceNumber() |18FF FOTA service. 2AF3 Sequence number characteristic. ||
|void |executeReadSerialNumber() |180A Device information which is included service. 2A25 Serial number characteristic. ||
|void |executeWriteChecksumData(java.lang.String filePath) |18FF FOTA service. 2AF4 Checksum data characteristic. ||
|void |executeWriteFirmwareNewVersion(java.lang.String firmwareVersion) |18FF FOTA service. 2AF1 Firmware new version characteristic. ||
|void |executeWriteFirmwareUpgradeType(byte typeFlag) |18FF FOTA service. 2AF6 Firmware upgrade type characteristic. ||
|void |executeWriteReset(byte resetFlag) |18FF FOTA service. 2AF8 Reset characteristic. ||
|java.lang.String |getFilePath() |Get the file path of the firmware data. ||
|byte |getFirmwareUpgradeType() |Get the firmware upgrade type. ||
|java.lang.String |getFirmwareVersion() |Get the new firmware version information. ||
|private void |initializeValue() |Initialize FOTA progress related values. ||
|private static android.content.IntentFilter |makeGattUpdateIntentFilter() |Intent filter for BflFwUploadService. ||
|void |registerBflUploadReceiver(android.content.Context context) |Register broadcast receiver. ||
|void |setAutoProgressFlag(boolean flag) |Set FOTA progress automation flag. ||
|void |setFilePath(java.lang.String path) |Set the file path of the firmware data. ||
|void |setFirmwareUpgradeType(byte type) |Set the firmware upgrade type. ||
|void |setFirmwareVersion(java.lang.String version) |Set the new firmware version. ||
|void |setOnConnectionState(BflFwUploader.OnConnectionState callback) |Save a callback object to mConnectionCallback. ||
|void |setOnDeviceInfoListener(BflFwUploader.OnDeviceInfoListener callback) |Save a callback object to mDeviceInfoCallback. ||
|void |setOnUpdateGattServiceListener(BflFwUploader.OnUpdateGattServiceListener callback) |Save a callback object to mUpdateGattServiceCallback. ||
|void |setOnUploadSvcInit(BflFwUploader.OnUploadSvcInit callback) |Save a callback object to mUploadSvcInitCallback. ||
|void |unregisterBflUploadReceiver() |Unregister broadcast receiver. ||
|android.widget.SimpleExpandableListAdapter |updateGattServicesAdapter(java.util.ArrayList<java.util.HashMap<java.lang.String,java.lang.String>> gattServiceData, java.util.ArrayList<java.util.ArrayList<java.util.HashMap<java.lang.String,java.lang.String>>> gattCharacteristicData)|
Update GATT service adapter. ||

## Method Detail

### - checkSequence

|checkSequence |
|---|
|private boolean checkSequence(java.lang.String filePath, int sequenceNumber)|
| _Check more data is needed to be transmitted to the target device._ |
|*Parameters* :|
|filePath - is the location that firmware data stored.|
|sequenceNumber - is amount of data going to be transmitted.|
|*Returns* :|
|true: More data is needed to be transmitted. false: Firmware data transmission finished. |

### - close

|close |
|---|
|public void close()|
| _After closing connection by disconnect method, system resources have to be released properly by close method._ |

### - connect

|connect |
|---|
|public void connect(java.lang.String address) |
| _Create connection with the BLE device._ |
|*Parameters* :|
|address - of the BLE device is used for creating connection. |

### - connectUploadSvc

|connectUploadSvc |
|---|
|public void connectUploadSvc(java.lang.String address, boolean initAutoProgress)|
| _BLE FOTA firmware upload service connection. Create service connection._ |
|*Parameters* :|
|address - is the device MAC address.|
|initAutoProgress - is auto progress setting for initial value.|
|*See Also* :|
|BflFwUploadService |

### - disconnect

|disconnect |
|---|
|public void disconnect()|
| _Close connection with the BLE device._ |

### - disconnectUploadSvc

|disconnectUploadSvc |
|---|
|public void disconnectUploadSvc()|
| _BLE FOTA firmware upload service disconnection._ |
|*See Also* :|
|BflDeviceScanService, BflUtil |

### - executeFirmwareUpgrade

|executeFirmwareUpgrade |
|---|
|public void executeFirmwareUpgrade(java.lang.String filePath, int sequenceNumber)|
| _18FF FOTA service. 2AF2 Firmware data characteristic. WRITE property function of FOTA profile._ |
|*Parameters* :|
|filePath - is the location of the new firmware data in the smart device.|
|sequenceNumber - is the start location information of the firmware data which is going to be transmitted. |

### - executeProperty

|executeProperty |
|---|
|public boolean executeProperty(int serviceIdx, int characteristicIdx)|
| _Execute the specific BLE property._ |
|*Parameters* :|
|serviceIdx - is index of services in adapter.|
|characteristicIdx - is index of characteristics in adapter.|
|*Returns* :|
|false: sAutoProgressFlag is disabled or BluetoothGattCharacteristic is null. |

### - executeReadFirmwareCurrentVersion

|executeReadFirmwareCurrentVersion |
|---|
|public void executeReadFirmwareCurrentVersion()|
| _18FF FOTA service. 2AF0 Firmware version characteristic. READ property function of FOTA profile._ |

### - executeReadFirmwareDataCheck

|executeReadFirmwareDataCheck |
|---|
|public void executeReadFirmwareDataCheck()|
| _18FF FOTA service. 2AF6 Firmware data check characteristic. READ or NOTIFY property of FOTA profile._ |

### - executeReadFirmwareNewVersion

|executeReadFirmwareNewVersion |
|---|
|public void executeReadFirmwareNewVersion()|
| _18FF FOTA service. 2AF1 Firmware new version characteristic READ (or WRITE) property function of FOTA profile._  |

### - executeReadFirmwareStatus

|executeReadFirmwareStatus |
|---|
|public void executeReadFirmwareStatus()|
| _18FF FOTA service. 2AF7 Firmware status characteristic. READ or WRITE property function of FOTA profile._ |

### - executeReadManufacturerName

|executeReadManufacturerName |
|---|
|public void executeReadManufacturerName()|
| _180A Device information which is included service. 2A29 Manufacturer name characteristic. READ property function of FOTA profile._ |

### - executeReadModelNumber

|executeReadModelNumber |
|---|
|public void executeReadModelNumber()|
| _180A Device information which is included service. 2A24 Model number characteristic. READ property function of FOTA profile._ |

### - executeReadSequenceNumber

|executeReadSequenceNumber |
|---|
|public void executeReadSequenceNumber()|
| _18FF FOTA service. 2AF3 Sequence number characteristic. READ property function of FOTA profile._ |

### - executeReadSerialNumber

|executeReadSerialNumber |
|---|
|public void executeReadSerialNumber()|
| _180A Device information which is included service. 2A25 Serial number characteristic. READ property function of FOTA profile._ |

### - executeWriteChecksumData

|executeWriteChecksumData |
|---|
|public void executeWriteChecksumData(java.lang.String filePath)|
| _18FF FOTA service. 2AF4 Checksum data characteristic. WRITE property function of FOTA profile._ |
|*Parameters* :|
|filePath - is the location of the checksum data which is generated from firmware data. |

### - executeWriteFirmwareNewVersion

|executeWriteFirmwareNewVersion |
|---|
|public void executeWriteFirmwareNewVersion(java.lang.String firmwareVersion)|
| _18FF FOTA service. 2AF1 Firmware new version characteristic. (READ or) WRITE property function of FOTA profile._ |
|*Parameters* :|
|firmwareVersion - is new version information of firmware data which is going to be updated. |

### - executeWriteFirmwareUpgradeType

|executeWriteFirmwareUpgradeType |
|---|
|public void executeWriteFirmwareUpgradeType(byte typeFlag)|
| _18FF FOTA service. 2AF6 Firmware upgrade type characteristic. WRITE property function of FOTA profile._ |
|*Parameters* :|
|typeFlag - is normal or forced upgrade type. |

### - executeWriteReset

|executeWriteReset |
|---|
|public void executeWriteReset(byte resetFlag)|
| _18FF FOTA service. 2AF8 Reset characteristic. WRITE property function of FOTA profile._ |
|*Parameters* :|
|resetFlag - is reset command flag. |

### - getFilePath

|getFilePath |
|---|
|public java.lang.String getFilePath()|
| _Get the file path of the firmware data._ |
|*Returns* :|
|The path of firmware data location. |

### - getFirmwareUpgradeType

|getFirmwareUpgradeType |
|---|
|public byte getFirmwareUpgradeType()|
| _Get the firmware upgrade type._ |
|*Returns* :|
|The firmware upgrade type flag. |

### - getFirmwareVersion

|getFirmwareVersion |
|---|
|public java.lang.String getFirmwareVersion()|
| _Get the new firmware version information._ |
|*Returns* :|
|The new firmware version information. |

### - initializeValue

|initializeValue |
|---|
|private void initializeValue()|
| _Initialize FOTA progress related values._ |

### - makeGattUpdateIntentFilter

|makeGattUpdateIntentFilter |
|---|
|private static android.content.IntentFilter makeGattUpdateIntentFilter()|
| Intent filter for BflFwUploadService. |
|ACTION_GATT_CONNECTING: Bluetooth GATT connection creating state.| 
|ACTION_GATT_CONNECTED: Bluetooth GATT connection created state. |
|ACTION_GATT_DISCONNECTING: Bluetooth GATT connection closing state.| 
|ACTION_GATT_DISCONNECTED: Bluetooth GATT connection closed state. |
|ACTION_GATT_SERVICES_DISCOVERED: Bluetooth GATT service list discovered. |
|ACTION_GATT_DATA_AVAILABLE: Bluetooth GATT service list get. Read properties of FOTA service. |
|ACTION_FIRMWARE_CURRENT_VERSION_AVAILABLE: The target device current firmware version information. |
|ACTION_FIRMWARE_NEW_VERSION_AVAILABLE: The target device new firmware version information to be going to be updated. |
|ACTION_SEQUENCE_NUMBER_AVAILABLE: The sequence number is used to manage firmware data transmission. |
|ACTION_FIRMWARE_DATA_CHECK_AVAILABLE: Firmware data integrity information. |
|ACTION_FIRMWARE_STATUS_AVAILABLE: Firmware status information. Read properties of device information service. |
|ACTION_MANUFACTURER_NAME_AVAILABLE: Manufacturer information. |
|ACTION_MODEL_NUMBER_AVAILABLE: Model number information. |
|ACTION_SERIAL_NUMBER_AVAILABLE: Serial number information. |
|ACTION_DATA_AVAILABLE: Read data. Write properties of FOTA service. |
|ACTION_FIRMWARE_NEW_VERSION_WRITABLE: Write new firmware version information. |
|ACTION_FIRMWARE_DATA_WRITABLE: Firmware data transmission. |
|ACTION_SEQUENCE_NUMBER_WRITABLE: The sequence number is used to manage firmware data transmission.| |ACTION_CHECKSUM_DATA_WRITABLE: Checksum data checks integrity of the firmware data. |
|ACTION_FIRMWARE_UPGRADE_TYPE_WRITABLE: Apply firmware upgrade type. |
|ACTION_RESET_WRITABLE: The target device reset. |
|ACTION_DATA_WRITABLE: Write data.|
|*Returns* :|
|Intent filter. |

### - registerBflUploadReceiver

|registerBflUploadReceiver |
|---|
|public void registerBflUploadReceiver(android.content.Context context)
| _Register broadcast receiver._ |
|*Parameters* :|
|context - is gettable from the caller application.|
|*See Also* :|
|BflFwUploadService |

### - setAutoProgressFlag

|setAutoProgressFlag |
|---|
|public void setAutoProgressFlag(boolean flag)|
| _Set FOTA progress automation flag._ |
|*Parameters* :|
|flag - is boolean value to be set. |

### - setFilePath

|setFilePath |
|---|
|public void setFilePath(java.lang.String path)|
| _Set the file path of the firmware data._ |
|*Parameters* :|
|path - is the location of the firmware data. |

### - setFirmwareUpgradeType

|setFirmwareUpgradeType |
|---|
|public void setFirmwareUpgradeType(byte type)|
| _Set the firmware upgrade type._ |
|*Parameters* :|
|type - is firmware upgrade type. |

### - setFirmwareVersion

|setFirmwareVersion |
|---|
|public void setFirmwareVersion(java.lang.String version)|
| _Set the new firmware version._ |
|*Parameters* :|
|version - is extracted from the file name to be a new firmware version. |

### - setOnConnectionState

|setOnConnectionState |
|---|
|public void setOnConnectionState(BflFwUploader.OnConnectionState callback)|
| _Save a callback object to mConnectionCallback._ |
|*See Also* :|
|BflFwUploader.OnConnectionState |

### - setOnDeviceInfoListener

|setOnDeviceInfoListener |
|---|
|public void setOnDeviceInfoListener(BflFwUploader.OnDeviceInfoListener callback)|
| _Save a callback object to mDeviceInfoCallback._ |
| *See Also* :|
|BflFwUploader.OnDeviceInfoListener |

### - setOnUpdateGattServiceListener

|setOnUpdateGattServiceListener |
|---|
|public void setOnUpdateGattServiceListener(BflFwUploader.OnUpdateGattServiceListener callback)|
| _Save a callback object to mUpdateGattServiceCallback._ |
|*See Also* :|
|BflFwUploader.OnUpdateGattServiceListener |

### - setOnUploadSvcInit

|setOnUploadSvcInit |
|---|
|public void setOnUploadSvcInit(BflFwUploader.OnUploadSvcInit callback)|
| _Save a callback object to mUploadSvcInitCallback._ |
|*See Also* :|
|BflFwUploader.OnUploadSvcInit |

### - unregisterBflUploadReceiver

|unregisterBflUploadReceiver |
|---|
|public void unregisterBflUploadReceiver()|
| _Unregister broadcast receiver._ |
|*See Also* :|
|BflFwDownloadService |

### - updateGattServicesAdapter

|updateGattServicesAdapter |
|---|
|public android.widget.SimpleExpandableListAdapter updateGattServicesAdapter(java.util.ArrayList<java.util.HashMap<java.lang.String,java.lang.String>> gattServiceData, java.util.ArrayList<java.util.ArrayList<java.util.HashMap<java.lang.String,java.lang.String>>> gattCharacteristicData)|
| _Update GATT service adapter._ |
|*Parameters* :|
|gattServiceData - is services list.|
|gattCharacteristicData - is characteristics list.|
|*Returns* :|
|GATT service adapter.|
|*See Also* :|
|BflFwUploadService |

---

## [Nested Class: OnConnectionState]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onConnectionState(boolean state) |Get BLE connection state. | |

### Method Detail

#### - onConnectionState

|onConnectionState |
|---|
|void onConnectionState(boolean state)|
| _Get BLE connection state._ |
|*Parameters* :|
|state - true: connected false: disconnected. |

---

## [Nested Class: OnDeviceInfoListener]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onDataSequenceNumberListener(java.lang.String code, int data) |Used to get integer value of sequence number about firmware upgrade. | |
|void |onDeviceInfoListener(java.lang.String code, java.lang.String data) |Used to get string information data of firmware upgrade progress. | |

### Method Detail

#### - onDataSequenceNumberListener

|onDataSequenceNumberListener |
|---|
|void onDeviceInfoListener(java.lang.String code, java.lang.String data)|
| _Used to get string information data of firmware upgrade progress._ |
|*Parameters* :|
|code - is a progress identifier of firmware upgrade progress.|
|data - is the information related each progress state. |

#### - onDeviceInfoListener

|onDeviceInfoListener |
|---|
|void onDataSequenceNumberListener(java.lang.String code, int data)|
| _Used to get integer value of sequence number about firmware upgrade._ |
|*Parameters* :|
|code - is a progress identifier of firmware upgrade progress.|
|data - is the sequence number value. |

---

## [Nested Class: OnUpdateGattServiceListener]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onUpdateGattServiceListener(android.widget.SimpleExpandableListAdapter gattServiceAdapter) |Get GATT service list adapter of the target device. ||

### Method Detail

#### - onUpdateGattServiceListener

|onUpdateGattServiceListener |
|---|
|void onUpdateGattServiceListener(android.widget.SimpleExpandableListAdapter gattServiceAdapter)|
| _Get GATT service list adapter of the target device._ |
|*Parameters* :|
|gattServiceAdapter - includes GATT services lists. |

---

## [Nested Class: OnUploadSvcInit]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onUploadSvcInit(boolean initResult) |Initialization using BLE of the smart device. ||

### Method Detail

#### - onUploadSvcInit

|onUploadSvcInit |
|---|
|void onUploadSvcInit(boolean initResult)|
| _Initialization using BLE of the smart device._ |
|*Parameters* :|
|initResult - true: All of BLE related feature is normal state. false: Unable to initialize BLE relate feature. |