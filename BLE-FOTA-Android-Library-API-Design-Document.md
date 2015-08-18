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

- Code information to receive firmware date from Firmware Managing Server.

|Code Name |Description |Code |
|---|---|---|
|SERVER_CONN_ERROR_UNKNOWN_DEVICE |BLE device is not registered on the server. |"7000" |
|SERVER_CONN_PROCESS_PRODUCT_INFO |BLE device name information. |"7100" |
|SERVER_CONN_PROCESS_CHECKING_VERSION |BLE device information request to server. |"7101" |
|SERVER_CONN_PROCESS_GETTING_VERSION_NAME |Generate File by version information from the server. |"7102" |
|SERVER_CONN_PROCESS_URL_INFO | The information for firmware data download from the server. |"7103" |
|SERVER_CONN_PROCESS_GETTING_FIRMWARE |Firmware download start request. |"7104" |
|FIRMWARE_DOWNLOAD_PROCESS_STARTING_DOWNLOAD |Firmware download is just started. |"7200" |
|FIRMWARE_DOWNLOAD_PROGRESSING |Firmware download in progress state. |"7201" |
|FIRMWARE_DOWNLOAD_ERROR_INVALIDATE_DATA |Firmware data from the server integrity is invalid. |"7202" |
|FIRMWARE_DOWNLOAD_PROGRESS_FINISHING_DOWNLOAD |Firmware download is finished. |"7203" |

_Table 4.8 Enum: FirmwareDataCheckCode_

- Firmware data integrity information.

|Code Name |Description |Code |
|---|---|---|
|FIRMWARE_DATA_CHECK_NORMAL |Normal State. |"0" |
|FIRMWARE_DATA_CHECK_VALIDATE |Firmware data is valid. |"1" |
|FIRMWARE_DATA_CHECK_INVALIDATE |Firmware data is invalid. |"2" |

_Table 4.9 Enum: FirmwareStatusCode_

- Firmware update(upgrade) state information.

|Code Name |Description |Code |
|---|---|---|
|FIRMWARE_STATUS_NORMAL |Normal State. |"0" |
|FIRMWARE_STATUS_SUCCESSFUL |Firmware update is finished successfully and firmware state is normal. |"1" |
|FIRMWARE_STATUS_ABNORMAL_FINISH |Firmware update is finished unsuccessfully. |"2" | 

_Table 4.10 Enum: FirmwareVersionStatusCode_ 

- Firmware version status classification information.

|Code Name |Description |Code |
|---|---|---|
|FIRMWARE_VERSION_UP_TO_DATE |Up to date. |0 |
|FIRMWARE_VERSION_DOWNGRADE |Firmware downgrade. |1 |
|FIRMWARE_VERSION_UPGRADE |Firmware upgrade. |2 |

_Table 4.11 Enum: ServiceIdxCode_

- Indexing information to manage scanned device information by adapter.

|Code Name |Description |Code |
|---|---|---|
|SERVICE_FIRMWARE_UPGRADE |BLE FOTA service index value of BLE FOTA profile. |2 |
|SERVICE_DEVICE_INFO |Device information included service index value of BLE FOTA profile. |3 |

_Table 4.12 Enum: UpgradeVersionTypeCode_

- Firmware update(upgrade) type classification information.

|Code Name |Description |Code |
|---|---|---|
|FIRMWARE_MAJOR_UPGRADE |Major version upgrade. |0 |
|FIRMWARE_MINOR_UPGRADE |Minor version upgrade. |1 |
|FIRMWARE_MAJOR_DOWNGRADE |Major version downgrade. |2 |
|FIRMWARE_MINOR_DOWNGRADE |Minor version downgrade. |3 |
|FIRMWARE_UP_TO_DATE |Up to date. |4 |

_Table 4.13 Enum: UploadCode_

- Code information to send firmware data to the BLE device.

