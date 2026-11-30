## assistantd

> `/System/Library/PrivateFrameworks/AssistantServices.framework/Versions/A/Support/assistantd`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_doubleobj`
- `__DATA_CONST.__objc_floatobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3406.16.1.0.0
-  __TEXT.__text: 0x50556c
-  __TEXT.__auth_stubs: 0x2ea0
-  __TEXT.__objc_stubs: 0x40ac0
-  __TEXT.__objc_methlist: 0x20aec
-  __TEXT.__cstring: 0x489f2
+3406.16.1.2.0
+  __TEXT.__text: 0x505654
+  __TEXT.__auth_stubs: 0x2e80
+  __TEXT.__objc_stubs: 0x40ae0
+  __TEXT.__objc_methlist: 0x20af4
+  __TEXT.__cstring: 0x48a32
   __TEXT.__const: 0xab7d8
   __TEXT.__dlopen_cstrs: 0x612
   __TEXT.__gcc_except_tab: 0x3c94
   __TEXT.__objc_classname: 0x4e57
-  __TEXT.__objc_methname: 0x577ab
+  __TEXT.__objc_methname: 0x577d5
   __TEXT.__objc_methtype: 0xe314
-  __TEXT.__oslogstring: 0x38879
+  __TEXT.__oslogstring: 0x388a8
   __TEXT.__ustring: 0x2b0
-  __TEXT.__unwind_info: 0x9680
+  __TEXT.__unwind_info: 0x9690
   __TEXT.__eh_frame: 0x108
-  __DATA_CONST.__auth_got: 0x1760
+  __DATA_CONST.__auth_got: 0x1750
   __DATA_CONST.__got: 0x3698
   __DATA_CONST.__auth_ptr: 0x20
   __DATA_CONST.__const: 0x24e88

   __DATA_CONST.__objc_doubleobj: 0x20
   __DATA_CONST.__objc_floatobj: 0x30
   __DATA.__objc_const: 0x31670
-  __DATA.__objc_selrefs: 0x132f8
+  __DATA.__objc_selrefs: 0x13300
   __DATA.__objc_ivar: 0x23e8
   __DATA.__objc_data: 0x7f80
   __DATA.__data: 0x5240

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 13595
-  Symbols:   2650
-  CStrings:  24700
+  Functions: 13596
+  Symbols:   2648
+  CStrings:  24702
 
Symbols:
- _AFDictationRequiresRequestValidation
- _AFIsDictationRequestFromAppleClient
CStrings:
+ "%s Pending dictation request validation failed"
+ "-[ADDictationConnection _isDictationStartAuthorizedForConnection:]"
+ "MobileAssistantDaemons-3406.16.1.2"
+ "_isDictationStartAuthorizedForConnection:"
- "1313"
- "MobileAssistantDaemons-3406.16.1"
```
