## parldyn5.34

> `/usr/bin/parldyn5.34`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 105.0.0.0.0
-  __TEXT.__text: 0x2a68
+  __TEXT.__text: 0x2c08
   __TEXT.__auth_stubs: 0x380
   __TEXT.__const: 0x30
   __TEXT.__cstring: 0x3d24
Functions:
~ sub_10000093c : 452 -> 496
~ _par_init_env : 336 -> 380
~ sub_100000d78 -> sub_100000dd0 : 112 -> 156
~ _par_env_clean : 100 -> 144
~ _par_setup_libpath : 204 -> 272
~ sub_100001570 -> sub_100001664 : 128 -> 172
~ sub_100001688 -> sub_1000017a8 : 316 -> 356
~ _XS_Internals_PAR_BOOT : 792 -> 836
~ _main : 480 -> 524
```