|Code Name |Description |Code |
|---|---|---|
|DEVICE_FIRMWARE_CURRENT_VERSION |Current firmware version information. |"3000" |
|DEVICE_FIRMWARE_NEW_VERSION |New firmware version information. |"3010" |
|DEVICE_FIRMWARE_NEW_VERSION_EMPTINESS |New firmware data is not exist on the BLE device. |"3011" |
|DEVICE_FIRMWARE_NEW_VERSION_EXISTENCE |New firmware data is exist on the BLE device. |"3012" |
|DEVICE_FIRMWARE_SEQUENCE_NUMBER |Sequence number of new firmware data. |"3020" |
|DEVICE_FIRMWARE_AVAILABLE_SEQUENCE_NUMBER |Sequence number of new firmware data on the BLE device. |"3021" |
|DEVICE_FIRMWARE_DATA_LEFT_COUNT |Left count of the firmware data to be transmitted. |"3022" |
|DEVICE_FIRMWARE_WRITABLE_SEQUENCE_NUMBER |Execute write property of sequence number. |"3023" |
|DEVICE_FIRMWARE_DATA_STATUS |Firmware data status information. |"3030" |
|DEVICE_FIRMWARE_DATA_STATUS_NORMAL |Firmware data status is normal. |"3031" |
|DEVICE_FIRMWARE_DATA_STATUS_VALID |Firmware data is valid. |"3032" |
|DEVICE_FIRMWARE_DATA_STATUS_INVALID |Firmware data is invalid. |"3033" |
|DEVICE_FIRMWARE_UPGRADE_TYPE |Firmware upgrade(update) type information. |"3040" |
|DEVICE_FIRMWARE_UPGRADE_TYPE_NORMAL |Firmware upgrade normal type. |"3041" |
|DEVICE_FIRMWARE_UPGRADE_TYPE_FORCED |Firmware upgrade forced type. |"3042" |
|DEVICE_FIRMWARE_STATUS |Firmware upgrade(update) status information. |"3050" |
|DEVICE_FIRMWARE_STATUS_NORMAL |Firmware upgrade(update) status is normal. |"3051" |
|DEVICE_FIRMWARE_STATUS_SUCCESSFUL_FINISH |Firmware upgrade(update) is finished successfully. |"3052" |
|DEVICE_FIRMWARE_STATUS_ABNORMAL_FINISH |Firmware upgrade(update)is finished abnormally. |"3053" |
|DEVICE_FIRMWARE_RESET |Reset BLE device. |"3060" |
|DEVICE_INFORMATION_MANUFACTURER_NAME |BLE device manufacturer information. |"3100" |
|DEVICE_INFORMATION_MODEL_NUMBER |BLE device model number information. |"3101" |
|DEVICE_INFORMATION_SERIAL_NUMBER |BLE device serial number information. |"3102" |
|DEVICE_EXTRA_DATA |etc. data. |"3200" |

### 4.4. BLE FOTA Attributes

|UUID |Attr. Name |Property |Note |
|---|---|---|---|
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

### 4.5. Methods Summary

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

## 5. Use Case

BLE FOTA Library for android use example.

### 5.1. AndroidManifest.xml

* Android feature & permissions 

_Table 5.1 Feature List_

|Feature |Description |Note |
|---|---|---|
|android.hardware.bluetooth_le |Application is available to Bluetooth Low Energy(BLE) radio |required="true" |

_Table 5.2 Permission List_

|Permission |Description |Note |
|---|---|---|
|android.permission.BLUETOOTH |Enable Bluetooth pairing. | |
|android.permission.BLUETOOTH_ADMIN |Enable Bluetooth pair device scanning. | |
|android.permission.READ_PHONE_STATE |Enable to access phone state by read only. | |
|android.permission.INTERNET |Enable to open network socket. | |
|android.permission.ACCESS_NETWORK_STATE |Enable to access network information. | |
|android.permission.ACCESS_WIFI_STATE |Enable to access WiFi network information. | |
|android.permission.READ_EXTERNAL_STORAGE |Enable to read external memory. | |
|android.permission.WRITE_EXTERNAL_STORAGE |Enable to write external memory. | |
|android.permission.WAKE_LOCK |Enable to activate processor in sleep mode. | |

### 5.2. Bluetooth & Network Support 

