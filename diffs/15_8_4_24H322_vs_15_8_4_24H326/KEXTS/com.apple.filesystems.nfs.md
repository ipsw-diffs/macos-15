## com.apple.filesystems.nfs

> `com.apple.filesystems.nfs`

```diff

 327.140.2.702.4
-  __TEXT.__cstring: 0x8d6e
+  __TEXT.__cstring: 0x8dc6
   __TEXT.__const: 0x3dc
-  __TEXT_EXEC.__text: 0x8ca14
+  __TEXT_EXEC.__text: 0x8caac
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xee0
   __DATA.__common: 0xc94

   __DATA_CONST.__kalloc_var: 0x320
   Functions: 948
   Symbols:   1586
-  CStrings:  1053
+  CStrings:  1054
 
Functions:
~ _nfs_vnop_remove : 2116 -> 2268
CStrings:
+ "nfs_vnop_remove: server returned a directory for %.*s [name %s, np 0x%lx, inode %llu] \n"
```
