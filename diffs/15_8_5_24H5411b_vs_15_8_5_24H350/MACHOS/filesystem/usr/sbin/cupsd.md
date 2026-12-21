## cupsd

> `/usr/sbin/cupsd`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`

```diff

-513.9.9.0.0
-  __TEXT.__text: 0x4229c
+513.9.8.0.0
+  __TEXT.__text: 0x42204
   __TEXT.__auth_stubs: 0x1f00
-  __TEXT.__cstring: 0x119b5
+  __TEXT.__cstring: 0x1199a
   __TEXT.__const: 0x320
   __TEXT.__unwind_info: 0x560
   __TEXT.__eh_frame: 0x40

   - /usr/lib/libz.1.dylib
   Functions: 403
   Symbols:   529
-  CStrings:  2723
+  CStrings:  2722
 
Functions:
~ sub_10001c05c : 2396 -> 2348
~ sub_10003c444 -> sub_10003c414 : 120 -> 116
~ sub_10003c4bc -> sub_10003c488 : 1144 -> 1044
CStrings:
- "Status line truncated: %s."
```
