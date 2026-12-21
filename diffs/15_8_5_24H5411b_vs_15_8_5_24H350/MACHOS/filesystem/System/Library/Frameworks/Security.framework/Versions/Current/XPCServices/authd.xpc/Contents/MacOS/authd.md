## authd

> `/System/Library/Frameworks/Security.framework/Versions/Current/XPCServices/authd.xpc/Contents/MacOS/authd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__objc_classrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-61439.140.12.710.3
-  __TEXT.__text: 0x2c028
-  __TEXT.__auth_stubs: 0x14a0
+61439.140.12.709.2
+  __TEXT.__text: 0x2c01c
+  __TEXT.__auth_stubs: 0x1460
   __TEXT.__objc_stubs: 0xaa0
   __TEXT.__objc_methlist: 0x2f4
   __TEXT.__const: 0xb20
   __TEXT.__dlopen_cstrs: 0x299
-  __TEXT.__cstring: 0x32fc
+  __TEXT.__cstring: 0x32cd
   __TEXT.__gcc_except_tab: 0xa28
   __TEXT.__oslogstring: 0x4f6d
   __TEXT.__objc_classname: 0x40
   __TEXT.__objc_methname: 0xbe8
   __TEXT.__objc_methtype: 0x4fe
-  __TEXT.__unwind_info: 0x6c8
-  __DATA_CONST.__auth_got: 0xa60
-  __DATA_CONST.__got: 0x1b0
+  __TEXT.__unwind_info: 0x6c0
+  __DATA_CONST.__auth_got: 0xa40
+  __DATA_CONST.__got: 0x1b8
   __DATA_CONST.__auth_ptr: 0x28
-  __DATA_CONST.__const: 0x2870
-  __DATA_CONST.__cfstring: 0x1240
+  __DATA_CONST.__const: 0x27d8
+  __DATA_CONST.__cfstring: 0x1160
   __DATA_CONST.__objc_classlist: 0x8
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 550
-  Symbols:   402
-  CStrings:  1148
+  Functions: 546
+  Symbols:   399
+  CStrings:  1146
 
Symbols:
+ _CFDictionaryCreateCopy
+ _kSecCodeInfoEntitlementsDict
- _CFArrayCreate
- _CFStringHasPrefix
- _SecTaskCopyValuesForEntitlements
- _SecTaskCreateWithAuditToken
- _SecTaskEntitlementsValidated
CStrings:
- "com.apple.authorization.air"
- "com.apple.private."
```
