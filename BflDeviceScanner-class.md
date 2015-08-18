# BflDeviceScanner class

## Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |connectScanSvc() |BLE FOTA scan service connection. | |
|void |createAdapter(android.content.Context context) |Create an object of device list adapter. | |
|void |disconnectScanSvc() |BLE FOTA service disconnection. | |
|private static android.content.IntentFileter |makeStateUpdateIntentFileter() |Intent filter for BflDeviceScanService. | |
|void |registerBflScanReceiver() |Register broadcast receiver. | |
|void |setOnDeviceInfo(BflDeviceScanner.OnScannedInfo callback) |Save a callback object to mScannedCallback. | |
|void |setOnScanningState(BflDeviceScanner.OnScanningState callback) |Save a callback object to mScanningCallback. | |
|void |setOnScanningSvcInit(BflDeviceScanner.OnScanningSvcInit callback) |Save a callback object to mScanningSvcInitCallback. | |
|void |setScanningState(boolean state) |Update scanning state. | |
|void |setScanPeriod(long period) |Customize scanning period. | |
|void |startScanning() |Start scanning BLE devices. | |
|void |startScanning(long period) |Start scanning BLE devices with scanning period customized. | |
|void |stopScanning() |Stop scanning BLE devices. | |
|void |unregisterBflScanReceiver() |Unregister broadcast receiver. | |

## Method Detail

### - connectScanSvc

|connectScanSvc |
|---|
|public void connectScanSvc()|
| _BLE FOTA scan service connection. Create service connection & start scanning._ |
|*See Also* :|
|BflDeviceScanService |

### - createAdapter

|createAdapter |
|---|
|public void createAdapter(android.content.Context context)|
| _Create an object of device list adapter._ |
|*Parameters* :|
|context - is gettable from caller application.|
|*See Also* :|
|BflDeviceListAdapter |

### - disconnectScanSvc

|disconnectScanSvc |
|---|
|public void disconnectScanSvc()|
| _BLE FOTA Service disconnection._ |
|*See Also* :|
|BflDeviceScanService, BflUtil |

### - makeStateUpdateIntentFileter

|makeStateUpdateIntentFileter |
|---|
|private static android.content.IntentFilter makeStateUpdateIntentFilter()|
| _Intent filter for BflDeviceScanService. ACTION_SCAN_DATA: BLE device information. ACTION_SCAN_STATE_DATA: Current scan status._ |
|*Returns* :|
|intentFilter including ACTIONS. |

### - registerBflScanReceiver

|registerBflScanReceiver |
|---|
|public void registerBflScanReceiver()|
| _Register broadcast receiver._ |
|*See Also* :|
|BflDeviceScanService|

### - setOnDeviceInfo

|_.setOnDeviceInfo |
|---|
|public void setOnDeviceInfo(BflDeviceScanner.OnScannedInfo callback)|
| _Save a callback object to mScannedCallback._ |
|*Parameters* :|
|callback - is OnScannedInfo.|
|*See Also* :|
|BflDeviceScanner.OnScannedInfo|

### - setOnScanningState

|setOnScanningState |
|---|
|public void setOnScanningSvcInit(BflDeviceScanner.OnScanningSvcInit callback)|
| _Save a callback object to mScanningSvcInitCallback._ |
|*Parameters* :|
|callback - is OnScanningSvcInit.|
|*See Also* :|
|BflDeviceScanner.OnScanningSvcInit |

### - setScanPeriod

|setScanPeriod |
|---|
|public void setScanPeriod(long period)|
| _Customize scanning period. The period is have to be set before execution of scanInit method._ |
|*Parameters* :|
|period - is scanning time.|
|*See Also* :|
|BflDeviceScanService |

### - startScanning

|startScanning |
|---|
|public void startScanning()|
| _Start scanning BLE devices. Default scan period is 10 seconds._ |
|*See Also* :|
|BflDeviceScanService |

### - startScanning

|startScanning |
|---|
|public void startScanning(long period)|
| _Start scanning BLE devices with scanning period customized._ |
|*Parameters* :|
|period - is scanning period.|
|*See Also* :|
|BflDeviceScanService |

### - stopScanning

|stopScanning |
|---|
|public void stopScanning()|
| _Stop scanning BLE devices._ |
|*See Also* :|
|BflDeviceScanService |

### - unregisterBflScanReceiver

|unregisterBflScanReceiver ||
|---|
|public void unregisterBflScanReceiver()|
|_unregister broadcast receiver._ |
|*See Also* :|
|BflDeviceScanService |

---

## [Nested Class: OnScannedInfo]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onDeviceInfo(java.lang.String address, java.lang.String name, int rssi) |Scanned BLE device information. | |

### Method Detail

#### - onDeviceInfo

|onDeviceInfo |
|---|
|void onDeviceInfo(java.lang.String address, java.lang.String name, int rssi)|
| _Scanned BLE device information._ |
|*Parameters* :|
|address - is MAC address.|
|name - is device name.|
|rssi - is RSSI(Received Signal Strength Indicator) value. |

---

## [Nested Class: OnScanningState]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onScanningState(boolean state) |Notify current scanning state. | |

### Method Detail

#### - onScanningState

|onScanningState |
|---|
|void onScanningState(boolean state)|
| _Notify current scanning state._ |
|*Parameters* :|
|state - true: scanning, false: not scanning. |

---

## [Nested Class: onScanningSvcInit]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onScanningSvcInit(boolean initResult) |Initialization using BLE of the smart device. | |

### Method Detail

#### - onScanningSvcInit

|onScanningSvcInit |
|---|
|void onScanningSvcInit(boolean initResult)|
| _Initialization using BLE of the smart device._ |
|*Parameters* :|
|initResult - true: All of BLE related feature is normal state. false: Unable to initialize BLE related feature. |