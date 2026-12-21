## backupd-helper

> `/System/Library/CoreServices/TimeMachine/backupd-helper`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2436.2.3.0.0
-  __TEXT.__text: 0xd87c
-  __TEXT.__auth_stubs: 0x760
-  __TEXT.__objc_stubs: 0x2180
-  __TEXT.__objc_methlist: 0x524
+2436.2.2.0.0
+  __TEXT.__text: 0xd3dc
+  __TEXT.__auth_stubs: 0x700
+  __TEXT.__objc_stubs: 0x2100
+  __TEXT.__objc_methlist: 0x50c
   __TEXT.__const: 0x72
   __TEXT.__gcc_except_tab: 0xe8
-  __TEXT.__cstring: 0x2881
+  __TEXT.__cstring: 0x278d
   __TEXT.__objc_classname: 0xde
-  __TEXT.__objc_methname: 0x1f68
-  __TEXT.__objc_methtype: 0x28f
-  __TEXT.__unwind_info: 0x290
-  __DATA_CONST.__auth_got: 0x3c0
+  __TEXT.__objc_methname: 0x1f14
+  __TEXT.__objc_methtype: 0x283
+  __TEXT.__unwind_info: 0x288
+  __DATA_CONST.__auth_got: 0x390
   __DATA_CONST.__got: 0x208
   __DATA_CONST.__auth_ptr: 0x8
   __DATA_CONST.__const: 0x718
-  __DATA_CONST.__cfstring: 0x1880
+  __DATA_CONST.__cfstring: 0x17a0
   __DATA_CONST.__objc_classlist: 0x28
   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0x20

   __DATA_CONST.__objc_arrayobj: 0x30
   __DATA_CONST.__objc_dictobj: 0x28
   __DATA.__objc_const: 0x680
-  __DATA.__objc_selrefs: 0x958
+  __DATA.__objc_selrefs: 0x938
   __DATA.__objc_ivar: 0x24
   __DATA.__objc_data: 0x190
   __DATA.__data: 0x208

   - /usr/lib/swift/libswiftsimd.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 168
-  Symbols:   224
-  CStrings:  628
+  Functions: 166
+  Symbols:   218
+  CStrings:  616
 
Symbols:
- _close
- _fstat
- _open
- _openat
- _strchr
- _unlinkat
CStrings:
+ "fileExistsAtPath:isDirectory:"
- "."
- ".."
- "/"
- "Existing mount discovered at local snapshot directory %@, not cleaning it up!"
- "Unable to open %@ for cleanup, error: %d"
- "Unable to stat %@ for cleanup, error: %d"
- "Unexpected ownership (uid: %d, gid: %d, mode: %o) on %@, not cleaning it up!"
- "_basePathIsSafeForCleanup"
- "_openBasePathForCleanup:"
- "i24@0:8^i16"
- "isEqualToArray:"
- "subarrayWithRange:"
- "tm_volumeStoreDirectoryName"
```
