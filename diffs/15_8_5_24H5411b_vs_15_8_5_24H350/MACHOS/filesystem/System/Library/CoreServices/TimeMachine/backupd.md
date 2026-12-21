## backupd

> `/System/Library/CoreServices/TimeMachine/backupd`

### Sections with Same Size but Changed Content

- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_fieldmd`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_builtin`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__swift5_entry`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`

```diff

-2436.2.3.0.0
-  __TEXT.__text: 0x176dd4
-  __TEXT.__auth_stubs: 0x3cf0
+2436.2.2.0.0
+  __TEXT.__text: 0x17459c
+  __TEXT.__auth_stubs: 0x3ce0
   __TEXT.__objc_stubs: 0x7880
-  __TEXT.__objc_methlist: 0x3938
-  __TEXT.__const: 0x8a60
+  __TEXT.__objc_methlist: 0x38f0
+  __TEXT.__const: 0x89f0
   __TEXT.__gcc_except_tab: 0xd10
-  __TEXT.__objc_methname: 0xaafd
-  __TEXT.__cstring: 0x1430c
+  __TEXT.__objc_methname: 0xa995
+  __TEXT.__cstring: 0x140ac
   __TEXT.__objc_classname: 0x83a
-  __TEXT.__objc_methtype: 0x3564
-  __TEXT.__constg_swiftt: 0x3068
-  __TEXT.__swift5_typeref: 0x3c2c
+  __TEXT.__objc_methtype: 0x351b
+  __TEXT.__constg_swiftt: 0x3060
+  __TEXT.__swift5_typeref: 0x3c0a
   __TEXT.__swift5_reflstr: 0x2e01
   __TEXT.__swift5_fieldmd: 0x2ff0
   __TEXT.__swift5_types: 0x444
   __TEXT.__swift5_builtin: 0x320
   __TEXT.__swift5_assocty: 0xc08
   __TEXT.__swift5_proto: 0x888
-  __TEXT.__swift_as_entry: 0x36c
-  __TEXT.__swift_as_ret: 0x338
-  __TEXT.__swift5_capture: 0x2478
+  __TEXT.__swift_as_entry: 0x354
+  __TEXT.__swift_as_ret: 0x328
+  __TEXT.__swift5_capture: 0x23c0
   __TEXT.__swift5_protos: 0x54
   __TEXT.__swift5_mpenum: 0x3c
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__unwind_info: 0x5538
-  __TEXT.__eh_frame: 0xb814
-  __DATA_CONST.__auth_got: 0x1e90
-  __DATA_CONST.__got: 0xf90
-  __DATA_CONST.__auth_ptr: 0xb10
-  __DATA_CONST.__const: 0x9218
-  __DATA_CONST.__cfstring: 0x5c20
+  __TEXT.__unwind_info: 0x5490
+  __TEXT.__eh_frame: 0xb4fc
+  __DATA_CONST.__auth_got: 0x1e88
+  __DATA_CONST.__got: 0xf80
+  __DATA_CONST.__auth_ptr: 0xa98
+  __DATA_CONST.__const: 0x90d8
+  __DATA_CONST.__cfstring: 0x5be0
   __DATA_CONST.__objc_classlist: 0x2d0
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0x2f0

   __DATA_CONST.__objc_intobj: 0x60
   __DATA_CONST.__objc_arraydata: 0x68
   __DATA_CONST.__objc_arrayobj: 0x90
-  __DATA.__objc_const: 0x8e80
-  __DATA.__objc_selrefs: 0x2a80
+  __DATA.__objc_const: 0x8e70
+  __DATA.__objc_selrefs: 0x2a30
   __DATA.__objc_ivar: 0x354
-  __DATA.__objc_data: 0x2d60
-  __DATA.__data: 0x5340
+  __DATA.__objc_data: 0x2d58
+  __DATA.__data: 0x5320
   __DATA.__bss: 0xc5b0
   __DATA.__common: 0xf0
   - /System/Library/Frameworks/AppKit.framework/Versions/C/AppKit

   - /usr/lib/swift/libswiftsimd.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 6134
-  Symbols:   1699
-  CStrings:  3986
+  Functions: 6100
+  Symbols:   1696
+  CStrings:  3962
 
Symbols:
+ _xpc_array_create
+ _xpc_array_set_string
+ _xpc_dictionary_set_value
- _OBJC_CLASS_$_TMContainedDirectory
- __TMEnableLocalDiskImagesKey
- _fstat
- _openat
- _strchr
- _unlinkat
CStrings:
+ "%@ message does not specify date nor disk!"
+ "TM_MSG_MOUNT_LOCAL_SNAPSHOTS"
+ "TM_MSG_UNMOUNT_LOCAL_SNAPSHOTS"
+ "mountpoints"
- "' - it changed since it was enumerated"
- "' can not be a volume mounted from a diskimage!"
- "' for volume store directory: "
- ".."
- "Existing mount discovered at local snapshot directory %@, not cleaning it up!"
- "Failed to remove "
- "Refusing to unlink '"
- "Sanitised volume name '"
- "Unable to open %@ for cleanup, error: %d"
- "Unable to stat %@ for cleanup, error: %d"
- "Unexpected ownership (uid: %d, gid: %d, mode: %o) on %@, not cleaning it up!"
- "_basePathIsSafeForCleanup"
- "_openBasePathForCleanup:"
- "clear()"
- "createDirectoryAtRelativePath:mode:error:"
- "fileHandleForItemAtRelativePath:flags:mode:error:"
- "i24@0:8^i16"
- "initWithURL:symlinkPolicy:error:"
- "isEqualToArray:"
- "mountLocalSnapshotMountPoints(for:onVolume:)"
- "mountLocalSnapshotMountPointsForDate:onVolume:reply:"
- "openEnumeratedItem(path:info:)"
- "removeItemAtRelativePath:error:"
- "tm_volumeStoreDirectoryName"
- "tryMounting(options:phaseReporter:job:hasResizedImage:)"
- "unmountLocalSnapshotMountPoints(for:onVolume:)"
- "unmountLocalSnapshotMountPointsForDate:onVolume:reply:"
- "v40@0:8@\"NSDate\"16@\"NSString\"24@?<v@?@\"NSArray\"@\"NSError\">32"
```
