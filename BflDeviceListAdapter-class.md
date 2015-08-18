# BflDeviceListAdapter class

##  Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|void |addDevice(java.lang.String macAddress, java.lang.String deviceName, int rssi |Add the device information in the list. | |
|void |clear() |Clear device list. | |
|int |getCount() |Get the total count of the data. | |
|BflDeviceListAdapter.BleDevice |getDevice(int position) |Get the device information of the selected position. | |
|java.lang.Object |getItem(int i) |Get data of the specific position. | |
|long |getItemId(int i) |Get data item position of the selected item. | |
|android.view.View |getView(int i, android.view.View view, android.view.ViewGroup viewGroup) |The adapter & view are used to show scanned device list on the list view. | |

## Method Detail

### - addDevice

|addDevice |
|---|
|public void addDevice(java.lang.String macAddress, java.lang.String deviceName, int rssi)|
| _Add the device information in the list._ |
|*Parameters* :|
|macAddress - is MAC address of the device.|
|deviceName - is device name composed of string. |

### - getDevice

|getDevice |
|---|
|public BflDeviceListAdapter.BleDevice getDevice(int position)|
| _Get the device information of the selected position._ |
|*Parameters* :|
|position - is the selected item in the list.|
|*Returns* :|
|the device information. |

### - clear

|clear |
|---|
|public void clear()|
| _Clear device list._ |

### - getCount

|getCount |
|---|
|public int getCount()|
| _Get the total count of the data._ |
|*Returns* :|
|The total count. |

### - getItem

|getItem |
|---|
|public java.lang.Object getItem(int i)|
| _Get data of the specific position._ |
|*Parameters* :|
|i - is the selected position.|
|*Returns* :|
|Data of the selected position. |

### - getItemId

|getItemId |
|---|
|public long getItemId(int i)|
| _Get the item position of the selected item._ |
|*Parameters* :|
|i - is the selected item.|
|*Returns* :|
|is the position of the selected item. |

### - getView

|getView |
|---|
|public android.view.View getView(int i, android.view.View view, android.view.ViewGroup viewGroup)|
| _The adapter & view are used to show scanned device list on the list view._ |
|*Parameters* :|
|i - The position of the item within the adapter's data set of the item whose view we want.|
|view - The old view to reuse, if possible. Note: You should check that this view is non-null and of an appropriate type before using. If it is not possible to convert this view to display the correct data, this method can create a new view. Heterogeneous lists can specify their number of view types, so that this View is always of the right type (see Adapter.getViewTypeCount() and Adapter.getItemViewType(int)).|
|viewGroup - The parent that this view will eventually be attached to|
|*Returns* :|
|A View corresponding to the data at the specified position. |