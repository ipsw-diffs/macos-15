## ipp

> `/System/Library/Templates/Data/usr/libexec/cups/backend/ipp`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

-513.9.8.0.0
-  __TEXT.__text: 0x8b60
+513.9.9.0.0
+  __TEXT.__text: 0x8b58
   __TEXT.__auth_stubs: 0xb70
   __TEXT.__const: 0x344
-  __TEXT.__cstring: 0x2da3
+  __TEXT.__cstring: 0x2daa
   __TEXT.__unwind_info: 0xb0
   __DATA_CONST.__auth_got: 0x5b8
   __DATA_CONST.__got: 0x48

   - /usr/lib/libcups.2.dylib
   Functions: 28
   Symbols:   194
-  CStrings:  498
+  CStrings:  499
 
Functions:
~ sub_100007c7c : 3604 -> 3596
CStrings:
+ "%s%d"
+ "%s-1"
- "-1"
```
