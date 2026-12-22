## syslogd

> `/usr/sbin/syslogd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__const`

```diff

-402.0.0.700.1
-  __TEXT.__text: 0x1297c
+402.0.0.701.1
+  __TEXT.__text: 0x12998
   __TEXT.__auth_stubs: 0xeb0
   __TEXT.__const: 0xd8
   __TEXT.__cstring: 0x33a9
-  __TEXT.__unwind_info: 0x318
+  __TEXT.__unwind_info: 0x310
   __DATA_CONST.__auth_got: 0x758
   __DATA_CONST.__got: 0xc0
   __DATA_CONST.__const: 0xe40
Functions:
~ sub_10000eab0 : 432 -> 452
~ sub_10000ed30 -> sub_10000ed44 : 312 -> 320
```
