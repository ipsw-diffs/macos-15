## Sharing

> `/System/Library/PrivateFrameworks/Sharing.framework/Versions/A/Sharing`

```diff

-2060.80.31.1.14
-  __TEXT.__text: 0x30eb8c
+2060.80.31.1.18
+  __TEXT.__text: 0x30f844
   __TEXT.__auth_stubs: 0x43e0
-  __TEXT.__objc_methlist: 0x11b5c
-  __TEXT.__cstring: 0x2b495
-  __TEXT.__const: 0x1906c
-  __TEXT.__gcc_except_tab: 0x3158
-  __TEXT.__oslogstring: 0x97de
+  __TEXT.__objc_methlist: 0x11b54
+  __TEXT.__cstring: 0x2b465
+  __TEXT.__const: 0x1908c
+  __TEXT.__gcc_except_tab: 0x3180
+  __TEXT.__oslogstring: 0x9b4e
   __TEXT.__dlopen_cstrs: 0x3f5
   __TEXT.__ustring: 0x18
   __TEXT.__swift5_typeref: 0x6df5

   __TEXT.__swift_as_entry: 0x2bc
   __TEXT.__swift_as_ret: 0x2c4
   __TEXT.__swift5_mpenum: 0xa8
-  __TEXT.__unwind_info: 0xb6e8
+  __TEXT.__unwind_info: 0xb728
   __TEXT.__eh_frame: 0xa398
-  __TEXT.__objc_classname: 0x1bae
-  __TEXT.__objc_methname: 0x26034
-  __TEXT.__objc_methtype: 0x5332
-  __TEXT.__objc_stubs: 0x14840
-  __DATA_CONST.__got: 0xfe8
-  __DATA_CONST.__const: 0x2c60
+  __TEXT.__objc_classname: 0x1bb0
+  __TEXT.__objc_methname: 0x260c6
+  __TEXT.__objc_methtype: 0x5388
+  __TEXT.__objc_stubs: 0x148e0
+  __DATA_CONST.__got: 0xff0
+  __DATA_CONST.__const: 0x2c58
   __DATA_CONST.__objc_classlist: 0x778
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x2e8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x7f08
+  __DATA_CONST.__objc_selrefs: 0x7f30
   __DATA_CONST.__objc_protorefs: 0x198
   __DATA_CONST.__objc_classrefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x510
   __DATA_CONST.__objc_arraydata: 0x2f8
   __AUTH_CONST.__auth_got: 0x2208
-  __AUTH_CONST.__const: 0x12c60
-  __AUTH_CONST.__cfstring: 0x11380
-  __AUTH_CONST.__objc_const: 0x2f5c0
+  __AUTH_CONST.__const: 0x12cb0
+  __AUTH_CONST.__cfstring: 0x11300
+  __AUTH_CONST.__objc_const: 0x2f598
   __AUTH_CONST.__objc_intobj: 0x450
   __AUTH_CONST.__objc_dictobj: 0x410
   __AUTH_CONST.__objc_arrayobj: 0x78
   __AUTH.__objc_data: 0x5db8
   __AUTH.__data: 0x2a68
-  __DATA.__objc_ivar: 0x1f58
+  __DATA.__objc_ivar: 0x1f54
   __DATA.__data: 0xa1c0
-  __DATA.__bss: 0x2f050
+  __DATA.__bss: 0x2f060
   __DATA.__common: 0x110
   - /System/Library/Frameworks/Accounts.framework/Versions/A/Accounts
   - /System/Library/Frameworks/Combine.framework/Versions/A/Combine

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 18295
-  Symbols:   18945
-  CStrings:  14010
+  Functions: 18311
+  Symbols:   18957
+  CStrings:  14030
 
Symbols:
+ +[SFCollaborationUtilities addParticipantsAllowedForURL:share:auditToken:completionHandler:]
+ +[SFCollaborationUtilities requestSharedURLForURL:auditToken:completionHandler:]
+ -[SFCollaborationCloudSharingRequest auditToken]
+ -[SFCollaborationCloudSharingRequest setAuditToken:]
+ -[SFCompanionManager currentRendezvousName]
+ GCC_except_table155
+ GCC_except_table157
+ GCC_except_table269
+ GCC_except_table272
+ GCC_except_table273
+ _OBJC_CLASS_$_NSCache
+ _OBJC_IVAR_$_SFCollaborationCloudSharingRequest._auditToken
+ _SFBundleIDFromAuditToken
+ _SFInvalidateCanShareURLCache
+ _SFProcessCanShareURL
+ _SFRealPathForFileURL
+ ___43-[SFCompanionManager currentRendezvousName]_block_invoke
+ ___80+[SFCollaborationUtilities requestSharedURLForURL:auditToken:completionHandler:]_block_invoke
+ ___92+[SFCollaborationUtilities addParticipantsAllowedForURL:share:auditToken:completionHandler:]_block_invoke
+ ___SFRealPathForFileURL_block_invoke
+ ____getCanShareURLCache_block_invoke
+ ___block_descriptor_40_e8_32bs_e83_v40?0"<SFCompanionServiceManagerProtocol>"8"NSString"16"NSString"24"NSError"32l
+ ___block_descriptor_40_e8_32s_e83_v40?0"<SFCompanionServiceManagerProtocol>"8"NSString"16"NSString"24"NSError"32l
+ ___block_descriptor_48_e8_32s40r_e18_v16?0"NSString"8l
+ __canShareURLCache
+ __canShareURLCacheToken
+ _objc_msgSend$auditToken
+ _objc_msgSend$currentRendezvousName
+ _objc_msgSend$fileExistsAtPath:
+ _objc_msgSend$initWithDomain:code:userInfo:
+ _objc_msgSend$realToken
+ _objc_msgSend$rendezvousNameWithReply:
- +[SFCollaborationUtilities addParticipantsAllowedForURL:share:completionHandler:]
- +[SFCollaborationUtilities requestSharedURLForURL:completionHandler:]
- +[SFCompanionService serviceFromDictionary:]
- -[SFCompanionManager deviceName]
- -[SFCompanionManager setDeviceName:]
- -[SFCompanionService deviceName]
- -[SFCompanionService setDeviceName:]
- GCC_except_table151
- GCC_except_table153
- GCC_except_table268
- GCC_except_table271
- _OBJC_IVAR_$_SFCompanionManager._deviceName
- _OBJC_IVAR_$_SFCompanionService._deviceName
- ___69+[SFCollaborationUtilities requestSharedURLForURL:completionHandler:]_block_invoke
- ___81+[SFCollaborationUtilities addParticipantsAllowedForURL:share:completionHandler:]_block_invoke
- ___SFRealpathForFileURL_block_invoke
- ___block_descriptor_40_e8_32bs_e96_v48?0"<SFCompanionServiceManagerProtocol>"8"NSString"16"NSString"24"NSString"32"NSError"40l
- ___block_descriptor_40_e8_32s_e96_v48?0"<SFCompanionServiceManagerProtocol>"8"NSString"16"NSString"24"NSString"32"NSError"40l
- _kSFCompanionServiceDeviceNameKey
- _objc_msgSend$setDeviceName:
CStrings:
+ "%@|%@"
+ "@\"BSAuditToken\""
+ "Cannot create sharing URL because calling process %@ has no access to file %@"
+ "Cannot request whether add participants is allowed because calling process %@ has no access to file %@"
+ "Cannot share URL %@ (resolved to %@) for a process without read permissions"
+ "Cannot share URL %@ (resolved to %@) for security reasons"
+ "ERROR_MESSAGE_FILE_NO_ACCESS"
+ "Error retrieving proxy object. Returned values (proxy = %@, deviceID = %@, deviceIP = %@, error = %@)"
+ "No manager proxy when asking for rendezvous name"
+ "SFCompanionService (serviceType = %@, deviceID = %@, managerID = %@, identifier = %@)"
+ "T@\"BSAuditToken\",&,N,V_auditToken"
+ "Timed out asking for rendezvous name"
+ "URL %{private}@ does not exist, skipping sandbox access check on the assumption that it is a placeholder"
+ "_auditToken"
+ "addParticipantsAllowedForURL:share:auditToken:completionHandler:"
+ "auditToken"
+ "currentRendezvousName"
+ "file-read-data"
+ "fileExistsAtPath:"
+ "realToken"
+ "realpath failed for URL %{private}@ with code %ld, falling back to path"
+ "rendezvousNameWithReply:"
+ "requestSharedURLForURL:auditToken:completionHandler:"
+ "sandbox check failure %{private}@ (resolved to %{private}@): erno:%d - error:%s"
+ "sandbox_check_by_audit_token returned %d for resolved URL %@ (unresolved path: %@)"
+ "setAuditToken:"
+ "setting cached value for SFProcessCanShareURL canShare: %d with key: %{private}@"
+ "using cache for SFProcessCanShareURL with cached key: %{private}@ cached value: %s"
+ "v24@0:8@?<v@?@\"NSString\">16"
+ "v40@0:8@\"NSString\"16@\"<SFCompanionServiceManagerClient>\"24@?<v@?@\"<SFCompanionServiceManagerProtocol>\"@\"NSString\"@\"NSString\"@\"NSError\">32"
+ "v40@?0@\"<SFCompanionServiceManagerProtocol>\"8@\"NSString\"16@\"NSString\"24@\"NSError\"32"
+ "v64@0:8@16{?=[8I]}24@?56"
+ "v72@0:8@16@24{?=[8I]}32@?64"
- "\r"
- "DeviceID"
- "Error retrieving proxy object. Returned values (proxy = %@, deviceName = %@, deviceID = %@, deviceIP = %@, error = %@)"
- "IPAddress"
- "ManagerID"
- "SFCompanionService (serviceType = %@, deviceName = %@, deviceID = %@, managerID = %@, identifier = %@)"
- "ServiceIdentifier"
- "addParticipantsAllowedForURL:share:completionHandler:"
- "device_name"
- "requestSharedURLForURL:completionHandler:"
- "serviceFromDictionary:"
- "v40@0:8@\"NSString\"16@\"<SFCompanionServiceManagerClient>\"24@?<v@?@\"<SFCompanionServiceManagerProtocol>\"@\"NSString\"@\"NSString\"@\"NSString\"@\"NSError\">32"
- "v48@?0@\"<SFCompanionServiceManagerProtocol>\"8@\"NSString\"16@\"NSString\"24@\"NSString\"32@\"NSError\"40"
```
