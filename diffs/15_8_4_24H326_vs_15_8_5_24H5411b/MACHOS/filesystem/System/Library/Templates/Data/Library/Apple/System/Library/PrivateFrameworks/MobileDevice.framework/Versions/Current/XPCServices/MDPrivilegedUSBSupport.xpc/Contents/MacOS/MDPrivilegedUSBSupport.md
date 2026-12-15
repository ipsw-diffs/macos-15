## MDPrivilegedUSBSupport

> `/System/Library/Templates/Data/Library/Apple/System/Library/PrivateFrameworks/MobileDevice.framework/Versions/Current/XPCServices/MDPrivilegedUSBSupport.xpc/Contents/MacOS/MDPrivilegedUSBSupport`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__got`
- `__DATA_CONST.__const`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_classrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1784.140.4.0.0
-  __TEXT.__text: 0x2bf8
-  __TEXT.__auth_stubs: 0x390
+1784.140.4.700.1
+  __TEXT.__text: 0x2fa0
+  __TEXT.__auth_stubs: 0x3d0
   __TEXT.__objc_stubs: 0x300
   __TEXT.__objc_methlist: 0x39c
-  __TEXT.__const: 0x298
+  __TEXT.__const: 0x2a0
   __TEXT.__objc_classname: 0xb2
   __TEXT.__objc_methname: 0x662
   __TEXT.__objc_methtype: 0x3e3
-  __TEXT.__cstring: 0x5bd
-  __TEXT.__oslogstring: 0x2c0
+  __TEXT.__cstring: 0x6d3
+  __TEXT.__oslogstring: 0x358
   __TEXT.__unwind_info: 0x138
   __TEXT.__eh_frame: 0x168
-  __DATA_CONST.__auth_got: 0x1d0
+  __DATA_CONST.__auth_got: 0x1f0
   __DATA_CONST.__got: 0x30
   __DATA_CONST.__auth_ptr: 0x8
   __DATA_CONST.__const: 0x130
-  __DATA_CONST.__cfstring: 0x2a0
+  __DATA_CONST.__cfstring: 0x320
   __DATA_CONST.__objc_classlist: 0x20
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8

   - /System/Library/Frameworks/IOKit.framework/Versions/A/IOKit
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 62
-  Symbols:   106
-  CStrings:  195
+  Functions: 65
+  Symbols:   112
+  CStrings:  205
 
Symbols:
+ _CFGetTypeID
+ _CFNumberGetTypeID
+ _CFNumberGetValue
+ _IOObjectConformsTo
+ __isUSBDeviceService
+ __isUSBInterfaceService
CStrings:
+ "IOUSBDevice"
+ "IOUSBHostDevice"
+ "IOUSBHostInterface"
+ "IOUSBInterface"
+ "idProduct"
+ "idVendor"
+ "refusing to initialize AMRLocalUSBDevice: service %u is not a USB device"
+ "refusing to initialize AMRLocalUSBInterface: service %u is not a USB interface"
+ "registry entry %llu has no valid vendor and product ID, unable to create AMRUSBDevice"
+ "registry entry %llu is a device this service does not handle (%#x:%#x), unable to create AMRUSBDevice"
+ "registry entry %llu not found, unable to create AMRUSBDevice"
- "service %d not found, unable to create AMRUSBDevice"
```
