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