# BflFwDownloadService class

## Method Summary

|Modifier and Type |Method |Description |Note |
|---|---|---|---|
|private void |broadcastUpdate(java.lang.String action) |Update firmware download progress information. | |
|private void |broadcastUpdate(java.lang.String action, int info) |Update firmware data information. | |
|private void |broadcastUpdate(java.lang.String action, java.lang.String info) |Update firmware data information. | |
|private void |getFirmware(java.lang.String downloadUrl) |Get firmware data. ||
|private void |getFirmwareInfo(java.lang.String serverUrl) |Get firmware information to be updated. | |
|private void |makeFirmwareFileName(java.lang.String firmwareName) |Make a firmware file name by firmware version information. ||
|android.os.IBinder |onBind(android.content.Intent intent) |Return the communication channel to the service. ||
|void |onCreate() |Called by the system when the service is first created. ||
|void |onDestroy() |Called by the system to notify a Service that it is no longer used and is being removed. ||
|int |onStartCommand(android.content.Intent intent, int flags, int startId) |Called by the system every time a client explicitly starts the service by calling Context.startService(android.content.Intent), providing the arguments it supplied and a unique integer token representing the start request. ||
|boolean |onUnbind(android.content.Intent intent) |Called when all clients have disconnected from a particular interface published by the service. | |

## Method Detail

### - broadcastUpdate

|broadcastUpdate |
|---|
|private void broadcastUpdate(java.lang.String action)|
| _Update firmware download progress information._ |
|*Parameters* :|
|action - used for filtering. |

### - broadcastUpdate

|broadcastUpdate |
|---|
|private void broadcastUpdate(java.lang.String action, java.lang.String info)|
| _Update firmware data information._ |
|*Parameters* :|
|action - used for filtering.|
|info - is firmware data information. |

### - broadcastUpdate

|broadcastUpdate |
|---|
|private void broadcastUpdate(java.lang.String action, int info)|
| _Update firmware data information._ |
|*Parameters* :|
|action - used for filtering.|
|info - is firmware data information. |

### - getFirmware

|getFirmware |
|---|
|private void getFirmware(java.lang.String downloadUrl)|
| _Get firmware data._ |
|*Parameters* :|
|downloadUrl - is the URL of firmware managing server to get firmware data. |

### - getFirmwareInfo

|getFirmwareInfo |
|---|
|private void getFirmwareInfo(java.lang.String serverUrl)|
| _Get firmware information to be updated._ |
|*Parameters* :|
|serverUrl - is the URL of firmware managing server to be able to request firmware information. |

### - makeFirmwareFileName

|makeFirmwareFileName |
|---|
|private void makeFirmwareFileName(java.lang.String firmwareName)|
| _Make a firmware file name by firmware version information._ |
|*Parameters* :|
|firmwareName - is a firmware file name. |

### - onBind

|onBind |
|---|
|public android.os.IBinder onBind(android.content.Intent intent)|
| _Description copied from class: android.app.Service|
|Return the communication channel to the service. May return null if clients can not bind to the service. The returned IBinder is usually for a complex interface that has been described using aidl.|
|Note that unlike other application components, calls on to the IBinder interface returned here may not happen on the main thread of the process. More information about the main thread can be found in Processes and Threads._ |
|*Specified by* :|
|onBind in class android.app.Service|
|*Parameters* :|
|intent - The Intent that was used to bind to this service, as given to Context.bindService. Note that any extras that were included with the Intent at that point will not be seen here.|
|*Returns* :|
|Return an IBinder through which clients can call on to the service. |

### - onCreate

|onCreate |
|---|
|public void onCreate()|
| _Description copied from class: android.app.Service Called by the system when the service is first created. Do not call this method directly._ |
|*Overrides* :|
|onCreate in class android.app.Service |

### - onDestroy

|onDestroy |
|---|
|public void onDestroy()|
| _Description copied from class: android.app.Service Called by the system to notify a Service that it is no longer used and is being removed. The service should clean up any resources it holds (threads, registered receivers, etc) at this point. Upon return, there will be no more calls in to this Service object and it is effectively dead. Do not call this method directly._ |
|*Overrides* :|
|onDestroy in class android.app.Service |

### - onStartCommand

|onStartCommand |
|---|
|public int onStartCommand(android.content.Intent intent, int flags, int startId)|
| _Description copied from class: android.app.Service Called by the system every time a client explicitly starts the service by calling Context.startService(android.content.Intent), providing the arguments it supplied and a unique integer token representing the start request. Do not call this method directly._ |
| _For backwards compatibility, the default implementation calls Service.onStart(android.content.Intent, int) and returns either Service.START_STICKY or Service.START_STICKY_COMPATIBILITY._ |
| _If you need your application to run on platform versions prior to API level 5, you can use the following model to handle the older Service.onStart(android.content.Intent, int) callback in that case. The handleCommand method is implemented by you as appropriate:_ |
| _Note that the system calls this on your service's main thread. A service's main thread is the same thread where UI operations take place for Activities running in the same process. You should always avoid stalling the main thread's event loop. When doing long-running operations, network calls, or heavy disk I/O, you should kick off a new thread, or use AsyncTask._ |
|*Overrides* :|
|onStartCommand in class android.app.Service|
|*Parameters* :|
|intent - The Intent supplied to Context.startService(android.content.Intent), as given. This may be null if the service is being restarted after its process has gone away, and it had previously returned anything except Service.START_STICKY_COMPATIBILITY.|
|flags - Additional data about this start request. Currently either 0, Service.START_FLAG_REDELIVERY, or Service.START_FLAG_RETRY.|
|startId - A unique integer representing this specific request to start. Use with Service.stopSelfResult(int).|
|*Returns* :|
|The return value indicates what semantics the system should use for the service's current started state. It may be one of the constants associated with the Service.START_CONTINUATION_MASK bits.|
|*See Also* :|
|Service.stopSelfResult(int) |

### - onUnbind

|onUnbind |
|---|
|public boolean onUnbind(android.content.Intent intent)|
| _Description copied from class: android.app.Service Called when all clients have disconnected from a particular interface published by the service. The default implementation does nothing and returns false._ |
|*Overrides* :|
|onUnbind in class android.app.Service|
|*Parameters* :|
|intent - The Intent that was used to bind to this service, as given to Context.bindService. Note that any extras that were included with the Intent at that point will not be seen here.|
|*Returns* :|
|Return true if you would like to have the service's Service.onRebind(android.content.Intent) method later called when new clients bind to it. |