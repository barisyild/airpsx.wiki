You can directly call any function with “@:hscriptVariable” macros from within the project.

![image](https://github.com/user-attachments/assets/025387d6-0e13-40a2-98f8-c724669a9c20)

## Std Classes
You can use Haxe's std classes.
- [Standard Library](https://haxe.org/manual/std.html)
- [Haxe API](https://api.haxe.org/index.html)

### Example
```haxe
import sys.FileSystem;

FileSystem.readDirectory("/system_data").join(","); // eap,priv,common,temp,music_core,settings,nobackup,game,playgo,httpcache,savedata,savedata_prospero
```
- [sys.FileSystem](https://api.haxe.org/sys/FileSystem.html)

## Custom Functions

```haxe
sceRandomGetRandomNumber(array:Array<cpp.UInt8>):Void;
sceLncUtilLaunchApp(titleId:String, ?userId:Null<Int>, ?appOpt:Int, ?crashReport:Int, ?checkFlag:cpp.lib.LncAppParamFlag):Int;
sceSystemServiceLaunchWebBrowser(url:String):Bool;
statvfs(path:String):Null<cpp.lib.sys.StatVFSTypedef>;
statvfs_formatted(path:String):Null<{ used:haxe.Int64, total:haxe.Int64, free:haxe.Int64, available:haxe.Int64 }>;
sceKernelGetCpuTemperature():Int;
sceKernelGetCpuFrequency():Float;
sceKernelSendNotificationRequest(message:String):Void;
sceKernelGetHwModelName():String;
sceKernelGetHwSerialNumber():String;
sceKernelGetSocSensorTemperature(?sensor:Int):Int;
sceKernelGetAppInfo(pid:cpp.PidT):cpp.extern.AppInfoTypedef;
sceKernelGetAppCategoryType(pid:cpp.PidT):cpp.extern.ApplicationCategoryType;
statfs(path:String):Null<cpp.lib.sys.StatFSTypedef>;
sysctlbyname(key:String):Null<haxe.io.Bytes>;
```
## Samples

### Hello World
```haxe
sceKernelSendNotificationRequest("Hello World");
```
- [sceKernelSendNotificationRequest](https://github.com/barisyild/airpsx/blob/599c7a67aa163cc467cc725b4397af40f91b338d/src/cpp/lib/LibKernel.hx#L32)

### Kernel Boot Time
```haxe
import haxe.io.BytesInput;

var bytes = sysctlbyname("kern.boottime");
var bytesInput = new BytesInput(bytes);
Date.fromTime(bytesInput.readInt32() * 1000);
```
- [sysctlbyname](https://github.com/barisyild/airpsx/blob/599c7a67aa163cc467cc725b4397af40f91b338d/src/cpp/lib/LibSysCtl.hx#L9)
- [haxe.io.BytesInput](https://api.haxe.org/haxe/io/BytesInput.html)
- [Date.fromTime](https://api.haxe.org/Date.html#fromTime)
- [haxe.io.Input.readInt32](https://api.haxe.org/haxe/io/Input.html#readInt32)

### Temperature Notification
```haxe
var cpuTemp = sceKernelGetCpuTemperature();
var socTemp = sceKernelGetSocSensorTemperature(0);
sceKernelSendNotificationRequest('CPU temp: ${cpuTemp} °C\nSoC temp: ${socTemp} °C');
```
- [sceKernelGetCpuTemperature](https://github.com/barisyild/airpsx/blob/599c7a67aa163cc467cc725b4397af40f91b338d/src/cpp/lib/LibKernel.hx#L18)
- [sceKernelGetSocSensorTemperature](https://github.com/barisyild/airpsx/blob/599c7a67aa163cc467cc725b4397af40f91b338d/src/cpp/lib/LibKernel.hx#L58)
- [sceKernelSendNotificationRequest](https://github.com/barisyild/airpsx/blob/599c7a67aa163cc467cc725b4397af40f91b338d/src/cpp/lib/LibKernel.hx#L32)

### sceRandomGetRandomNumber
```haxe
var array = [0,0,0,0,0,0];
sceRandomGetRandomNumber(array);
return array; // [252,79,72,37,82,252]
```
- [sceRandomGetRandomNumber](https://github.com/barisyild/airpsx/blob/599c7a67aa163cc467cc725b4397af40f91b338d/src/cpp/lib/LibSceRandom.hx#L7)

### SQLite
```haxe
import hx.well.facades.DBStatic;

var db = DBStatic.connection("app");
var resultSet = db.query('SELECT titleName FROM tbl_contentinfo WHERE titleId = ?', ["PPSA01325"]);
var result = resultSet.next();
result.titleName; // ASTRO's PLAYROOM
```