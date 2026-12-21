## tmutil

> `/usr/bin/tmutil`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2436.2.3.0.0
-  __TEXT.__text: 0x2b148
-  __TEXT.__auth_stubs: 0x1250
-  __TEXT.__objc_stubs: 0x34a0
+2436.2.2.0.0
+  __TEXT.__text: 0x2af9c
+  __TEXT.__auth_stubs: 0x11f0
+  __TEXT.__objc_stubs: 0x3460
   __TEXT.__objc_methlist: 0xd14
-  __TEXT.__cstring: 0x3983
-  __TEXT.__objc_methname: 0x3383
+  __TEXT.__cstring: 0x38b3
+  __TEXT.__objc_methname: 0x3365
   __TEXT.__objc_classname: 0x188
   __TEXT.__objc_methtype: 0x3f6
   __TEXT.__const: 0x7f8
-  __TEXT.__gcc_except_tab: 0x388
+  __TEXT.__gcc_except_tab: 0x378
   __TEXT.__constg_swiftt: 0x344
   __TEXT.__swift5_typeref: 0x529
   __TEXT.__swift5_builtin: 0x3c

   __TEXT.__swift5_proto: 0x68
   __TEXT.__swift5_assocty: 0x80
   __TEXT.__swift5_protos: 0x4
-  __TEXT.__unwind_info: 0x8e0
+  __TEXT.__unwind_info: 0x8d0
   __TEXT.__eh_frame: 0xe90
-  __DATA_CONST.__auth_got: 0x938
-  __DATA_CONST.__got: 0x4e0
-  __DATA_CONST.__auth_ptr: 0x230
-  __DATA_CONST.__const: 0x1998
-  __DATA_CONST.__cfstring: 0x11e0
+  __DATA_CONST.__auth_got: 0x908
+  __DATA_CONST.__got: 0x4d8
+  __DATA_CONST.__auth_ptr: 0x248
+  __DATA_CONST.__const: 0x1938
+  __DATA_CONST.__cfstring: 0x11c0
   __DATA_CONST.__objc_classlist: 0x78
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x58

   __DATA_CONST.__objc_arraydata: 0x18
   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA.__objc_const: 0x18c8
-  __DATA.__objc_selrefs: 0xff8
+  __DATA.__objc_selrefs: 0xfe8
   __DATA.__objc_ivar: 0xd4
   __DATA.__objc_data: 0x698
   __DATA.__data: 0x7e0

   - /usr/lib/swift/libswiftsimd.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 732
-  Symbols:   549
-  CStrings:  1176
+  Functions: 729
+  Symbols:   542
+  CStrings:  1173
 
Symbols:
- __TMEnableLocalDiskImagesKey
- _dispatch_group_create
- _dispatch_group_enter
- _dispatch_group_leave
- _dispatch_group_notify
- _objc_sync_enter
- _objc_sync_exit
CStrings:
+ "Nov 20 2026"
- "A volume mounted from a diskimage is not a valid Time Machine destination. Set the underlying volume containing the diskimage as the destination instead and Time Machine will create and mount an image as needed."
- "Dec 13 2026"
- "backedByDiskImage"
- "boolForKey:"
```
