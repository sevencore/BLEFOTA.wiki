# BLE FOTA Android Library API Design Document

## 0. Revision History

* July. 27th 2015, Initial Draft

## 1. Module Repository Information

[BLE FOTA Android Library Repository] (https://github.com/sevencore/BLEFOTA "GIT HUB Repository")

## 2. References

[BLE Sample Project by Android Developers Site of Google] (http://developer.android.com/samples/BluetoothLeGatt/index.html "Android BLE Example")

## 3. Module Description

* Firmware Download Manager Module
* API Module to firmware update of IoT devices on smart device environment.
* Main module component
    * Device Scanner
    * Firmware Downloader
    * Firmware Uploader

## 4. Major API References

* Notice! BLE FOTA Profile and Firmware Upgrade Profile are used in the same meaning. And BLE FOTA Service and Firmware Upgrade Service are used in the same meaning.
* Notice! This document uses both upgrade(e.g. OS upgrade) and update(e.g. vaccine update) in the same meaning.

### 4.1. Class Summary

_Table 4.1 Class List_

|Class |Description |Note |
|---|---|---|
|BflAttributes |BLE FOTA (Firmware upgrade) profile attributes. | |
|BflCodeList |BLE FOTA Library enums. | |
|BflDeviceListAdapter |BLE FOTA Library device list adapter. | |
|BflDeviceListAdapter.ViewHolder |Android ViewHolder. |Inner class of BflDeviceAdapter class |
|BflDeviceScanner |BLE FOTA Library scanning BLE devices. | |
|BflDeviceScanService |BLE FOTA Library scanning BLE devices service. |Extends android.app.Service |
|BflFwDownloader |BLE FOTA Library firmware download from the server. |Firmware  |
|BflFwDownloadService |BLE FOTA Library firmware download service. |Extends android.app.Service |
|BflFwUploader |BLE FOTA Library firmware upload to the BLE device. | |
|BflFwUploadService |BLE FOTA Library firmware upload service. |Extends android.app.Service |
|BflFwVerChecker |BLE FOTA Library firmware version checker between the server data and the BLE device. | |
|BflUtil |BLE FOTA Library utility methods. | |
|IBflDeviceScanSvc.Stub |Local-side IPC implementation stub class|Server stub |
|IBflDeviceScanSvc.Stub.Proxy | |Client proxy |
|IBflFwDownloadSvc.Stub |Local-side IPC implementation stub class|Server stub |
|IBflFwDownloadSvc.Stub.Proxy | |Client proxy |
|IBflFwUploadSvc.Stub |Local-side IPC implementation stub class |Server stub |
|IBflFwUploadSvc.Stub.Proxy | |Client proxy |

### 4.2. Interface Summary

_Table 4.2 Interface List_

|Interface |Description |Note |
|---|---|---|
|BflDeviceScanner.OnScannedInfo |This is used to get BLE device information from scanned device. | |
|BflDeviceScanner.OnScanningState |This is used to check scanning state. | |
|BflDeviceScanner.OnScanningSvcInit |This is used to get the result of BLE device scanning service initialization. | |
|BflFwDownloader.OnDownloadSvcInit |This is used to get the result of firmware download service initialization. | |
|BflFwDownloader.OnFirmwareInfoListener |This is used to get firmware download related data. | |
|BflFwDownloader.OnProgressCountListener |This is used to get a firmware download status. | |
|BflFwUploader.OnConnectionState |This is used to get the state of connection. | |
|BflFwUploader.OnDeviceInfoListener |This is used to get firmware upgrade progress related data of the target device. | |
|BflFwUploader.OnUpdataGattServiceListener |This is used to get a GATT service adapter. | |
|BflFwUploader.OnUploadSvcInit |This is used to get the result of firmware upload service initialization. | |
|IBflDeviceScanSvc |This is used for device scan service. |AIDL |
|IBflFwDonwloadSvc |This is used for firmware download service. |AIDL |
|IBflFwUploadSvc |This is used for firmware upload service. |AIDL |  

### 4.3. Enum Summary

_Table 4.3 Enum List_

|Enum |Description |Note |
|---|---|---|
|BflCodeList.BflErrorCode |BLE FOTA Library for Android error code. | |
|BflCodeList.CharacteristicDeviceInfoIdxCode |Characteristic of device information service index. | |
|BflCodeList.CharacteristicFotaIdxCode |Characteristic of BLE FOTA service index. | |
|BflCodeList.DownloadCode |Each state message of firmware download. | |
|BflCodeList.FirmwareDataCheckCode |Firmware data integrity status code. | |
|BflCodeList.FirmwareStatusCode |Firmware status code. | |
|BflCodeList.FirmwareVersionStatusCode |Firmware version status classification. | |
|BflCodeList.ServiceIdxCode |BLE FOTA profile services index. | |
|BflCodeList.UpgradeVersionTypeCode |Firmwrae upgrade type classification. | |
|BflCodeList.UploadCode |Each state message of firmware upload. | |

_Table 4.4 Enum: BflErrorCode_

- Code information to recognize error that occur in running of BLE FOTA Library. [Reserved code] 

|Error Code Name |Description |Code |
|---|---|---|
|NOT_ERROR |Normal State. |1000 |
|BLE_NOT_SUPPORT |BLE not support device. |1010 |
|BT_NOT_SUPPORT |Bluetooth not support device. |1011 |
|BT_DISABLED |Bluetooth disabled state. |1020 |
|BT_MANAGER_INIT_FAIL |Bluetooth initialization failure. |1021 |
|BT_ADAPTER_OBTAINMENT_FAIL |Bluetooth adapter getting failure. |1022 |
|WIFI_DISABLED |WiFi network disabled state. |1030 |
|MOBILE_NOT_AVAILABLE |Mobile network disabled state. |1040 |
|ERROR_UNKNOWN_DEVICE |Scanned BLE device information is unknown. |1050 |
|ERROR_INVALIDATE_DATA |Firmware data integrity is invalid. |1060 |

_Table 4.5 Enum: CharacteristicDeviceInfoIdxCode_

- Indexing information for scanned device information management by adapter.

|Code Name |Description |Code |
|---|---|---|
|CHARACTERISTIC_MANUFACTURER_NAME |Manufacturer name characteristic index value of device information service. |0 |
|CHARACTERISTIC_MODEL_NUMBER |Model number characteristic index value of device information service. |1 |
|CHARACTERISTIC_SERIAL_NUMBER |Serial number characteristic index value of device information service. |2 |

_Table 4.6 Enum: CharacteristicFotaIdxCode_

- Indexing information for scanned device information management by adapter.

|Code Name |Description |Code |
|---|---|---|
|CHARACTERISTIC_FIRMWARE_VERSION |Firmware version characteristic index value of BLE FOTA service. |0 |
|CHARACTERISTIC_FIRMWARE_NEW_VERSION |Firmware new version characteristic index value of BLE FOTA service. |1 |
|CHARACTERISTIC_FIRMWARE_DATA |Firmware data characteristic index value of BLE FOTA service. |2 |
|CHARACTERISTIC_SEQUENCE_NUMBER |Sequence number characteristic index value of BLE FOTA service. |3 |
|CHARACTERISTIC_CHECKSUM_DATA |Checksum characteristic index value of BLE FOTA service. |4 |
|CHARACTERISTIC_FIRMWARE_DATA_CHECK |Firmware data check characteristic index value of BLE FOTA service. |5 |
|CHARACTERISTIC_FIRMWARE_UPGRADE_TYPE |Firmware upgrade type characteristic index value of BLE FOTA service. |6 |
|CHARACTERISTIC_FIRMWARE_STATUS |Firmware status characteristic index value of BLE FOTA service. |7 |
|CHARACTERISTIC_RESET |Reset characteristic index value of BLE FOTA service. |8 |

_Table 4.7 Enum: DownloadCode_

- Firmware Managing Server로부터 firmware data를 전송받기 위하여 사용되는 code 정보.

|Code Name |Description |Code |
|---|---|---|
|SERVER_CONN_ERROR_UNKNOWN_DEVICE |BLE 장치가 서버에 등록되어 있지 않은 알려지지 않은 장치임. |"7000" |
|SERVER_CONN_PROCESS_PRODUCT_INFO |BLE 장치의 이름 정보. |"7100" |
|SERVER_CONN_PROCESS_CHECKING_VERSION |서버로 BLE 장치 정보 요청 |"7101" |
|SERVER_CONN_PROCESS_GETTING_VERSION_NAME |서버로부터 전송 받은 버전 정보로 파일 생성에 사용됨. |"7102" |
|SERVER_CONN_PROCESS_URL_INFO |서버로부터 firmware data를 다운로드하기 위한 정보. |"7103" |
|SERVER_CONN_PROCESS_GETTING_FIRMWARE |서버로부터 firmware 다운로드 시작 요청. |"7104" |
|FIRMWARE_DOWNLOAD_PROCESS_STARTING_DOWNLOAD |Firmware의 다운로드가 시작되었음. |"7200" |
|FIRMWARE_DOWNLOAD_PROGRESSING |Firmware 다운로드가 진행 중임. |"7201" |
|FIRMWARE_DOWNLOAD_ERROR_INVALIDATE_DATA |서버로부터 전송 받은 펌웨어 데이터의 정합성이 유효하지 않음. |"7202" |
|FIRMWARE_DOWNLOAD_PROGRESS_FINISHING_DOWNLOAD |Firmware의 다운로드가 완료됨. |"7203" |

_Table 4.8 Enum: FirmwareDataCheckCode_
- Firmware data의 정합성 상태 정보.
|_.Code Name |_.Description |_.Code |
|FIRMWARE_DATA_CHECK_NORMAL |기본 상태. |"0" |
|FIRMWARE_DATA_CHECK_VALIDATE |Firmware의 정합성 상태가 유효함. |"1" |
|FIRMWARE_DATA_CHECK_INVALIDATE |Firmware의 정합성 상태가 유효하지 않음. |"2" |

_Table 4.9 Enum: FirmwareStatusCode_
- Firmware update(upgrade)에 따른 상태 정보.
|_.Code Name |_.Description |_.Code |
|FIRMWARE_STATUS_NORMAL |기본 상태. |"0" |
|FIRMWARE_STATUS_SUCCESSFUL |Update가 성공적으로 수행되어 firmware 상태가 정상임. |"1" |
|FIRMWARE_STATUS_ABNORMAL_FINISH |Update가 비정상적으로 완료되었음. |"2" | 

_Table 4.10 Enum: FirmwareVersionStatusCode_ 
- Firmware 버전의 상태 분류 정보.
|_.Code Name |_.Description |_.Code |
|FIRMWARE_VERSION_UP_TO_DATE |최신 버전 상태. |0 |
|FIRMWARE_VERSION_DOWNGRADE |Firmware의 버전 낮춤. |1 |
|FIRMWARE_VERSION_UPGRADE |Firmware의 버전 올림. |2 |

_Table 4.11 Enum: ServiceIdxCode_
- 검색된 장치의 정보를 adapter로 관리하기 위한 indexing 정보.
|_.Code Name |_.Description |_.Code |
|SERVICE_FIRMWARE_UPGRADE |BLE FOTA profile의 BLE FOTA service에 해당하는 index 값. |2 |
|SERVICE_DEVICE_INFO |BLE FOTA profile의 device information included service에 해당하는 index 값. |3 |

_Table 4.12 Enum: UpgradeVersionTypeCode_
- Firmware의 update(upgrade) 유형 구분 정보.
|_.Code Name |_.Description |_.Code |
|FIRMWARE_MAJOR_UPGRADE |Major 버전의 update. |0 |
|FIRMWARE_MINOR_UPGRADE |Minor 버전의 update. |1 |
|FIRMWARE_MAJOR_DOWNGRADE |Major 버전의 버전 하향 조정. |2 |
|FIRMWARE_MINOR_DOWNGRADE |Minor 버전의 버전 하향 조정. |3 |
|FIRMWARE_UP_TO_DATE |최신 버전의 firmware임. |4 |

_Table 4.13 Enum: UploadCode_
- BLE 장치로 firmware data를 전송하기 위하여 사용되는 code 정보.
|_.Code Name |_.Description |_.Code |
|DEVICE_FIRMWARE_CURRENT_VERSION |Firmware의 현재 버전 정보. |"3000" |
|DEVICE_FIRMWARE_NEW_VERSION |Firmware의 새 버전 정보. |"3010" |
|DEVICE_FIRMWARE_NEW_VERSION_EMPTINESS |BLE 장치에 새 버전의 firmware data 존재하지 않음. |"3011" |
|DEVICE_FIRMWARE_NEW_VERSION_EXISTENCE |BLE 장치에 새 버전의 firmware data 존재함. |"3012" |
|DEVICE_FIRMWARE_SEQUENCE_NUMBER |BLE 장치로 전송될 firmware data의 분할에 따른 순차 번호. |"3020" |
|DEVICE_FIRMWARE_AVAILABLE_SEQUENCE_NUMBER |BLE 장치 상에 존재하는 새 버전의 firmware data의 전송량에 따른 순차 번호. |"3021" |
|DEVICE_FIRMWARE_DATA_LEFT_COUNT |BLE 장치로 전송될 남은 firmware data에 따른 count 번호. |"3022" |
|DEVICE_FIRMWARE_WRITABLE_SEQUENCE_NUMBER |BLE 장치에 전송될 firmware data의 순차 번호를 write 수행. |"3023" |
|DEVICE_FIRMWARE_DATA_STATUS |Firmware data 전송에 따른 상태 정보. |"3030" |
|DEVICE_FIRMWARE_DATA_STATUS_NORMAL |Firmware data의 상태가 기본 상태임. |"3031" |
|DEVICE_FIRMWARE_DATA_STATUS_VALID |Firmware data의 상태가 정상임. |"3032" |
|DEVICE_FIRMWARE_DATA_STATUS_INVALID |Firmware data의 상태가 비정상임. |"3033" |
|DEVICE_FIRMWARE_UPGRADE_TYPE |Firmware의 upgrade(update) 유형 정보. |"3040" |
|DEVICE_FIRMWARE_UPGRADE_TYPE_NORMAL |일반 유형의 firmware upgrade type 적용. |"3041" |
|DEVICE_FIRMWARE_UPGRADE_TYPE_FORCED |강제 유형의 firmware upgrade type 적용. |"3042" |
|DEVICE_FIRMWARE_STATUS |Firmware upgrade(update)에 따른 상태 정보. |"3050" |
|DEVICE_FIRMWARE_STATUS_NORMAL |Firmware upgrade(update)의 상태가 기본 상태임. |"3051" |
|DEVICE_FIRMWARE_STATUS_SUCCESSFUL_FINISH |Firmware upgrade(update)가 정상 완료되었음. |"3052" |
|DEVICE_FIRMWARE_STATUS_ABNORMAL_FINISH |Firmware upgrade(update)가 비정상 종료되었음. |"3053" |
|DEVICE_FIRMWARE_RESET |BLE 장치를 재부팅 수행함. |"3060" |
|DEVICE_INFORMATION_MANUFACTURER_NAME |BLE 장치의 제조사 정보. |"3100" |
|DEVICE_INFORMATION_MODEL_NUMBER |BLE 장치의 모델 번호. |"3101" |
|DEVICE_INFORMATION_SERIAL_NUMBER |BLE 장치의 일련 번호. |"3102" |
|DEVICE_EXTRA_DATA |기타 data. |"3200" |

h3. 4.4. BLE FOTA Attributes

|_.UUID |_.Attr. Name |_.Property |_.Note |
|00001800-0000-1000-8000-00805f9b34fb |Generic Access |- |Service |
|00001801-0000-1000-8000-00805f9b34fb |Generic Attributes |- |Service |
|000018ff-0000-1000-8000-00805f9b34fb |Firmware Upgrade Service|- |Service |
|0000180a-0000-1000-8000-00805f9b34fb |Device Information Service|- |Service |
|00002a00-0000-1000-8000-00805f9b34fb |Device Name |- |Primary service: GAP service | 
|00002a01-0000-1000-8000-00805f9b34fb |Appearance |- |Primary service: GAP service | 
|00002a04-0000-1000-8000-00805f9b34fb |Peripheral Preferred Connection Parameter |- |Primary service: GAP service |
|00001801-0000-1000-8000-00805f9b34fb |Service Changed |- |Primary service: GATT service |
|00002af0-0000-1000-8000-00805f9b34fb |Firmware version |Read |Primary service: Firmware upgrade service |
|00002af1-0000-1000-8000-00805f9b34fb |Firmware new version |Read/Write |Primary service: Firmware upgrade service |
|00002af2-0000-1000-8000-00805f9b34fb |Firmware data |Write |Primary service: Firmware upgrade service |
|00002af3-0000-1000-8000-00805f9b34fb |Sequence number |Read/Write |Primary service: Firmware upgrade service |
|00002af4-0000-1000-8000-00805f9b34fb |Checksum data |Write | Primary service: Firmware upgrade service |
|00002af5-0000-1000-8000-00805f9b34fb |Firmware data check |Notify/Read |Primary service: Firmware upgrade service |
|00002af6-0000-1000-8000-00805f9b34fb |Firmware upgrade type |Write |Primary service: Firmware upgrade service |
|00002af7-0000-1000-8000-00805f9b34fb |Firmware status |Notify/Read |Primary service: Firmware upgrade service |
|00002af8-0000-1000-8000-00805f9b34fb |Reset |Write |Primary service: Firmware upgrade service |
|00002a29-0000-1000-8000-00805f9b34fb |Manufacturer name |Read |Secondary service: Device information |
|00002a24-0000-1000-8000-00805f9b34fb |Model number |Read |Secondary service: Device information |
|00002a25-0000-1000-8000-00805f9b34fb |Serial number |Read |Secondary service: Device information |
|00002902-0000-1000-8000-00805f9b34fb |Client characteristic config |- |Descriptor |

h3. 4.5. Methods Summary

* [[BflAttributes class]]
* [[BflCodeList class]]
* [[BflDeviceListAdapter class]]
* [[BflDeviceScanner class]]
* [[BflDeviceScanService class]]
* [[BflFwDownloader class]]
* [[BflFwDownloadService class]]
* [[BflFwUploader class]]
* [[BflFwUploadService class]]
* [[BflFwVerChecker class]]
* [[BflUtil class]]

* [[IBflDeviceScanSvc interface]]
* [[IBflFwDownloadSvc interface]]
* [[IBflUploadSvc interface]]