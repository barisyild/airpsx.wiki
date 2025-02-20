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

### Temperature Notification
```haxe
var cpuTemp = sceKernelGetCpuTemperature();
var socTemp = sceKernelGetSocSensorTemperature(0);
sceKernelSendNotificationRequest('CPU temp: ${cpuTemp} °C\nSoC temp: ${socTemp} °C');
```