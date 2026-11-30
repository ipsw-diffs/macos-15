## IntlPreferences

> `/System/Library/PrivateFrameworks/IntlPreferences.framework/Versions/A/IntlPreferences`

```diff

-454.500.0.0.0
-  __TEXT.__text: 0x2b918
+454.501.0.0.0
+  __TEXT.__text: 0x2c1b0
   __TEXT.__auth_stubs: 0xbb0
-  __TEXT.__objc_methlist: 0x25e4
+  __TEXT.__objc_methlist: 0x262c
   __TEXT.__const: 0x1b2
   __TEXT.__cstring: 0x2a15
   __TEXT.__ustring: 0x58
-  __TEXT.__gcc_except_tab: 0x35c
+  __TEXT.__gcc_except_tab: 0x370
   __TEXT.__dlopen_cstrs: 0xea
-  __TEXT.__oslogstring: 0x10c8
+  __TEXT.__oslogstring: 0x11ea
   __TEXT.__swift5_typeref: 0x4a
-  __TEXT.__unwind_info: 0x868
+  __TEXT.__unwind_info: 0x898
   __TEXT.__objc_classname: 0x462
-  __TEXT.__objc_methname: 0x8745
-  __TEXT.__objc_methtype: 0x18a0
-  __TEXT.__objc_stubs: 0x6440
-  __DATA_CONST.__got: 0x4e8
+  __TEXT.__objc_methname: 0x88b5
+  __TEXT.__objc_methtype: 0x18d3
+  __TEXT.__objc_stubs: 0x64a0
+  __DATA_CONST.__got: 0x4f0
   __DATA_CONST.__const: 0x2f0
   __DATA_CONST.__objc_classlist: 0x100
   __DATA_CONST.__objc_catlist: 0x30
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x21b8
+  __DATA_CONST.__objc_selrefs: 0x21f0
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x60
   __DATA_CONST.__objc_arraydata: 0x890
   __AUTH_CONST.__auth_got: 0x5e8
-  __AUTH_CONST.__const: 0x9a0
+  __AUTH_CONST.__const: 0xa00
   __AUTH_CONST.__cfstring: 0x3aa0
-  __AUTH_CONST.__objc_const: 0x4700
+  __AUTH_CONST.__objc_const: 0x4710
   __AUTH_CONST.__objc_intobj: 0x168
   __AUTH_CONST.__objc_dictobj: 0x168
   __AUTH_CONST.__objc_arrayobj: 0x1c8

   - /usr/lib/swift/libswift_time.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 795
-  Symbols:   2410
-  CStrings:  2172
+  Functions: 804
+  Symbols:   2424
+  CStrings:  2184
 
Symbols:
+ +[IntlUtility _migratePerAppLanguageSelectionOutOfGlobalDomain]
+ +[IntlUtility _perAppLanguageSelectionBundleIdentifiersFromPrivateDomain]
+ +[IntlUtility _updatePerAppLanguageSelectionInPrivateDomainForBundleID:selected:]
+ +[IntlUtility perAppLanguageSelectionBundleIdentifiersWithCompletion:]
+ GCC_except_table99
+ ___49+[IntlUtility _setPreferredLanguage:forBundleID:]_block_invoke
+ ___55+[IntlUtility perAppLanguageSelectionBundleIdentifiers]_block_invoke
+ ___70+[IntlUtility perAppLanguageSelectionBundleIdentifiersWithCompletion:]_block_invoke
+ ___block_descriptor_40_e8_32r_e17_v16?0"NSArray"8l
+ ___block_descriptor_48_e8_32bs_e17_v16?0"NSError"8l
+ _kCFPreferencesCurrentApplication
+ _objc_msgSend$_perAppLanguageSelectionBundleIdentifiersFromPrivateDomain
+ _objc_msgSend$perAppLanguageSelectionBundleIdentifiersWithReply:
+ _objc_msgSend$remoteObjectProxyWithErrorHandler:
+ _objc_msgSend$updatePerAppLanguageSelectionForBundleID:selected:
- _objc_msgSend$perAppLanguageSelectionBundleIdentifiers
CStrings:
+ "[%{public}@]: Error obtaining remote object proxy to update per-app-language selection, %{public}@"
+ "[%{public}@]: Migrated per-app-language index (%lu entries) from global domain into private domain"
+ "[%{public}@]: Private per-app-language index already present; discarding legacy global copy"
+ "_migratePerAppLanguageSelectionOutOfGlobalDomain"
+ "_perAppLanguageSelectionBundleIdentifiersFromPrivateDomain"
+ "_updatePerAppLanguageSelectionInPrivateDomainForBundleID:selected:"
+ "perAppLanguageSelectionBundleIdentifiersWithCompletion:"
+ "perAppLanguageSelectionBundleIdentifiersWithReply:"
+ "remoteObjectProxyWithErrorHandler:"
+ "updatePerAppLanguageSelectionForBundleID:selected:"
+ "v24@0:8@?<v@?@\"NSArray\">16"
+ "v28@0:8@\"NSString\"16B24"
```
