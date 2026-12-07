## replayd

> `/usr/libexec/replayd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__cstring`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

 630.4.105.4.0
-  __TEXT.__text: 0xb2cd8
+  __TEXT.__text: 0xb2d94
   __TEXT.__auth_stubs: 0x1980
-  __TEXT.__objc_stubs: 0xc740
+  __TEXT.__objc_stubs: 0xc760
   __TEXT.__objc_methlist: 0x5f0c
   __TEXT.__const: 0x460
   __TEXT.__oslogstring: 0xff8d
Functions:
~ sub_10001f888 : 800 -> 932
~ sub_10007cc54 -> sub_10007ccd8 : 848 -> 904
```
