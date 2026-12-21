## ArchiveService

> `/System/Library/PrivateFrameworks/DesktopServicesPriv.framework/Versions/Current/XPCServices/ArchiveService.xpc/Contents/MacOS/ArchiveService`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1732.6.2.3.103
-  __TEXT.__text: 0x1fd54
-  __TEXT.__auth_stubs: 0x12d0
+1732.6.2.3.102
+  __TEXT.__text: 0x1fea8
+  __TEXT.__auth_stubs: 0x12f0
   __TEXT.__objc_stubs: 0x1cc0
   __TEXT.__objc_methlist: 0x7fc
-  __TEXT.__gcc_except_tab: 0x3c70
+  __TEXT.__gcc_except_tab: 0x3c94
   __TEXT.__const: 0x108
   __TEXT.__objc_methname: 0x25ed
-  __TEXT.__cstring: 0xb60
+  __TEXT.__cstring: 0xbca
   __TEXT.__objc_classname: 0x130
   __TEXT.__objc_methtype: 0xe89
-  __TEXT.__oslogstring: 0x137c
+  __TEXT.__oslogstring: 0x13f6
   __TEXT.__unwind_info: 0xd18
-  __DATA_CONST.__auth_got: 0x978
+  __DATA_CONST.__auth_got: 0x988
   __DATA_CONST.__got: 0x388
   __DATA_CONST.__auth_ptr: 0x8
   __DATA_CONST.__const: 0x838
-  __DATA_CONST.__cfstring: 0x980
+  __DATA_CONST.__cfstring: 0x9a0
   __DATA_CONST.__objc_classlist: 0x28
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x40

   - /usr/lib/libfakelink.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 430
-  Symbols:   549
-  CStrings:  680
+  Symbols:   551
+  CStrings:  682
 
Symbols:
+ __qtn_file_init_with_path
+ _listxattr
Functions:
~ sub_10001c6f8 : 452 -> 792
CStrings:
+ "Can't capture the item's quarantine record while archiving: an ACL denies reading its extended attributes"
+ "Refusing to archive %{public}@: its quarantine record can't be captured because an ACL denies reading extended attributes"
```
