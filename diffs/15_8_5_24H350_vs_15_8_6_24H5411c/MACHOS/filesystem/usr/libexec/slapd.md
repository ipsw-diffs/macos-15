## slapd

> `/usr/libexec/slapd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__const`
- `__TEXT.__dof_ldap_rb_s`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-559.0.0.0.0
-  __TEXT.__text: 0x214748
+559.0.0.700.1
+  __TEXT.__text: 0x214718
   __TEXT.__auth_stubs: 0x1ae0
   __TEXT.__init_offsets: 0x4
-  __TEXT.__cstring: 0x528bb
+  __TEXT.__cstring: 0x52899
   __TEXT.__const: 0x2d1f8
   __TEXT.__dof_ldap_rb_s: 0x2ea
   __TEXT.__unwind_info: 0x3560

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libsasl2.2.dylib
-  Functions: 5970
+  Functions: 5969
   Symbols:   492
-  CStrings:  10272
+  CStrings:  10270
 
Functions:
~ sub_10004b184 : 1180 -> 1176
+ sub_10020960c
- sub_10020963c
- sub_1002098e0
CStrings:
+ "559.0.0.700.1"
- "559"
- "csnNormalize21"
- "ptr == &bv.bv_val[bv.bv_len]"
```
