## binhex

> `/usr/bin/binhex`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__TEXT.__unwind_info`
- `__DATA.__data`

```diff

-165.2.1.0.0
-  __TEXT.__text: 0x3b68
+165.2.1.101.0
+  __TEXT.__text: 0x3bbc
   __TEXT.__auth_stubs: 0x350
   __TEXT.__const: 0x358
   __TEXT.__cstring: 0x10a8
Functions:
~ sub_1000006b0 : 9412 -> 9472
~ sub_100003860 -> sub_10000389c : 672 -> 696
CStrings:
+ "23:27:50"
+ "Dec 12 2026"
- "19:01:59"
- "Nov 20 2026"
```