* [Sample Code of BLE](http://developer.android.com/samples/BluetoothLeGatt/src/com.example.android.bluetoothlegatt/DeviceScanActivity.html "Google Development Sample Project")

<pre><code class="java">
    // ellipsis..

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Use this check to determine whether BLE is supported on the device.
        // Then you can selectively disable BLE-related features.
        if (!getPackageManager().hasSystemFeature(PackageManager.FEATURE_BLUETOOTH_LE)) {
            Toast.makeText(this, R.string.ble_not_supported, Toast.LENGTH_SHORT).show();
            finish();
        }

        // Getting Bluetooth adapter of BLE setting up(support check & activation).
        // Initializes a Bluetooth adapter.
        // For API level 18 and above, get a reference to BluetoothAdapter through BluetoothManager.
        final BluetoothManager bluetoothManager =
                (BluetoothManager) getSystemService(Context.BLUETOOTH_SERVICE);
        mBluetoothAdapter = bluetoothManager.getAdapter();

        if (mBluetoothAdapter == null) {
            Toast.makeText(this, R.string.error_bluetooth_not_supported, Toast.LENGTH_SHORT).show();
            finish();
            return;
        }

    @Override
    protected void onResume() {
        super.onResume();
        // Bluetooth activation of BLE setting up(support check & activation).
        // Ensures Bluetooth is enabled on the device.
        // If Bluetooth is not currently enabled, fire an intent to display a dialog asking the user to grant permission to enable it.
        if (!mBluetoothAdapter.isEnabled()) {
            Intent enableBtIntent = new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
            startActivityForResult(enableBtIntent, REQUEST_ENABLE_BT);
        }

        // Check WiFi enabled.
        mContext = getApplicationContext();
        if (!checkWiFiOn(mContext)) {
            Intent enableWiFiIntent = new Intent(Settings.ACTION_WIFI_SETTINGS);
            startActivityForResult(enableWiFiIntent, REQUEST_ENABLE_WIFI);
        }
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        // User chose not to enable Bluetooth.
        if (requestCode == REQUEST_ENABLE_BT && resultCode == Activity.RESULT_CANCELED) {
            finish();
            return;
        }
        // User chose not to enable WiFi.
        if (requestCode == REQUEST_ENABLE_WIFI && resultCode == Activity.RESULT_CANCELED) {
            //finish();
            return;
        }
        super.onActivityResult(requestCode, resultCode, data);
    }

    /**
     * Check WiFi enabled.
     * @param context is Context of the application.
     * @return WiFi state enabled or not by boolean value.
     */
    private boolean checkWiFiOn(Context context) {
        WifiManager wifiManager = (WifiManager) context.getSystemService(context.WIFI_SERVICE);

        return wifiManager.isWifiEnabled();
    }

    // ellipsis.. 
</code></pre>

### 5.3. BLE Device Scanning

<pre><code class="java">
    // ellipsis..

    private static BflDeviceScanner sBflDeviceScanner;

    /**
     * Scanning service initialization result callback.
     */
    BflDeviceScanner.OnScanningSvcInit mScanningSvcInit = new BflDeviceScanner.OnScanningSvcInit() {
        @Override
        public void onScanningSvcInit(boolean initResult) {
            if (!initResult) {
                // If BLE related features is not supported, finish the app.
                getActivity().finish();
            }
        }
    };

    /**
     * Scanning state callback.
     */
    BflDeviceScanner.OnScanningState mScanningState = new BflDeviceScanner.OnScanningState() {
        @Override
        public void onScanningState(boolean state) {
            mScanning = state;
            try {
                getFragmentManager().invalidateOptionsMenu();
            } catch(NullPointerException e) {
                e.printStackTrace();
            }
        }
    };

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        mContext = getActivity().getApplicationContext();
        // Create BLE FOTA Library scanner object & register callbacks.
        sBflDeviceScanner = new BflDeviceScanner(mContext);
        sBflDeviceScanner.setOnScanningSvcInit(mScanningSvcInit);
        sBflDeviceScanner.setOnScanningState(mScanningState);
    }

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);

        ListView listView;
        // Initialize & set BLE FOTA Library list view adapter.
        sBflDeviceScanner.createAdapter(mContext);
        listView = (ListView) mView.findViewById(R.id.list);
        listView.setAdapter(sBflDeviceScanner.sLeDeviceListAdapter);

        listView.setOnItemClickListener(new AdapterView.OnItemClickListener() {
            @Override
            public void onItemClick(AdapterView<?> adapterView, View view, int i, long l) {
                mCallback.onDeviceSelected(i);
            }
        });

        // Connect BLE FOTA Library device scan service.
        sBflDeviceScanner.connectScanSvc();
    }

    // ellipsis..

    @Override
    public boolean onOptionsItemSelected(MenuItem item) {
        switch (item.getItemId()) {
            case R.id.menu_scan:
                // Start BLE FOTA Library device scanning using service.
                //sBflDeviceScanner.startScanning(); // Default scan period: 10000
                sBflDeviceScanner.startScanning(10000);

                break;

            case R.id.menu_stop:
                // Stop BLE FOTA Library device scanning.
                sBflDeviceScanner.stopScanning();

                getActivity().invalidateOptionsMenu();
                break;
        }
        return true;
    }

    @Override
    public void onResume() {
        super.onResume();

        // Register BLE FOTA Library device scan service.
        sBflDeviceScanner.registerBflScanReceiver();
    }

    @Override
    public void onPause() {
        super.onPause();

        // Clear BLE FOTA Library device list adapter.
        sBflDeviceScanner.sLeDeviceListAdapter.clear();
        sBflDeviceScanner.sLeDeviceListAdapter.notifyDataSetChanged();
    }

    @Override
    public void onDestroy() {
        super.onDestroy();

        // Unregister BLE FOTA Library device scan service receiver.
        sBflDeviceScanner.unregisterBflScanReceiver();
        sBflDeviceScanner.stopScanning();

        // Disconnect BLE FOTA Library device scan service.
        sBflDeviceScanner.disconnectScanSvc();
    }

    // ellipsis..
