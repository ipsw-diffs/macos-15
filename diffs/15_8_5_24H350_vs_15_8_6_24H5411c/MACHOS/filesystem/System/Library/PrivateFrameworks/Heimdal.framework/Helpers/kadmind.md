## kadmind

> `/System/Library/PrivateFrameworks/Heimdal.framework/Helpers/kadmind`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__got`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-693.140.2.704.1
-  __TEXT.__text: 0x41978
-  __TEXT.__auth_stubs: 0x1570
+693.140.2.705.5
+  __TEXT.__text: 0x41f0c
+  __TEXT.__auth_stubs: 0x1580
   __TEXT.__const: 0xb6
   __TEXT.__cstring: 0x2f95
-  __TEXT.__unwind_info: 0x2b0
-  __DATA_CONST.__auth_got: 0xab8
+  __TEXT.__unwind_info: 0x2b8
+  __DATA_CONST.__auth_got: 0xac0
   __DATA_CONST.__got: 0x88
   __DATA_CONST.__const: 0x2f8
   __DATA_CONST.__cfstring: 0x300

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libedit.3.dylib
   - /usr/lib/libheimdal-asn1.dylib
-  Functions: 501
-  Symbols:   1045
+  Functions: 503
+  Symbols:   1048
   CStrings:  554
 
Symbols:
+ _check_delegation_target
+ _check_tl_data
+ _krb5_parse_name_flags
```
