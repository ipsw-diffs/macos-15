## mds

> `/System/Library/Frameworks/CoreServices.framework/Versions/Current/Frameworks/Metadata.framework/Versions/Current/Support/mds`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__dof_mds`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2333.57.1.14.0
-  __TEXT.__text: 0x161de4
-  __TEXT.__auth_stubs: 0x3c50
+  __TEXT.__text: 0x1624e0
+  __TEXT.__auth_stubs: 0x3c40
   __TEXT.__objc_stubs: 0xc9a0
   __TEXT.__init_offsets: 0x4
   __TEXT.__objc_methlist: 0x7e34
   __TEXT.__const: 0x5ee0
-  __TEXT.__cstring: 0x18860
+  __TEXT.__cstring: 0x188b6
   __TEXT.__objc_classname: 0xcd1
-  __TEXT.__oslogstring: 0x1159e
+  __TEXT.__oslogstring: 0x115f0
   __TEXT.__gcc_except_tab: 0x1c1c
-  __TEXT.__objc_methname: 0x10ab6
-  __TEXT.__objc_methtype: 0x5a18
+  __TEXT.__objc_methname: 0x10aec
+  __TEXT.__objc_methtype: 0x5a31
   __TEXT.__dof_mds: 0x5735
-  __TEXT.__unwind_info: 0x55b0
-  __DATA_CONST.__auth_got: 0x1e38
+  __TEXT.__unwind_info: 0x55c8
+  __DATA_CONST.__auth_got: 0x1e30
   __DATA_CONST.__got: 0xa20
   __DATA_CONST.__auth_ptr: 0x170
-  __DATA_CONST.__const: 0x18130
-  __DATA_CONST.__cfstring: 0xdde0
+  __DATA_CONST.__const: 0x18170
+  __DATA_CONST.__cfstring: 0xde00
   __DATA_CONST.__objc_classlist: 0x458
   __DATA_CONST.__objc_catlist: 0x38
   __DATA_CONST.__objc_protolist: 0xd8

   __DATA_CONST.__objc_arraydata: 0xa00
   __DATA_CONST.__objc_arrayobj: 0x168
   __DATA_CONST.__objc_dictobj: 0x500
-  __DATA.__objc_const: 0x18f88
+  __DATA.__objc_const: 0x19008
   __DATA.__objc_selrefs: 0x3858
-  __DATA.__objc_ivar: 0x1858
+  __DATA.__objc_ivar: 0x1868
   __DATA.__objc_data: 0x2b70
   __DATA.__data: 0x3b48
   __DATA.__crash_info: 0x40
   __DATA.__common: 0x8cc0
-  __DATA.__bss: 0xb960
+  __DATA.__bss: 0xb970
   - /System/Library/Frameworks/CoreFoundation.framework/Versions/A/CoreFoundation
   - /System/Library/Frameworks/CoreServices.framework/Versions/A/CoreServices
   - /System/Library/Frameworks/CoreSpotlight.framework/Versions/A/CoreSpotlight

   - /usr/lib/libfakelink.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 9302
-  Symbols:   1302
-  CStrings:  8866
+  Functions: 9308
+  Symbols:   1301
+  CStrings:  8877
 
Symbols:
- _listxattr
CStrings:
+ "/IdentityChanged"
+ "INODE_DEV"
+ "INODE_INO"
+ "INODE_VALID"
+ "IdentityChanged"
+ "IdentityChangedCount"
+ "_identityChanged"
+ "_identityChangedCount"
+ "_inodeIdentity"
+ "doCopyImportInfo pid:%d %d path:%s %p plist:%p found:%d sb:%@ dict:%@"
+ "identity-changed import #%d for %@ vetted(dev:%d ino:%llu); made an isDummy no-op"
+ "{?=\"ino\"Q\"dev\"i\"valid\"B}"
- "doCopyImportInfo pid:%d %d path:%@ %p plist:%p found:%d sb:%@ dict:%@"
```
