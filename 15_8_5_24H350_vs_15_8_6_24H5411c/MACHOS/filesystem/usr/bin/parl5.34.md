## parl5.34

> `/usr/bin/parl5.34`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`

```diff

 105.0.0.0.0
-  __TEXT.__text: 0x2790
+  __TEXT.__text: 0x2904
   __TEXT.__auth_stubs: 0x260
   __TEXT.__cstring: 0x2c2
   __TEXT.__const: 0x20

   __DATA_CONST.__got: 0x18
   __DATA_CONST.__auth_ptr: 0x8
   __DATA_CONST.__const: 0x60
-  __DATA.__data: 0x615573
+  __DATA.__data: 0x621885
   __DATA.__bss: 0x8001
   - /usr/lib/libSystem.B.dylib
   Functions: 21
Functions:
~ sub_1000008a0 : 452 -> 496
~ _par_init_env : 336 -> 380
~ sub_100000ce8 -> sub_100000d40 : 112 -> 156
~ _par_env_clean : 100 -> 144
~ _par_setup_libpath : 204 -> 272
~ sub_1000014e0 -> sub_1000015d4 : 128 -> 172
~ sub_1000015f8 -> sub_100001718 : 316 -> 356
~ sub_1000018cc -> sub_100001a14 : 400 -> 444
```
