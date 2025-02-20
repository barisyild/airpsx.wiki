### Hello World
```haxe
sceKernelSendNotificationRequest("Hello World");
```

### Kernel Boot Time
```haxe
import haxe.io.BytesInput;

var bytes = sysctlbyname("kern.boottime");
var bytesInput = new BytesInput(bytes);
Date.fromTime(bytesInput.readInt32() * 1000);
```
- [haxe.io.BytesInput](https://api.haxe.org/haxe/io/BytesInput.html)
- [Date.fromTime](https://api.haxe.org/Date.html#fromTime)
- [haxe.io.Input.readInt32](https://api.haxe.org/haxe/io/Input.html#readInt32)

### Temperature Notification
```haxe
var cpuTemp = sceKernelGetCpuTemperature();
var socTemp = sceKernelGetSocSensorTemperature(0);
sceKernelSendNotificationRequest('CPU temp: ${cpuTemp} °C\nSoC temp: ${socTemp} °C');
```

### sceRandomGetRandomNumber
```haxe
var array = [0,0,0,0,0,0];
sceRandomGetRandomNumber(array);
return array;
```