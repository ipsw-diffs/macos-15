## revisiond

> `/System/Library/PrivateFrameworks/GenerationalStorage.framework/Versions/A/Support/revisiond`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 384.140.2.704.2
-  __TEXT.__text: 0x381d8
+  __TEXT.__text: 0x38438
   __TEXT.__auth_stubs: 0xfd0
-  __TEXT.__objc_stubs: 0x3b60
-  __TEXT.__objc_methlist: 0x15bc
+  __TEXT.__objc_stubs: 0x3b80
+  __TEXT.__objc_methlist: 0x15cc
   __TEXT.__const: 0x278
   __TEXT.__gcc_except_tab: 0x6c8
   __TEXT.__cstring: 0x64f5
-  __TEXT.__objc_methname: 0x417f
-  __TEXT.__oslogstring: 0x36fa
+  __TEXT.__objc_methname: 0x41a1
+  __TEXT.__oslogstring: 0x375c
   __TEXT.__objc_classname: 0x1df
   __TEXT.__objc_methtype: 0x15c6
   __TEXT.__unwind_info: 0xa88

   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA_CONST.__objc_dictobj: 0x28
   __DATA.__objc_const: 0x32d0
-  __DATA.__objc_selrefs: 0x11e8
+  __DATA.__objc_selrefs: 0x11f0
   __DATA.__objc_ivar: 0x1f8
   __DATA.__objc_data: 0x550
   __DATA.__data: 0x498

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libprequelite.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 1022
+  Functions: 1023
   Symbols:   352
-  CStrings:  1832
+  CStrings:  1834
 
Functions:
~ sub_1000166d8 : 820 -> 1132
+ sub_100028e74
CStrings:
+ "17:49:25"
+ "Nov 20 2026"
+ "[ERROR] refusing type5 read for fsid %llu fileid %llu: %s is not under a managed generation tree\n"
+ "isPathUnderManagedGenerationTree:"
- "22:17:50"
- "Nov  8 2026"
```
