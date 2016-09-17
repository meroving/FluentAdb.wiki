## Introduction
## Sample code
 ```c#
 var adb = Adb.Get("..\\..\\..\\adb\\adb.exe");
 var devices = await adb.GetDevices(cancellationToken);
 var deviceInfo = devices.FirstOrDefault(d => d.State == DeviceState.Online);
 if (deviceInfo == null)
 {
    MessageBox.Show("No device with ADB interface is connected");
    return;
 }
 var targetAdb = adb.Target(deviceInfo.SerialNumber);
 var model = await targetAdb.Shell.GetProperty("ro.product.model", cancellationToken);
 var manufacturer = await targetAdb.Shell.GetProperty("ro.product.manufacturer", cancellationToken);
 var result = await targetAdb.Install(apkFilePath, InstallOptions.ReinstallKeepingData, cancellationToken);
 ```
## Getting started
[[Initializing ADB|adb-initialize]]
## FAQ
## See also
[Official ADB manual](https://developer.android.com/studio/command-line/adb.html)