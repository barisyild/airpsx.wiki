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