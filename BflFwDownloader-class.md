# BflFwDownloader class

## Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |connectDownloadSvc(java.lang.String address) |BLE FOTA firmware download service connection. | |
|void |disconnectDownloadSvc() |BLE FOTA firmware download service disconnection. | |
|private static android.content.IntentFilter |makeDownloadProgressIntentFilter() |Intent filter for BflFwDownloadService. | |
|void |registerBflDownloadReceiver() |Register broadcast receiver. | |
|void |setOnDownloadSvcInit(BflFwDownloader.OnDownloadSvcInit callback) |Save a callback object to mDownloadSvcInitCallback. | |
|void |setOnFirmwareInfoListener(BflFwDownloader.OnFirmwareInfoListener callback) |Save a callback object to mFirmwareInfoCallback. | |
|void |setOnProgressCountListener(BflFwDownloader.OnProgressCountListener callback) |Save a callback object to mProgressCountCallback. | |
|void |unregisterBflDownloadReceiver() |Unregister broadcast receiver. | |

## Method Detail

### - connectDownloadSvc

|connectDownloadSvc |
|---|
|public void connectDownloadSvc(java.lang.String address)|
| _BLE FOTA firmware download service connection. Create service connection & download firmware from the sever._ |
|*Parameters* :|
|address - is the device MAC address.|
|*See Also* :|
|BflFwDownloadService |

### - disconnectDownloadSvc

|disconnectDownloadSvc |
|---|
|public void disconnectDownloadSvc()|
| _BLE FOTA firmware download service disconnection._ |
|*See Also* :|
|BflFwDownloadService, BflUtil |

### - makeDownloadProgressIntentFilter

|makeDownloadProgressIntentFilter |
|---|
|private static android.content.IntentFilter makeDownloadProgressIntentFilter()|
| _Intent filter for BflFwDownloadService. |
|ACTION_ERROR_UNKNOWN_DEVICE: The device is not registered on the server. |
|ACTION_ERROR_FIRMWARE_DATA_INTEGRITY: Firmware data integrity check from the server. |
|ACTION_PRODUCT_NAME: The device name from the server. |
|ACTION_FIRMWARE_VERSION: Firmware version information from the server. |
|ACTION_FIRMWARE_URL: Firmware download URL information. |
|ACTION_FIRMWARE_DOWNLOAD_START: Firmware download started. It is used to notify file size. |
|ACTION_FIRMWARE_DOWNLOADING: Firmware is downloading. It is used to update download progress.| 
|ACTION_FIRMWARE_DOWNLOAD_FINISH: Firmware download finished._ |
|*Returns* :|
|Intent filter. |

### - registerBflDownloadReceiver

|registerBflDownloadReceiver |
|---|
|public void registerBflDownloadReceiver()|
| _Register broadcast receiver._ |
|*See Also* :|
|BflFwDownloadService |

### - setOnDownloadSvcInit

|setOnDownloadSvcInit |
|---|
|public void setOnDownloadSvcInit(BflFwDownloader.OnDownloadSvcInit callback)|
| _Save a callback object to mDownloadSvcInitCallback._ |
|*See Also* :|
|BflFwDownloader.OnDownloadSvcInit |

### - setOnFirmwareInfoListener

|setOnFirmwareInfoListener |
|---|
|public void setOnFirmwareInfoListener(BflFwDownloader.OnFirmwareInfoListener callback)|
| _Save a callback object to mFirmwareInfoCallback._ |
|*See Also* :|
|BflFwDownloader.OnFirmwareInfoListener |

### - setOnProgressCountListener

|setOnProgressCountListener |
|---|
|public void setOnProgressCountListener(BflFwDownloader.OnProgressCountListener callback)|
| _Save a callback object to mProgressCountCallback._ |
|*See Also* :|
|BflFwDownloader.OnProgressCountListener |

### - unregisterBflDownloadReceiver

|unregisterBflDownloadReceiver |
|---|
|public void unregisterBflDownloadReceiver()|
| _Unregister broadcast receiver._|
|*See Also* :|
|BflFwDownloadService |

---

## [Nested Class: OnDownloadSvcInit]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onDownloadSvcInit(boolean initResult) |Initialization firmware download service by checking network available status of the smart device. | |

### Method Detail

#### - onDownloadSvcInit

|onDownloadSvcInit |
|---|
|void onDownloadSvcInit(boolean initResult)|
| _Initialization firmware download service by checking network available status of the smart device._ |
|*Parameters* :|
|initResult - true: The smart device network is available. false: The smart device network is not available. |

---

## [Nested Class: OnFirmwareInfoListener]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onFirmwareInfoListener(java.lang.String code, java.lang.String info) |The firmware related information of the device which is going to be updated from the server. | |

### Method Detail

#### - onFirmwareInfoListener

|onFIrmwareInfoListener |
|---|
|void onFirmwareInfoListener(java.lang.String code, java.lang.String info)|
| _The firmware related information of the device which is going to be updated from the server._ |
|*Parameters* :|
|code - is a identifier of each information.|
|info - is a firmware and device information.|
|*See Also* :|
|BflCodeList.DownloadCode |

_Code Table_

|Code |Information |
|---|---|
|7000 | Unknown device error |
|7100 | Product name information |
|7102 | Firmware version information |
|7103 | Firmware download URL information |
|7200 | Invalid firmware data error |

---

## [Nested Class: onProgressCountListener]

### Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |onProgressCountListener(java.lang.String state, int size) |This method is used to update firmware download progress. | |

### Method Detail

#### - onProgressCountListener

|onProgressCountListener |
|---|
|void onProgressCountListener(java.lang.String state, int size)|
| _This method is used to update firmware download progress. When firmware download is started, send firmware data size information. After firmware data size updated, send received data size. Progress count starts at "0" when firmware download is started, and it is set to "0" when firmware download is finished. Each state sends below the information._ |
| *Parameters* :|
|state - is a progression of firmware data download.|
|size - is a firmware data size or received data size.|
|*See Also* :|
|BflCodeList.DownloadCode |

_State Table_

|Code |State |Information |
|---|---|---|
|7200 |FIRMWARE_DOWNLOAD_PROCESS_STARTING_DOWNLOAD |Firmware data size |
|7201 |FIRMWARE_DOWNLOAD_PROGRESSING |Received data size |
|7203 |FIRMWARE_DOWNLOAD_PROCESS_FINISHING_DOWNLOAD |0 (Initialization) |