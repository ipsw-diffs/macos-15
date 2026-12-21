## socket

> `/System/Library/Templates/Data/usr/libexec/cups/backend/socket`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

-513.9.9.0.0
-  __TEXT.__text: 0x345c
+513.9.8.0.0
+  __TEXT.__text: 0x3464
   __TEXT.__auth_stubs: 0x440
   __TEXT.__const: 0x33c
-  __TEXT.__cstring: 0xf9b
+  __TEXT.__cstring: 0xf92
   __TEXT.__unwind_info: 0x70
   __DATA_CONST.__auth_got: 0x220
   __DATA_CONST.__got: 0x10

   - /usr/lib/libcups.2.dylib
   Functions: 10
   Symbols:   73
-  CStrings:  203
+  CStrings:  201
 
Functions:
~ sub_100002580 : 3596 -> 3604
CStrings:
+ "-1"
- "%s%d"
- "%s-1"
- ","
```
