Welcome to the ibeacon-scanner-android wiki!

# Goals

* Make it easy to scan for iBeacons on Android.
* Make use of the Adroid's [ScanFilters](https://developer.android.com/reference/android/bluetooth/le/ScanFilter.html) to save power and only get notified when we enter the range of an iBeacon the app is monitoring.
* Be able to monitor multiple iBeacons.
* Only start scanning when possible and pass appropriate error messages when it is not possible.
* On iOS, apps are notified when they exit the range of an iBeacon. Add this behavior.
* The OnScanResult is called every few seconds when we are in the range of an iBeacon. Only pass the first, as an enter. Even when the service or app restarts. Until exit has happened.
* The IBeaconScanner can be used in an App (foreground) or in a Service (background).
* Scan with mode [ScanSettings.SCAN_MODE_LOW_POWER](https://developer.android.com/reference/android/bluetooth/le/ScanSettings.html#SCAN_MODE_LOW_POWER) to use less power.

# Requirements to perform an iBeacon scan

* Have a Bluetooth LE chip: **any**.
* Have Bluetooth on: **any**.
* At least Android 5.
* Have location on: **Android 6+**.
* Have [location runtime permission](https://developer.android.com/training/permissions/requesting.html): **Android 6+**.
* Maximum start 5 scans in 30 seconds: **Android 7+**.
* Have Bluetooth permission: **Samsung Knox**.

# News

* [http://developer.inthepocket.mobi/2016/11/24/ibeacon-scanner-android/](http://developer.inthepocket.mobi/2016/11/24/ibeacon-scanner-android/)
* [http://getharald.com/blog2/product-update-december?utm_content=buffer62451&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer](http://getharald.com/blog2/product-update-december?utm_content=buffer62451&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)