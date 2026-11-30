## PowerlogCore

> `/System/Library/PrivateFrameworks/PowerlogCore.framework/Versions/A/PowerlogCore`

```diff

-2423.140.12.0.0
-  __TEXT.__text: 0xd06c4
-  __TEXT.__auth_stubs: 0x14e0
+2423.140.12.700.1
+  __TEXT.__text: 0xd0da8
+  __TEXT.__auth_stubs: 0x1530
   __TEXT.__objc_methlist: 0x7b28
-  __TEXT.__const: 0x560
-  __TEXT.__cstring: 0x104f9
+  __TEXT.__const: 0x570
+  __TEXT.__cstring: 0x104ce
   __TEXT.__gcc_except_tab: 0x2180
-  __TEXT.__oslogstring: 0x6220
-  __TEXT.__unwind_info: 0x2828
+  __TEXT.__oslogstring: 0x64d0
+  __TEXT.__unwind_info: 0x2838
   __TEXT.__objc_classname: 0x7f7
-  __TEXT.__objc_methname: 0x11405
+  __TEXT.__objc_methname: 0x113e7
   __TEXT.__objc_methtype: 0x16c7
-  __TEXT.__objc_stubs: 0xdf60
-  __DATA_CONST.__got: 0x5b8
+  __TEXT.__objc_stubs: 0xdf40
+  __DATA_CONST.__got: 0x5b0
   __DATA_CONST.__const: 0xe38
   __DATA_CONST.__objc_classlist: 0x2f8
   __DATA_CONST.__objc_nlclslist: 0x80
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x50
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4900
+  __DATA_CONST.__objc_selrefs: 0x48f8
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__objc_superrefs: 0x280
   __DATA_CONST.__objc_arraydata: 0xd20
-  __AUTH_CONST.__auth_got: 0xa80
+  __AUTH_CONST.__auth_got: 0xaa8
   __AUTH_CONST.__const: 0x3080
-  __AUTH_CONST.__cfstring: 0xf240
+  __AUTH_CONST.__cfstring: 0xf200
   __AUTH_CONST.__objc_const: 0x86f8
   __AUTH_CONST.__objc_intobj: 0xb28
   __AUTH_CONST.__objc_doubleobj: 0x160

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libsystemstats.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 4038
-  Symbols:   7661
-  CStrings:  6327
+  Functions: 4047
+  Symbols:   7664
+  CStrings:  6334
 
Symbols:
+ _fchown
+ _fstat
+ _geteuid
+ _getpwnam_r
+ _sysconf
- _NSFileOwnerAccountName
- _objc_msgSend$dictionaryWithObjectsAndKeys:
CStrings:
+ "Ignoring requested owner of unexpected class %{public}@"
+ "Not applying requested ownership: fchown failed %{darwin.errno}d"
+ "Not applying requested ownership: fstat failed %{darwin.errno}d"
+ "Not applying requested ownership: open failed %{darwin.errno}d"
+ "Not applying requested ownership: passwd buffer allocation failed"
+ "Not applying requested ownership: unexpected file (mode 0%o links %u uid %u)"
+ "Not applying requested ownership: unknown user (rc %d)"
+ "Refusing submission request: destination path is missing or of unexpected class %{public}@"
+ "Submission file not placed at destination '%{public}@': %{public}@"
+ "Submission file not placed at destination '%{public}@': requested owner not applied"
- "Error moving file %@"
- "Error setting attr %@"
- "dictionaryWithObjectsAndKeys:"
```