</code></pre>

### 5.4. Firmware Download to The Smart Device & Firmware Upload to The BLE Device

* BLE FOTA Library for Android main API to do firmware Download & Upload.

<pre><code class="java">
    // ellipsis..

    private static BflFwUploader sBflFwUploader;
    private static BflFwDownloader sBflFwDownloader;

    // ellipsis..

    /**
     * Firmware download service initialization result callback.
     */
    BflFwDownloader.OnDownloadSvcInit mDownloadSvcInit = new BflFwDownloader.OnDownloadSvcInit() {
        @Override
        public void onDownloadSvcInit(boolean initResult) {
            if (!initResult) {
                // TODO: If you want to enable a network state by a user, use onActivityResult method and so on here.
                Log.e(TAG, "BLE FOTA Library Firmware Download Service is not started.");
            }
        }
    };

    /**
     * Firmware information from the server callback.
     */
    BflFwDownloader.OnFirmwareInfoListener mFirmwareInfoListener = new BflFwDownloader.OnFirmwareInfoListener() {
        @Override
        public void onFirmwareInfoListener(String code, String info) {
            if (DownloadCode.SERVER_CONN_ERROR_UNKNOWN_DEVICE.getCode().equals(info)) {
                Toast.makeText(getActivity().getApplicationContext(),
                        "Bluetooth device is not registered with the server.", Toast.LENGTH_SHORT).show();
            } else if (DownloadCode.FIRMWARE_DOWNLOAD_ERROR_INVALIDATE_DATA.getCode().equals(info)) {
                Toast.makeText(getActivity().getApplicationContext(),
                        "Existing file is invalid data. Start firmware download again.", Toast.LENGTH_SHORT).show();
            }
        }
    };

    /**
     * Firmware download progress callback.
     */
    BflFwDownloader.OnProgressCountListener mProgressCountListener = new BflFwDownloader.OnProgressCountListener() {
        @Override
        public void onProgressCountListener(String state, int size) {
            if (DownloadCode.FIRMWARE_DOWNLOAD_PROCESS_STARTING_DOWNLOAD.getCode().equals(state)) {
                mFirmwareSize = size;
                mProgressFlag = true; // boolean type flag for progress bar activation to notify download status.
                Log.i(TAG, "Firmware data download started from the server. " +
                        "Firmware data size: " + size);

                // Execute firmware download progress dialog.
                mFirmwareDownloadProgress = new FirmwareDownloadProgress();
                mFirmwareDownloadProgress.executeOnExecutor(AsyncTask.THREAD_POOL_EXECUTOR);

            } else if (DownloadCode.FIRMWARE_DOWNLOAD_PROGRESSING.getCode().equals(state)) {
                mProgressCount = size;

            } else if (DownloadCode.FIRMWARE_DOWNLOAD_PROCESS_FINISHING_DOWNLOAD.getCode().equals(state)) {
                mProgressFlag = false;
                mProgressCount = size;
                Log.i(TAG, "Firmware data download finished.");
            }
        }
    };

    /**
     * Firmware upload service initialization result callback.
     */
    BflFwUploader.OnUploadSvcInit mUploadSvcInit = new BflFwUploader.OnUploadSvcInit() {
        @Override
        public void onUploadSvcInit(boolean initResult) {
            if (!initResult) {
                Log.e(TAG, "BLE FOTA Library Firmware Upload Service is not started.");
                //getActivity().finish();
            }
        }
    };

    /**
     * BLE connection state callback.
     */
    BflFwUploader.OnConnectionState mConnectionStateListener = new BflFwUploader.OnConnectionState() {
        @Override
        public void onConnectionState(boolean state) {
            mConnected = state; // boolean type flag for BLE connection state update.

            if (state) {
                updateConnectionState(R.string.connected);
                getActivity().invalidateOptionsMenu(); // Button state update for BLE connection creation and close.

                // Firmware file selection is activated, when connection is created.
                if (mFotaButton != null) {
                    mFotaButton.setEnabled(true);
                }
            } else {
                updateConnectionState(R.string.disconnected);
                getActivity().invalidateOptionsMenu();

                clearDataField(); // Clear display information by extinction of BLE connection.
                mIsClickable = true; // boolean type flag to prevent double click of FOTA execution button & click in doing FOTA.

                if (mFotaButton != null) {
                    mFotaButton.setEnabled(false);
                }
            }
        }
    };

    /**
     * The adapter of GATT service list update callback.
     */
    BflFwUploader.OnUpdateGattServiceListener mUpdateGattServiceListener = new BflFwUploader.OnUpdateGattServiceListener() {
        @Override
        public void onUpdateGattServiceListener(SimpleExpandableListAdapter gattServiceAdapter) {
            displayGattServices(gattServiceAdapter);
        }
    };

    /**
     * Device and firmware status related information callback.
     */
    BflFwUploader.OnDeviceInfoListener mDeviceInfoListener = new BflFwUploader.OnDeviceInfoListener() {
        @Override
        public void onDeviceInfoListener(String code, String data) {
            if (UploadCode.DEVICE_FIRMWARE_CURRENT_VERSION.getCode().equals(code)) {
                mFirmwareCurrentVersion = data;

                displayTxt(mFirmwareVersion, data);

            } else if (UploadCode.DEVICE_FIRMWARE_NEW_VERSION_EMPTINESS.getCode().equals(code)) {
                mFirmwareNewVersion = data;

                displayTxt(mDataField, "NEW FIRMWARE VERSION: " + data);

                Toast.makeText(getActivity().getApplicationContext(),
                        "A new firmware data does not exists on the target device.", Toast.LENGTH_SHORT).show();

            } else if (UploadCode.DEVICE_FIRMWARE_NEW_VERSION_EXISTENCE.getCode().equals(code)) {
                mFirmwareNewVersion = data;

                displayTxt(mDataField, "NEW FIRMWARE VERSION: " + data);

                Toast.makeText(getActivity().getApplicationContext(),
                        "Another new firmware data exists on the target device.", Toast.LENGTH_SHORT).show();

            } else if (UploadCode.DEVICE_FIRMWARE_DATA_STATUS_NORMAL.getCode().equals(code)) {
                displayTxt(mDataField, "FIRMWARE DATA HAS NOT BEEN VERIFIED YET");

            } else if(UploadCode.DEVICE_FIRMWARE_DATA_STATUS_VALID.getCode().equals(code)) {
                displayTxt(mDataField, "FIRMWARE DATA IS VALID");

            } else if(UploadCode.DEVICE_FIRMWARE_DATA_STATUS_INVALID.getCode().equals(code)) {
                displayTxt(mDataField, "FIRMWARE DATA IS INVALID");
                mIsClickable = true;

            } else if (UploadCode.DEVICE_FIRMWARE_UPGRADE_TYPE_NORMAL.getCode().equals(code)) {
                displayTxt(mDataField, "NORMAL MODE TYPE: " + data);

            } else if (UploadCode.DEVICE_FIRMWARE_UPGRADE_TYPE_FORCED.getCode().equals(code)) {
                displayTxt(mDataField, "FORCED MODE TYPE: " + data);

            } else if (UploadCode.DEVICE_FIRMWARE_STATUS_NORMAL.getCode().equals(code)) {
                displayTxt(mDataField, "FIRMWARE UPDATING IS NOT OVER YET");

            } else if (UploadCode.DEVICE_FIRMWARE_STATUS_SUCCESSFUL_FINISH.getCode().equals(code)) {
                displayTxt(mDataField, "FIRMWARE UPDATING IS FINISHED SUCCESSFULLY");

            } else if (UploadCode.DEVICE_FIRMWARE_STATUS_ABNORMAL_FINISH.getCode().equals(code)) {
                displayTxt(mDataField, "FIRMWARE UPDATING IS FINISHED ABNORMALLY");
                mIsClickable = true;

            } else if (UploadCode.DEVICE_FIRMWARE_RESET.getCode().equals(code)) {
                mIsClickable = true;

            } else if (UploadCode.DEVICE_INFORMATION_MANUFACTURER_NAME.getCode().equals(code)) {
                displayTxt(mManufacturerName, data);

            } else if (UploadCode.DEVICE_INFORMATION_MODEL_NUMBER.getCode().equals(code)) {
                displayTxt(mModelNumber, data);

            } else if (UploadCode.DEVICE_INFORMATION_SERIAL_NUMBER.getCode().equals(code)) {
                displayTxt(mSerialNumber, data);

            } else if (UploadCode.DEVICE_EXTRA_DATA.getCode().equals(code)) {
                displayTxt(mDataField, data);
            }
        }

        @Override
        public void onDataSequenceNumberListener(String code, int data) {
            if (UploadCode.DEVICE_FIRMWARE_AVAILABLE_SEQUENCE_NUMBER.getCode().equals(code)) {
                displayTxt(mDataField, "CURRENT SEQUENCE NUMBER OF TRANSMITTING FIRMWARE DATA: " + data);

            } else if (UploadCode.DEVICE_FIRMWARE_DATA_LEFT_COUNT.getCode().equals(code)) {
                displayTxt(mDataField, "LEFT DATA COUNT: " + data);

            } else if (UploadCode.DEVICE_FIRMWARE_WRITABLE_SEQUENCE_NUMBER.getCode().equals(code)) {
                displayTxt(mDataField, "" + data);

            }
        }
    };

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        mContext = getActivity().getApplicationContext(); 
        // Create BLE FOTA Library firmware downloader object & register callbacks.
        sBflFwDownloader = new BflFwDownloader(mContext);
        sBflFwDownloader.setOnDownloadSvcInit(mDownloadSvcInit);
        sBflFwDownloader.setOnFirmwareInfoListener(mFirmwareInfoListener);
        sBflFwDownloader.setOnProgressCountListener(mProgressCountListener);
        // Create BLE FOTA Library firmware uploader object & register callbacks.
        sBflFwUploader = new BflFwUploader(mContext);
        sBflFwUploader.setOnUploadSvcInit(mUploadSvcInit);
        sBflFwUploader.setOnConnectionState(mConnectionStateListener);
        sBflFwUploader.setOnUpdateGattServiceListener(mUpdateGattServiceListener);
        sBflFwUploader.setOnDeviceInfoListener(mDeviceInfoListener);
    }

    @Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {
        // ellipsis..

        mFotaButton = (Button) view.findViewById(R.id.button);
        mFotaButton.setOnClickListener(mBtListener);
        // ellipsis..
    }

    // ellipsis..

    /**
     * Firmware upgrade type flag.
     * Value 0: Normal upgrade.
     * Value 1: Forced upgrade.
     */
    private OnTypeButtonSelectedListener onTypeButtonSelectedListener = new OnTypeButtonSelectedListener() {
        @Override
        public void onTypeSelected(int index) {
            if (index != 0) {
                sBflFwUploader.setFirmwareUpgradeType((byte) 1);
            } else {
                sBflFwUploader.setFirmwareUpgradeType((byte) 0);
            }
        }
    };

    /**
     * Firmware data selection & FOTA execution.
     */
    private OnFileSelectedListener onFileSelectedListener = new OnFileSelectedListener() {
        @Override
        public void onSelected(String path, String fileName) {
            Log.d(TAG, "length: " + fileName.length() + ", is clickable: " + mIsClickable);
            if ((fileName.length() > 0) && (mFirmwareNewVersion != null)) {

                String filePath = path + fileName;
                String firmwareVersion = BflUtil.extractVersionName(fileName);

                // Set the file path of the firmware to be upgraded.
                sBflFwUploader.setFilePath(filePath);
                // Set the new firmware version information.
                sBflFwUploader.setFirmwareVersion(firmwareVersion);

                if (BflUtil.checkFileSize(filePath)) {
                    if (BflUtil.checkFileName(firmwareVersion)) {
                        sBflFwUploader.setAutoProgressFlag(true);

                        if (mFirmwareNewVersion.equals(firmwareVersion)) {
                            AlertDialog.Builder builder = new AlertDialog.Builder(getActivity());
                            builder.setTitle("RESUME");
                            builder.setMessage(fileName + " exists on the target device. Do you want to resume transmission?");
                            builder.setPositiveButton("Yes (Upgrade)", new DialogInterface.OnClickListener() {
                                @Override
                                public void onClick(DialogInterface dialogInterface, int i) {
                                    sBflFwUploader.executeReadSequenceNumber(); // Check a sequence number of the file on the server.
                                }
                            });
                            builder.setNegativeButton("No", new DialogInterface.OnClickListener() {
                                @Override
                                public void onClick(DialogInterface dialogInterface, int i) {
                                    dialogInterface.cancel();
                                }
                            });

                            AlertDialog dialog = builder.create();
                            dialog.show();
                        } else {
                            int upgradeVersionType = BflUtil.compareVersion(mFirmwareCurrentVersion, firmwareVersion);

                            if (upgradeVersionType == UpgradeVersionTypeCode.FIRMWARE_MAJOR_UPGRADE.getCode()) {
                                Toast.makeText(getActivity().getApplication(), "Major update.", Toast.LENGTH_LONG).show();

                            } else if (upgradeVersionType == UpgradeVersionTypeCode.FIRMWARE_MINOR_UPGRADE.getCode()) {
                                Toast.makeText(getActivity().getApplicationContext(), "Minor update", Toast.LENGTH_LONG).show();

                            } else if (upgradeVersionType == UpgradeVersionTypeCode.FIRMWARE_MAJOR_DOWNGRADE.getCode()) {
                                Toast.makeText(getActivity().getApplicationContext(), "Major downgrade", Toast.LENGTH_LONG).show();

                            } else if (upgradeVersionType == UpgradeVersionTypeCode.FIRMWARE_MINOR_DOWNGRADE.getCode()) {
                                Toast.makeText(getActivity().getApplicationContext(), "Minor downgrade", Toast.LENGTH_LONG).show();
                            }
                            // Check upgrade type (major | minor) & transmit version information of the new firmware data.
                            sBflFwUploader.executeWriteFirmwareNewVersion(firmwareVersion);

                            Toast.makeText(getActivity().getApplicationContext(),
                                    "Transmitting " + fileName, Toast.LENGTH_LONG).show();
                        }
                    } else {
                        Toast.makeText(getActivity().getApplication(), "File name format: \"00-00-00\"", Toast.LENGTH_LONG).show();
                    }
                } else {
                    Toast.makeText(getActivity().getApplicationContext(), "Maximum file size: 100KB", Toast.LENGTH_LONG).show();
                }
            } else {
                Toast.makeText(getActivity().getApplication(), "Please select a file", Toast.LENGTH_LONG).show();
            }
        }
    };

    @Override
    public void onActivityCreated(Bundle savedInstanceState) {
        super.onActivityCreated(savedInstanceState);

        // Connect BLE FOTA Library firmware download service.
        sBflFwDownloader.connectDownloadSvc(mDeviceAddress);
        // Connect BLE FOTA Library firmware upload service.
        sBflFwUploader.connectUploadSvc(mDeviceAddress, true);
    }

    @Override
    public void onResume() {
        super.onResume();

        // Register BLE FOTA Library firmware download service.
        sBflFwDownloader.registerBflDownloadReceiver();
        // Register BLE FOTA Library firmware upload service.
        sBflFwUploader.registerBflUploadReceiver(mContext);
    }

    @Override
    public void onPause() {
        super.onPause();

        try {
            mFirmwareDownloadProgress.cancel(true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public void onDestroy() {
        super.onDestroy();

        // Unregister BLE FOTA Library firmware download service receiver.
        sBflFwDownloader.unregisterBflDownloadReceiver();
        // Unregister BLE FOTA Library firmware upload service receiver.
        sBflFwUploader.unregisterBflUploadReceiver();
        // Disconnect BLE FOTA Library firmware download service.
        sBflFwDownloader.disconnectDownloadSvc();
        // Disconnect BLE FOTA Library firmware upload service.
        sBflFwUploader.disconnectUploadSvc();
    }

    // ellipsis..
</code></pre>