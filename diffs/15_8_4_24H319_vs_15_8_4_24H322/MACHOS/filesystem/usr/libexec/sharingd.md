## sharingd

> `/usr/libexec/sharingd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_classname`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_doubleobj`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2060.80.31.1.14
-  __TEXT.__text: 0x63e7dc
+2060.80.31.1.18
+  __TEXT.__text: 0x63eb10
   __TEXT.__auth_stubs: 0x89f0
-  __TEXT.__objc_stubs: 0x27200
-  __TEXT.__objc_methlist: 0x1a3a4
-  __TEXT.__cstring: 0x36008
-  __TEXT.__objc_methname: 0x38b9f
+  __TEXT.__objc_stubs: 0x27240
+  __TEXT.__objc_methlist: 0x1a41c
+  __TEXT.__cstring: 0x35fc8
+  __TEXT.__objc_methname: 0x38d1b
   __TEXT.__objc_classname: 0x25f7
-  __TEXT.__objc_methtype: 0x83e1
+  __TEXT.__objc_methtype: 0x83f2
   __TEXT.__const: 0x14f71
-  __TEXT.__oslogstring: 0x2e039
+  __TEXT.__oslogstring: 0x2e079
   __TEXT.__gcc_except_tab: 0x2cec
   __TEXT.__ustring: 0x50
   __TEXT.__dlopen_cstrs: 0xb0

   __TEXT.__swift5_capture: 0x3118
   __TEXT.__swift5_mpenum: 0x14
   __TEXT.__unwind_info: 0x10ef0
-  __TEXT.__eh_frame: 0x207f8
+  __TEXT.__eh_frame: 0x20800
   __DATA_CONST.__auth_got: 0x4508
-  __DATA_CONST.__got: 0x2a78
-  __DATA_CONST.__auth_ptr: 0x1848
+  __DATA_CONST.__got: 0x2a80
+  __DATA_CONST.__auth_ptr: 0x19b8
   __DATA_CONST.__const: 0x17798
-  __DATA_CONST.__cfstring: 0x14280
+  __DATA_CONST.__cfstring: 0x14260
   __DATA_CONST.__objc_classlist: 0xd18
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0x530

   __DATA_CONST.__objc_arrayobj: 0x318
   __DATA_CONST.__objc_dictobj: 0x15b8
   __DATA_CONST.__objc_doubleobj: 0x20
-  __DATA.__objc_const: 0x32c28
-  __DATA.__objc_selrefs: 0xd6f8
-  __DATA.__objc_ivar: 0x2488
+  __DATA.__objc_const: 0x32cd0
+  __DATA.__objc_selrefs: 0xd740
+  __DATA.__objc_ivar: 0x2494
   __DATA.__objc_data: 0x9590
   __DATA.__data: 0x15722
   __DATA.__bss: 0x139ad

   - /System/Library/PrivateFrameworks/AppleKeyStore.framework/Versions/A/AppleKeyStore
   - /System/Library/PrivateFrameworks/AuthKit.framework/Versions/A/AuthKit
   - /System/Library/PrivateFrameworks/AuthKitUI.framework/Versions/A/AuthKitUI
+  - /System/Library/PrivateFrameworks/BaseBoard.framework/Versions/A/BaseBoard
   - /System/Library/PrivateFrameworks/Bom.framework/Versions/A/Bom
   - /System/Library/PrivateFrameworks/CacheDelete.framework/Versions/A/CacheDelete
   - /System/Library/PrivateFrameworks/ClassroomKit.framework/Versions/A/ClassroomKit

   - /usr/lib/swift/libswiftsimd.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 23120
-  Symbols:   3832
-  CStrings:  21687
+  Functions: 23129
+  Symbols:   3833
+  CStrings:  21704
 
Symbols:
+ _OBJC_CLASS_$_BSAuditToken
CStrings:
+ "Removing legacy persisted Stream ID"
+ "Rendezvous name issued too recently to rotate"
+ "Rotated rendezvous name"
+ "T@\"NSString\",&,V_rendezvousName"
+ "Td,V_rendezvousNameIssuedAt"
+ "T{os_unfair_lock_s=I},R,N,V_rendezvousLock"
+ "_rendezvousLock"
+ "_rendezvousName"
+ "_rendezvousNameIssuedAt"
+ "addParticipantsAllowedForURL:share:auditToken:completionHandler:"
+ "currentRendezvousName"
+ "rendezvousLock"
+ "rendezvousName"
+ "rendezvousNameIssuedAt"
+ "rendezvousNameWithReply:"
+ "requestSharedURLForURL:auditToken:completionHandler:"
+ "rotateRendezvousNameIfIdle"
+ "setRendezvousName:"
+ "setRendezvousNameIssuedAt:"
+ "tokenFromNSXPCConnection:"
+ "v24@0:8@?<v@?@\"NSString\">16"
+ "v40@0:8@\"NSString\"16@\"<SFCompanionServiceManagerClient>\"24@?<v@?@\"<SFCompanionServiceManagerProtocol>\"@\"NSString\"@\"NSString\"@\"NSError\">32"
- "Client '%@' lacks device name entitlement"
- "addParticipantsAllowedForURL:share:completionHandler:"
- "com.apple.developer.device-information.user-assigned-device-name"
- "requestSharedURLForURL:completionHandler:"
- "v40@0:8@\"NSString\"16@\"<SFCompanionServiceManagerClient>\"24@?<v@?@\"<SFCompanionServiceManagerProtocol>\"@\"NSString\"@\"NSString\"@\"NSString\"@\"NSError\">32"
```
