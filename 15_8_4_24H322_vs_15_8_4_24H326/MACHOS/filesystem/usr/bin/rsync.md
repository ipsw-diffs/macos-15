## rsync

> `/usr/bin/rsync`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 146.140.15.702.1
-  __TEXT.__text: 0x4927c
+  __TEXT.__text: 0x498f8
   __TEXT.__auth_stubs: 0xcb0
   __TEXT.__const: 0x57d8
-  __TEXT.__cstring: 0x78c3
-  __TEXT.__oslogstring: 0x2df5
+  __TEXT.__cstring: 0x793b
+  __TEXT.__oslogstring: 0x2e6d
   __TEXT.__unwind_info: 0x5f8
   __TEXT.__eh_frame: 0x48
   __DATA_CONST.__auth_got: 0x658

   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libsbuf.dylib
   - /usr/lib/libutil.dylib
-  Functions: 1156
+  Functions: 1161
   Symbols:   227
-  CStrings:  1510
+  CStrings:  1514
 
CStrings:
+ "%s: parent %s is missing or not a directory"
+ "%s: parent %s is not a directory"
+ "%s: path too long"
+ "flist_recv_check_parents"
```
