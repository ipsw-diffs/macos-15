## systemsoundserverd

> `/usr/sbin/systemsoundserverd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_selrefs`

```diff

 1456.727.0.0.0
-  __TEXT.__text: 0x12e50
+  __TEXT.__text: 0x13074
   __TEXT.__auth_stubs: 0x9f0
   __TEXT.__objc_stubs: 0x20
   __TEXT.__const: 0x188
-  __TEXT.__gcc_except_tab: 0x1048
-  __TEXT.__oslogstring: 0x317e
+  __TEXT.__gcc_except_tab: 0x1088
+  __TEXT.__oslogstring: 0x3200
   __TEXT.__cstring: 0xb65
   __TEXT.__objc_methname: 0xe
-  __TEXT.__unwind_info: 0x508
+  __TEXT.__unwind_info: 0x500
   __DATA_CONST.__auth_got: 0x508
   __DATA_CONST.__got: 0x100
   __DATA_CONST.__const: 0x4e8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 174
+  Functions: 175
   Symbols:   201
-  CStrings:  325
+  CStrings:  327
 
CStrings:
+ "%25s:%-5d No built-in token found for actionID %d"
+ "%25s:%-5d Overriding inAudioToken '%s' with built-in token '%s' for actionID %d"
```
