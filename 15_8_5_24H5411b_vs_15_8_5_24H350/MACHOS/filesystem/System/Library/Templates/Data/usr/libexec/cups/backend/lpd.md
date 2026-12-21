## lpd

> `/System/Library/Templates/Data/usr/libexec/cups/backend/lpd`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

-513.9.9.0.0
-  __TEXT.__text: 0x4700
+513.9.8.0.0
+  __TEXT.__text: 0x4708
   __TEXT.__auth_stubs: 0x570
-  __TEXT.__cstring: 0x13e2
+  __TEXT.__cstring: 0x13d9
   __TEXT.__const: 0x32c
   __TEXT.__unwind_info: 0x90
   __DATA_CONST.__auth_got: 0x2b8

   - /usr/lib/libcups.2.dylib
   Functions: 15
   Symbols:   93
-  CStrings:  245
+  CStrings:  243
 
Functions:
~ sub_1000037c4 : 3596 -> 3604
CStrings:
+ "-1"
- "%s%d"
- "%s-1"
- ","
```
