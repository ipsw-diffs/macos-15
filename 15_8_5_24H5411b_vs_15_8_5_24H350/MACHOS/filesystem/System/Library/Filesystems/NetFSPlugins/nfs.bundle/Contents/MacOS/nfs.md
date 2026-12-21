## nfs

> `/System/Library/Filesystems/NetFSPlugins/nfs.bundle/Contents/MacOS/nfs`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__cfstring`
- `__DATA.__data`

```diff

-327.140.2.703.3
-  __TEXT.__text: 0x1400
+327.140.2.702.4
+  __TEXT.__text: 0x13c4
   __TEXT.__auth_stubs: 0x360
-  __TEXT.__cstring: 0x220
+  __TEXT.__cstring: 0x1df
   __TEXT.__unwind_info: 0x88
   __DATA_CONST.__auth_got: 0x1b0
   __DATA_CONST.__got: 0x30

   - /usr/lib/libSystem.B.dylib
   Functions: 12
   Symbols:   67
-  CStrings:  46
+  CStrings:  45
 
Functions:
~ sub_ca4 : 2628 -> 2568
CStrings:
- "NFS_Create_MountOption_From_URL: ignoring empty URL mount option"
```
