## mdsync

> `/System/Library/Frameworks/CoreServices.framework/Versions/Current/Frameworks/Metadata.framework/Versions/Current/Support/mdsync`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__dof_MetadataI`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2333.57.1.14.0
-  __TEXT.__text: 0x55728
-  __TEXT.__auth_stubs: 0x2cf0
-  __TEXT.__objc_stubs: 0x24e0
+  __TEXT.__text: 0x55d30
+  __TEXT.__auth_stubs: 0x2ce0
+  __TEXT.__objc_stubs: 0x2500
   __TEXT.__init_offsets: 0x4
   __TEXT.__objc_methlist: 0xa44
-  __TEXT.__const: 0x20e8
-  __TEXT.__gcc_except_tab: 0x7f8
-  __TEXT.__cstring: 0x9f59
-  __TEXT.__objc_methname: 0x25fd
-  __TEXT.__oslogstring: 0x2c59
+  __TEXT.__const: 0x20f8
+  __TEXT.__gcc_except_tab: 0x80c
+  __TEXT.__cstring: 0x9fb0
+  __TEXT.__objc_methname: 0x2668
+  __TEXT.__oslogstring: 0x2cec
   __TEXT.__objc_classname: 0x1ef
-  __TEXT.__objc_methtype: 0xba8
+  __TEXT.__objc_methtype: 0xbb7
   __TEXT.__ustring: 0x86
   __TEXT.__dof_MetadataI: 0x1e9
-  __TEXT.__unwind_info: 0xec0
-  __DATA_CONST.__auth_got: 0x1688
+  __TEXT.__unwind_info: 0xec8
+  __DATA_CONST.__auth_got: 0x1680
   __DATA_CONST.__got: 0x570
   __DATA_CONST.__auth_ptr: 0xd0
-  __DATA_CONST.__const: 0x5508
+  __DATA_CONST.__const: 0x5548
   __DATA_CONST.__cfstring: 0x4780
   __DATA_CONST.__objc_classlist: 0xb8
   __DATA_CONST.__objc_catlist: 0x10

   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA_CONST.__objc_intobj: 0x18
   __DATA.__objc_const: 0x22d8
-  __DATA.__objc_selrefs: 0xb10
+  __DATA.__objc_selrefs: 0xb18
   __DATA.__objc_ivar: 0x1ec
   __DATA.__objc_data: 0x730
   __DATA.__data: 0x2ca8

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libxml2.2.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1701
-  Symbols:   908
-  CStrings:  2726
+  Functions: 1706
+  Symbols:   907
+  CStrings:  2733
 
Symbols:
- _listxattr
CStrings:
+ "-[MDSFileProcessor importMetadataFromFileAtURLInternal:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:importInodeIdentity:outIdentityChanged:]"
+ "@160@0:8@16@24@32@40@48@56Q64i72{?=QQSSSSSS}76Q104^{task_absolutetime_info=QQQQ}112@120@128{?=QiB}136^B152"
+ "INODE_DEV"
+ "INODE_INO"
+ "INODE_VALID"
+ "IdentityChanged"
+ "_URLByInsertingResolveFlags:"
+ "import identity changed mid-read (dev:%d ino:%llu); discarding"
+ "import object identity differs from vetted (dev:%d ino:%llu vs %d/%llu); discarding"
+ "importMetadataFromFileAtURL:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:importInodeIdentity:outIdentityChanged:"
+ "importMetadataFromFileAtURLInternal:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:importInodeIdentity:outIdentityChanged:"
- "-[MDSFileProcessor importMetadataFromFileAtURLInternal:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:]"
- "@136@0:8@16@24@32@40@48@56Q64i72{?=QQSSSSSS}76Q104^{task_absolutetime_info=QQQQ}112@120@128"
- "importMetadataFromFileAtURL:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:"
- "importMetadataFromFileAtURLInternal:altURL:utiType:withImporter:bundleWrapperURL:bundleWrapperImporter:flags:supportValue:filter:diagnostic:performance:pluginUUIDVersionString:dictFSOnlyAttributes:"
```
