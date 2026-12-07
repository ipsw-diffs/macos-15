## libresolv.9.dylib

> `/usr/lib/libresolv.9.dylib`

```diff

 91.0.0.700.1
-  __TEXT.__text: 0x18798
+  __TEXT.__text: 0x187cc
   __TEXT.__auth_stubs: 0x820
   __TEXT.__const: 0x40b
-  __TEXT.__cstring: 0x21c7
+  __TEXT.__cstring: 0x21fd
   __TEXT.__unwind_info: 0x340
   __DATA_CONST.__got: 0x38
   __DATA_CONST.__const: 0xac8

   __DATA.__bss: 0x9d0
   __DATA.__common: 0x500
   - /usr/lib/libSystem.B.dylib
-  Functions: 239
+  Functions: 240
   Symbols:   418
-  CStrings:  602
+  CStrings:  605
 
Functions:
~ _res_build : 1616 -> 1624
CStrings:
+ "consumed < sizeof(res->defdname)"
+ "res_build"
+ "res_init.c"
```
