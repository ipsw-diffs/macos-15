## AppSSO

> `/System/Library/PrivateFrameworks/AppSSO.framework/Versions/A/AppSSO`

```diff

-417.140.3.706.1
-  __TEXT.__text: 0x31350
-  __TEXT.__auth_stubs: 0x600
-  __TEXT.__objc_methlist: 0x1a94
-  __TEXT.__const: 0x198
-  __TEXT.__gcc_except_tab: 0x1e74
-  __TEXT.__cstring: 0x320c
+417.140.3.705.1
+  __TEXT.__text: 0x2e8fc
+  __TEXT.__auth_stubs: 0x4c0
+  __TEXT.__objc_methlist: 0x1a34
+  __TEXT.__const: 0x140
+  __TEXT.__gcc_except_tab: 0x1e4c
+  __TEXT.__cstring: 0x2ed6
   __TEXT.__dlopen_cstrs: 0x6be
-  __TEXT.__oslogstring: 0x4bac
-  __TEXT.__unwind_info: 0xe50
+  __TEXT.__oslogstring: 0x4672
+  __TEXT.__unwind_info: 0xde0
   __TEXT.__objc_classname: 0x3be
-  __TEXT.__objc_methname: 0x4fa6
-  __TEXT.__objc_methtype: 0xa8e
-  __TEXT.__objc_stubs: 0x3da0
-  __DATA_CONST.__got: 0x230
+  __TEXT.__objc_methname: 0x4c79
+  __TEXT.__objc_methtype: 0xa2a
+  __TEXT.__objc_stubs: 0x3ae0
+  __DATA_CONST.__got: 0x208
   __DATA_CONST.__const: 0x2f8
   __DATA_CONST.__objc_classlist: 0xb0
   __DATA_CONST.__objc_protolist: 0x88
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1280
+  __DATA_CONST.__objc_selrefs: 0x11d0
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x80
   __DATA_CONST.__objc_arraydata: 0x28
-  __AUTH_CONST.__auth_got: 0x310
+  __AUTH_CONST.__auth_got: 0x270
   __AUTH_CONST.__const: 0xe50
-  __AUTH_CONST.__cfstring: 0x1280
+  __AUTH_CONST.__cfstring: 0x1000
   __AUTH_CONST.__objc_const: 0x4008
   __AUTH_CONST.__objc_intobj: 0x90
   __AUTH_CONST.__objc_arrayobj: 0x18

   - /System/Library/PrivateFrameworks/ViewBridge.framework/Versions/A/ViewBridge
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1062
-  Symbols:   1950
-  CStrings:  1597
+  Functions: 1030
+  Symbols:   1886
+  CStrings:  1529
 
Symbols:
+ GCC_except_table129
+ GCC_except_table130
+ GCC_except_table35
+ GCC_except_table41
+ GCC_except_table43
+ GCC_except_table51
- +[SOConfigurationHost _loadProfilesFromData:source:logFileError:]
- +[SOConfigurationHost _prepareConfigurationDataVaultAtPath:attributes:discardUntrustedContents:error:]
- +[SOConfigurationHost _prepareUserWritableConfigurationDataVaultAtPath:error:]
- +[SOConfigurationHost _prepareUserWritableConfigurationDataVaultNamed:inDirectory:path:error:]
- +[SOConfigurationHost _sealPinnedConfigurationDirectory:named:inDirectory:path:error:]
- +[SOConfigurationHost _setAsideUntrustedConfigurationDataVaultNamed:inDirectory:]
- -[SOConfigurationHost _isSystemConfigurationDirectory:]
- -[SOConfigurationHost _userProfilesFromConfigFile:logFileError:]
- GCC_except_table165
- GCC_except_table166
- GCC_except_table53
- GCC_except_table56
- GCC_except_table58
- GCC_except_table64
- _NSLocalizedDescriptionKey
- _NSPOSIXErrorDomain
- _OBJC_CLASS_$_NSFileHandle
- _OBJC_CLASS_$_NSPropertyListSerialization
- _OBJC_CLASS_$_NSUUID
- _SODirectoryDescriptorIsDataVault
- _SOOpenDirectoryWithoutUserSymlinks
- _SOOpenSealedConfigurationDirectory
- _SOPOSIXError
- _SOPurgeDirectoryContents
- _SORemoveDirectoryEntry
- _SOSetEntryAttributes
- _SOUnlockEntry
- _SOWriteFileToSealedConfigurationDirectory
- _close
- _closedir
- _fcntl
- _fdopendir
- _fgetxattr
- _fsetattrlist
- _fstat
- _fstatat
- _fsync
- _mkdirat
- _objc_msgSend$UUID
- _objc_msgSend$UUIDString
- _objc_msgSend$_isSystemConfigurationDirectory:
- _objc_msgSend$_loadProfilesFromData:source:logFileError:
- _objc_msgSend$_prepareConfigurationDataVaultAtPath:attributes:discardUntrustedContents:error:
- _objc_msgSend$_prepareUserWritableConfigurationDataVaultAtPath:error:
- _objc_msgSend$_prepareUserWritableConfigurationDataVaultNamed:inDirectory:path:error:
- _objc_msgSend$_sealPinnedConfigurationDirectory:named:inDirectory:path:error:
- _objc_msgSend$_setAsideUntrustedConfigurationDataVaultNamed:inDirectory:
- _objc_msgSend$_userProfilesFromConfigFile:logFileError:
- _objc_msgSend$bytes
- _objc_msgSend$dataWithBytes:length:
- _objc_msgSend$dataWithPropertyList:format:options:error:
- _objc_msgSend$fileSystemRepresentation
- _objc_msgSend$initWithFileDescriptor:closeOnDealloc:
- _objc_msgSend$isAbsolutePath
- _objc_msgSend$lastPathComponent
- _objc_msgSend$pathComponents
- _objc_msgSend$propertyListWithData:options:format:error:
- _objc_msgSend$readDataToEndOfFileAndReturnError:
- _objc_msgSend$replaceObjectsInRange:withObjectsFromArray:
- _objc_msgSend$stringWithFileSystemRepresentation:length:
- _open
- _openat
- _readdir
- _readlinkat
- _renameat
- _setattrlistat
- _snprintf
- _strlen
- _unlinkat
- _write
CStrings:
- "%@ is not a regular file"
- "%@ is not a sealed configuration data vault"
- "%s/%s"
- "+[SOConfigurationHost _prepareConfigurationDataVaultAtPath:attributes:discardUntrustedContents:error:]"
- "."
- ".%@.%@"
- ".."
- ".untrusted-%@"
- "/"
- "@36@0:8@16@24B32"
- "B44@0:8@16@24B32^@36"
- "B44@0:8r*16i24@28^@36"
- "B48@0:8i16r*20i28@32^@40"
- "Refusing user SSO configuration: directory is not data-vault protected: %{public}@"
- "UUID"
- "UUIDString"
- "_isSystemConfigurationDirectory:"
- "_loadProfilesFromData:source:logFileError:"
- "_prepareConfigurationDataVaultAtPath:attributes:discardUntrustedContents:error:"
- "_prepareUserWritableConfigurationDataVaultAtPath:error:"
- "_prepareUserWritableConfigurationDataVaultNamed:inDirectory:path:error:"
- "_sealPinnedConfigurationDirectory:named:inDirectory:path:error:"
- "_setAsideUntrustedConfigurationDataVaultNamed:inDirectory:"
- "_userProfilesFromConfigFile:logFileError:"
- "bytes"
- "com.apple.rootless"
- "configuration directory changed before it could be sealed"
- "configuration directory changed while it was being sealed"
- "configuration directory exists without data-vault protection; discarding its contents before sealing: %{public}@"
- "configuration directory is nested too deeply to purge"
- "configuration directory is not a plain directory owned by the current user; not sealing it: %{public}@"
- "configuration directory path is not a directory; removing it: %{public}@"
- "configuration directory path is not absolute"
- "configuration directory path is not absolute: %{public}@"
- "configuration directory was replaced while it was being sealed: %{public}@"
- "dataWithBytes:length:"
- "dataWithPropertyList:format:options:error:"
- "failed to check %@: %s"
- "failed to check the configuration directory at %{public}@: %{public}s"
- "failed to create %@: %s"
- "failed to create configuration directory at %{public}@: %{public}s"
- "failed to create the parent of the configuration directory at %{public}@: %{public}@"
- "failed to empty the new configuration data vault"
- "failed to empty the new data vault at %{public}@"
- "failed to move an unemptied configuration data vault aside: %{public}s"
- "failed to open %@: %s"
- "failed to open a configuration directory to purge it: %{public}s"
- "failed to open the parent of the configuration directory without following a symlink: %{public}@: %{public}s"
- "failed to parse config at %{private}@, error: %{public}@"
- "failed to remove %{public}s from a configuration directory: %{public}s"
- "failed to remove the untrusted configuration directory"
- "failed to resolve the cache file for the current user"
- "failed to resolve the configuration directory for the current user"
- "failed to resolve the configuration directory to seal it"
- "failed to resolve the configuration directory to seal it: %{public}@"
- "failed to resolve the configuration file for the current user"
- "failed to write %@: %s"
- "fileSystemRepresentation"
- "initWithFileDescriptor:closeOnDealloc:"
- "isAbsolutePath"
- "lastPathComponent"
- "pathComponents"
- "propertyListWithData:options:format:error:"
- "readDataToEndOfFileAndReturnError:"
- "refusing to follow a symlink that is not owned by root: %{public}s"
- "replaceObjectsInRange:withObjectsFromArray:"
- "stringWithFileSystemRepresentation:length:"
- "v28@0:8r*16i24"
```
