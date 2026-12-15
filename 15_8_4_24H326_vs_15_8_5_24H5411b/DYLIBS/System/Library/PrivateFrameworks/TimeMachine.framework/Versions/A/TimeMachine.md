## TimeMachine

> `/System/Library/PrivateFrameworks/TimeMachine.framework/Versions/A/TimeMachine`

```diff

-2436.2.2.0.0
-  __TEXT.__text: 0xda200
-  __TEXT.__auth_stubs: 0x26e0
-  __TEXT.__objc_methlist: 0x5850
+2436.2.3.0.0
+  __TEXT.__text: 0xdbc24
+  __TEXT.__auth_stubs: 0x2750
+  __TEXT.__objc_methlist: 0x5978
   __TEXT.__const: 0x2b74
-  __TEXT.__cstring: 0xc00c
+  __TEXT.__cstring: 0xc13c
   __TEXT.__gcc_except_tab: 0x1e8c
   __TEXT.__dlopen_cstrs: 0xb0
   __TEXT.__ustring: 0x4

   __TEXT.__swift5_builtin: 0x17c
   __TEXT.__swift5_protos: 0x10
   __TEXT.__swift5_mpenum: 0xd8
-  __TEXT.__unwind_info: 0x3210
+  __TEXT.__unwind_info: 0x3248
   __TEXT.__eh_frame: 0x3538
-  __TEXT.__objc_classname: 0x8ce
-  __TEXT.__objc_methname: 0xcdbd
-  __TEXT.__objc_methtype: 0x25f9
-  __TEXT.__objc_stubs: 0x97e0
-  __DATA_CONST.__got: 0xaf8
+  __TEXT.__objc_classname: 0x8e3
+  __TEXT.__objc_methname: 0xd0e4
+  __TEXT.__objc_methtype: 0x2704
+  __TEXT.__objc_stubs: 0x9a40
+  __DATA_CONST.__got: 0xb08
   __DATA_CONST.__const: 0xa70
-  __DATA_CONST.__objc_classlist: 0x290
+  __DATA_CONST.__objc_classlist: 0x298
   __DATA_CONST.__objc_catlist: 0x70
   __DATA_CONST.__objc_protolist: 0xd8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x32d8
+  __DATA_CONST.__objc_selrefs: 0x3380
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x220
-  __DATA_CONST.__objc_arraydata: 0x108
-  __AUTH_CONST.__auth_got: 0x1388
-  __AUTH_CONST.__const: 0x54c0
-  __AUTH_CONST.__cfstring: 0x82a0
-  __AUTH_CONST.__objc_const: 0x8988
+  __DATA_CONST.__objc_superrefs: 0x228
+  __DATA_CONST.__objc_arraydata: 0x110
+  __AUTH_CONST.__auth_got: 0x13c0
+  __AUTH_CONST.__const: 0x54d0
+  __AUTH_CONST.__cfstring: 0x8420
+  __AUTH_CONST.__objc_const: 0x8af8
   __AUTH_CONST.__objc_intobj: 0x270
-  __AUTH_CONST.__objc_arrayobj: 0x90
+  __AUTH_CONST.__objc_arrayobj: 0xa8
   __AUTH_CONST.__objc_dictobj: 0x28
-  __AUTH.__objc_data: 0x15f8
+  __AUTH.__objc_data: 0x1648
   __AUTH.__data: 0x388
-  __DATA.__objc_ivar: 0x478
+  __DATA.__objc_ivar: 0x488
   __DATA.__data: 0x9240
   __DATA.__bss: 0x3e40
   __DATA.__common: 0x20

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 3895
-  Symbols:   5759
-  CStrings:  3914
+  Functions: 3918
+  Symbols:   5820
+  CStrings:  3959
 
Symbols:
+ +[TMDisk disksForVolumeUUID:]
+ +[TMLocalSnapshotMessenger _changeLocalSnapshotMounts:disk:date:completionHandler:]
+ +[TMSystemInformation tm_pathSafeNameForComputerName:]
+ -[NSString(TMAdditions) tm_volumeStoreDirectoryName]
+ -[TMContainedDirectory .cxx_destruct]
+ -[TMContainedDirectory _closeParent:]
+ -[TMContainedDirectory _initWithFileDescriptor:url:symlinkPolicy:error:]
+ -[TMContainedDirectory _openParentOfRelativePath:leaf:error:]
+ -[TMContainedDirectory _validateRelativePath:error:]
+ -[TMContainedDirectory createDirectoryAtRelativePath:mode:error:]
+ -[TMContainedDirectory dealloc]
+ -[TMContainedDirectory description]
+ -[TMContainedDirectory device]
+ -[TMContainedDirectory directoryAtRelativePath:error:]
+ -[TMContainedDirectory fileDescriptor]
+ -[TMContainedDirectory fileHandleForItemAtRelativePath:flags:mode:error:]
+ -[TMContainedDirectory getStat:ofItemAtRelativePath:error:]
+ -[TMContainedDirectory initWithURL:symlinkPolicy:error:]
+ -[TMContainedDirectory initWithVolumeContainingURL:symlinkPolicy:relativePath:error:]
+ -[TMContainedDirectory removeItemAtRelativePath:error:]
+ -[TMContainedDirectory symlinkPolicy]
+ -[TMContainedDirectory url]
+ _OBJC_CLASS_$_TMContainedDirectory
+ _OBJC_IVAR_$_TMContainedDirectory._device
+ _OBJC_IVAR_$_TMContainedDirectory._fd
+ _OBJC_IVAR_$_TMContainedDirectory._symlinkPolicy
+ _OBJC_IVAR_$_TMContainedDirectory._url
+ _OBJC_METACLASS_$_TMContainedDirectory
+ _TMContainedError
+ _TMRemoveEntryAt
+ __OBJC_$_INSTANCE_METHODS_TMContainedDirectory
+ __OBJC_$_INSTANCE_VARIABLES_TMContainedDirectory
+ __OBJC_$_PROP_LIST_TMContainedDirectory
+ __OBJC_CLASS_RO_$_TMContainedDirectory
+ __OBJC_METACLASS_RO_$_TMContainedDirectory
+ ___83+[TMLocalSnapshotMessenger _changeLocalSnapshotMounts:disk:date:completionHandler:]_block_invoke
+ ___block_descriptor_40_e8_32bs_e17_v16?0"NSError"8l
+ ___block_descriptor_49_e8_32s40bs_e29_v24?0"NSArray"8"NSError"16l
+ _closedir
+ _dirfd
+ _dup
+ _fchmod
+ _fdopendir
+ _getmntinfo_r_np
+ _kCFURLFileIdentifierKey
+ _mkdirat
+ _objc_msgSend$URLByStandardizingPath
+ _objc_msgSend$_changeLocalSnapshotMounts:disk:date:completionHandler:
+ _objc_msgSend$_closeParent:
+ _objc_msgSend$_initWithFileDescriptor:url:symlinkPolicy:error:
+ _objc_msgSend$_openParentOfRelativePath:leaf:error:
+ _objc_msgSend$_validateRelativePath:error:
+ _objc_msgSend$backedByDiskImage
+ _objc_msgSend$characterSetWithRange:
+ _objc_msgSend$componentsSeparatedByCharactersInSet:
+ _objc_msgSend$directoryAtRelativePath:error:
+ _objc_msgSend$initWithURL:symlinkPolicy:error:
+ _objc_msgSend$initWithVolumeContainingURL:symlinkPolicy:relativePath:error:
+ _objc_msgSend$isEqualToArray:
+ _objc_msgSend$mountLocalSnapshotMountPointsForDate:onVolume:reply:
+ _objc_msgSend$remoteObjectProxyWithErrorHandler:
+ _objc_msgSend$tm_errorWithErrno:debugDescription:
+ _objc_msgSend$tm_isSymbolicLink
+ _objc_msgSend$tm_noFollowURL
+ _objc_msgSend$tm_pathSafeNameForComputerName:
+ _objc_msgSend$tm_volumeStoreDirectoryName
+ _objc_msgSend$unmountLocalSnapshotMountPointsForDate:onVolume:reply:
+ _readdir
- +[TMLocalSnapshotMessenger _sendMessageWithId:disk:date:completionHandler:]
- ___75+[TMLocalSnapshotMessenger _sendMessageWithId:disk:date:completionHandler:]_block_invoke
- ___75+[TMLocalSnapshotMessenger _sendMessageWithId:disk:date:completionHandler:]_block_invoke_2
- ___block_descriptor_48_e8_32s40bs_e33_v16?0"NSObject<OS_xpc_object>"8l
- _objc_msgSend$_sendMessageWithId:disk:date:completionHandler:
- _objc_msgSend$setAttributes:ofItemAtPath:error:
- _xpc_dictionary_set_date
CStrings:
+ ".."
+ "/System/Volumes/"
+ "<%@ %p %@>"
+ "@40@0:8@16i24S28^@32"
+ "@44@0:8i16@20q28^@36"
+ "@48@0:8@16q24^@32^@40"
+ "B36@0:8@16S24^@28"
+ "B40@0:8^{stat=iSSQIIi{timespec=qq}{timespec=qq}{timespec=qq}{timespec=qq}qqiIIi[2q]}16@24^@32"
+ "B44@0:8B16@20@28@?36"
+ "BACKUP_FAILED_TARGETVOL_MOUNTED_FROM_DISKIMAGE"
+ "Failed to %@ local snapshots, error: %@"
+ "Ignoring symbolic link %@ while looking for %@ to reuse"
+ "Ignoring symbolic link '%@' where a %@ was expected"
+ "Refusing pre-existing non-directory or symlink at %@"
+ "Refusing to unlink '%s' - it changed since it was enumerated"
+ "Refusing to use '%@' - its path goes through a symbolic link or leaves its volume"
+ "T@\"NSURL\",R,V_url"
+ "TMContainedDirectory"
+ "Ti,R,V_device"
+ "Tq,R,V_symlinkPolicy"
+ "URLByStandardizingPath"
+ "__"
+ "_changeLocalSnapshotMounts:disk:date:completionHandler:"
+ "_closeParent:"
+ "_device"
+ "_fd"
+ "_initWithFileDescriptor:url:symlinkPolicy:error:"
+ "_openParentOfRelativePath:leaf:error:"
+ "_symlinkPolicy"
+ "_validateRelativePath:error:"
+ "characterSetWithRange:"
+ "componentsSeparatedByCharactersInSet:"
+ "createDirectoryAtRelativePath:mode:error:"
+ "directoryAtRelativePath:error:"
+ "disksForVolumeUUID:"
+ "fchmod failed for %@"
+ "fileHandleForItemAtRelativePath:flags:mode:error:"
+ "getStat:ofItemAtRelativePath:error:"
+ "i40@0:8@16^@24^@32"
+ "initWithURL:symlinkPolicy:error:"
+ "initWithVolumeContainingURL:symlinkPolicy:relativePath:error:"
+ "isEqualToArray:"
+ "mountLocalSnapshotMountPointsForDate:onVolume:reply:"
+ "remoteObjectProxyWithErrorHandler:"
+ "removeItemAtRelativePath:error:"
+ "symlinkPolicy"
+ "tm_pathSafeNameForComputerName:"
+ "tm_volumeStoreDirectoryName"
+ "unmountLocalSnapshotMountPointsForDate:onVolume:reply:"
+ "v20@0:8i16"
+ "v40@0:8@\"NSDate\"16@\"NSString\"24@?<v@?@\"NSArray\"@\"NSError\">32"
- "B48@0:8Q16@24@32@?40"
- "Failed to create connection kCSBackupXPCConnectionName"
- "XPC_ERROR_CONNECTION_INTERRUPTED for connection kCSBackupXPCConnectionName"
- "_sendMessageWithId:disk:date:completionHandler:"
- "mountpoints"
- "setAttributes:ofItemAtPath:error:"
```
