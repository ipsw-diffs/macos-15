## DoNotDisturbServer

> `/System/Library/PrivateFrameworks/DoNotDisturbServer.framework/Versions/A/DoNotDisturbServer`

```diff

 433.7.1.102.0
-  __TEXT.__text: 0xccc20
+  __TEXT.__text: 0xcd174
   __TEXT.__auth_stubs: 0x1100
-  __TEXT.__objc_methlist: 0xa568
+  __TEXT.__objc_methlist: 0xa578
   __TEXT.__const: 0x500
-  __TEXT.__cstring: 0x8504
-  __TEXT.__oslogstring: 0xfc50
-  __TEXT.__gcc_except_tab: 0xdc8
+  __TEXT.__cstring: 0x8594
+  __TEXT.__oslogstring: 0xfd30
+  __TEXT.__gcc_except_tab: 0xddc
   __TEXT.__constg_swiftt: 0x14c
   __TEXT.__swift5_typeref: 0x150
   __TEXT.__swift5_reflstr: 0xa6

   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift_as_entry: 0x2c
   __TEXT.__swift_as_ret: 0x2c
-  __TEXT.__unwind_info: 0x26b8
+  __TEXT.__unwind_info: 0x26d0
   __TEXT.__eh_frame: 0x540
   __TEXT.__objc_classname: 0x2866
-  __TEXT.__objc_methname: 0x18dd8
-  __TEXT.__objc_methtype: 0x73b9
-  __TEXT.__objc_stubs: 0xfc20
+  __TEXT.__objc_methname: 0x18e28
+  __TEXT.__objc_methtype: 0x73c7
+  __TEXT.__objc_stubs: 0xfcc0
   __DATA_CONST.__got: 0xda0
   __DATA_CONST.__const: 0xa08
   __DATA_CONST.__objc_classlist: 0x5e8
   __DATA_CONST.__objc_catlist: 0x138
   __DATA_CONST.__objc_protolist: 0x3c8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4988
+  __DATA_CONST.__objc_selrefs: 0x49b0
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x3d0
   __DATA_CONST.__objc_arraydata: 0x330
   __AUTH_CONST.__auth_got: 0x890
   __AUTH_CONST.__const: 0x2d50
-  __AUTH_CONST.__cfstring: 0x7020
+  __AUTH_CONST.__cfstring: 0x70c0
   __AUTH_CONST.__objc_const: 0x24e28
   __AUTH_CONST.__objc_intobj: 0x2d0
   __AUTH_CONST.__objc_dictobj: 0x488

   - /usr/lib/swift/libswiftsimd.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 3718
-  Symbols:   8880
-  CStrings:  6156
+  Functions: 3720
+  Symbols:   8887
+  CStrings:  6166
 
Symbols:
+ -[IDSDevice(DNDServer) _dnds_logWithType:message:]
+ _DNDSLoggableDeviceIdentifier
+ _objc_msgSend$_dnds_logWithType:message:
+ _objc_msgSend$canSend
+ _objc_msgSend$isCloudConnected
+ _objc_msgSend$modelIdentifier
+ _objc_msgSend$serviceName
Functions:
~ -[DNDSModernAssertionSyncManager syncService:didReceiveMessage:withVersionNumber:messageType:fromDeviceIdentifier:] : 416 -> 476
+ _DNDSLoggableDeviceIdentifier
+ -[IDSDevice(DNDServer) _dnds_logWithType:message:]
~ -[DNDSPairedDeviceStateMonitor _queue_updateCloudDevices] : 1464 -> 1416
~ -[DNDSPairedDeviceStateMonitor service:nearbyDevicesChanged:] : 240 -> 444
~ -[DNDSPairedDeviceStateMonitor service:devicesChanged:] : 268 -> 472
~ -[DNDSIDSSyncService service:account:incomingMessage:fromID:context:] : 964 -> 1116
~ ___55-[DNDSRemoteServiceProvider handleMeDeviceStateUpdate:]_block_invoke : 404 -> 408
~ ___112-[DNDSIDSSyncEngine syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:]_block_invoke.cold.2 : 144 -> 212
~ -[DNDSModernAssertionSyncManager syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:].cold.2 : 132 -> 200
~ -[DNDSModernAssertionSyncManager _queue_handleMessage:withVersionNumber:fromDeviceIdentifier:].cold.3 : 112 -> 176
CStrings:
+ "%{public}@: deviceIdentifier=%{public}@, model=%{public}@, build=%{public}@, isLocallyPaired=%{BOOL}d, isActive=%{BOOL}d, isConnected=%{BOOL}d, isNearby=%{BOOL}d, isCloudConnected=%{BOOL}d, device=%{private}@"
+ "<unresolved IDS sender>"
+ "Cloud devices changed; monitor=%{public}@, previousDevices=%{private}@, devices=%{private}@"
+ "Current DND sync status: cloud devices=%{private}@, settings=%{public}@"
+ "Delivering 'Me Device' state update: pid=%d, meDeviceStatus=%{public}@, meDeviceName=%{private}@, connection=%{public}@"
+ "Device class was invalid, deviceType=%ld"
+ "Device protocol version was invalid"
+ "Devices changed"
+ "Devices changed, count=%lu"
+ "Did receive updated 'Me Device' state, will handle; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "Nearby devices changed"
+ "Nearby devices changed, count=%lu"
+ "Paired devices updated; monitor=%{public}@, previousDevice=%{private}@, device=%{private}@"
+ "Received message from sync service; syncService=%p, message=%{private}@, versionNumber=%lu, deviceIdentifier=%{public}@"
+ "Received sync data: service=%{public}@, account=%{private}@, accountServiceName=%{public}@, accountIsActive=%{BOOL}d, accountCanSend=%{BOOL}d, identifier=%{public}@, message=%{private}@, fromID=%{private}@, deviceIdentifier=%{public}@, context=%{private}@"
+ "Rejecting incoming message as it is not from the active device: deviceIdentifier=%{public}@, pairedDevice=%{private}@"
+ "Send sync data: identifier=%{public}@; Destinations: %{private}@"
+ "_dnds_logWithType:message:"
+ "canSend"
+ "findmylocate: current 'Me Device' state determined; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "findmylocate: current 'Me Device' state loaded from store; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "isCloudConnected"
+ "modelIdentifier"
+ "notifying listeners of a change to 'Me Device' state; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "serviceName"
+ "v28@0:8C16@20"
- "Cloud devices changed; monitor=%{public}@, previousDevices=%{public}@, devices=%{public}@"
- "Current DND sync status: cloud devices=%{public}@, settings=%{public}@"
- "Delivering 'Me Device' state update: pid=%d, meDeviceStatus=%{public}@, meDeviceName=%{public}@, connection=%{public}@"
- "Device class was invalid: device=%{public}@"
- "Device protocol version was invalid: device=%{public}@"
- "Devices changed, devices=%{public}@"
- "Did receive updated 'Me Device' state, will handle; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "Nearby devices changed, devices=%{public}@"
- "Paired devices updated; monitor=%{public}@, previousDevice=%{public}@, device=%{public}@"
- "Received message from sync service; syncService=%p, message=%{public}@, versionNumber=%lu, deviceIdentifier=%{public}@"
- "Received sync data: service=%{public}@, account=%{public}@, identifier=%{public}@, message=%{public}@, deviceIdentifier=%@, context=%{public}@"
- "Rejecting incoming message as it is not from the active device: deviceIdentifier=%{public}@, pairedDevice=%{public}@"
- "Send sync data: identifier=%{public}@; Destinations: %@"
- "findmylocate: current 'Me Device' state determined; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "findmylocate: current 'Me Device' state loaded from store; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "notifying listeners of a change to 'Me Device' state; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
```
