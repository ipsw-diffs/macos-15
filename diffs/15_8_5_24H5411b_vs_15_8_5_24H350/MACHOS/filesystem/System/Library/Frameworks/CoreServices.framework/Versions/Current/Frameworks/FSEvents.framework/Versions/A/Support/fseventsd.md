## fseventsd

> `/System/Library/Frameworks/CoreServices.framework/Versions/Current/Frameworks/FSEvents.framework/Versions/A/Support/fseventsd`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-1400.100.1.700.1
-  __TEXT.__text: 0x16a74
-  __TEXT.__auth_stubs: 0xcf0
+1400.100.1.0.0
+  __TEXT.__text: 0x169cc
+  __TEXT.__auth_stubs: 0xce0
   __TEXT.__cstring: 0xd0e
   __TEXT.__const: 0x188
-  __TEXT.__oslogstring: 0x2c53
+  __TEXT.__oslogstring: 0x2bf7
   __TEXT.__unwind_info: 0x348
-  __DATA_CONST.__auth_got: 0x678
+  __DATA_CONST.__auth_got: 0x670
   __DATA_CONST.__got: 0x88
   __DATA_CONST.__auth_ptr: 0x10
   __DATA_CONST.__const: 0x2b8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 362
-  Symbols:   228
+  Functions: 361
+  Symbols:   227
   CStrings:  414
 
Symbols:
- _memchr
CStrings:
+ "%s: exclude_path_offsets[%d] > exclude_paths_blobCnt(%d)"
+ "%s: num_paths(%d) > MAX_NUM_PATHS || num_exclude_paths(%d) > MAX_NUM_PATHS*PATH_MAX"
+ "%s: path_offsets[%d] > paths_blobCnt(%d)"
- "%s: invalid exclude_path_offsets or unterminated path in exclude_paths_blob (exclude_paths_blobCnt(%d))"
- "%s: invalid path_offsets or unterminated path in paths_blob (paths_blobCnt(%d))"
- "%s: num_paths(%d) > MAX_NUM_PATHS || num_exclude_paths(%d) > FSEVENTS_MAX_EXCLUSION_PATHS"
```
