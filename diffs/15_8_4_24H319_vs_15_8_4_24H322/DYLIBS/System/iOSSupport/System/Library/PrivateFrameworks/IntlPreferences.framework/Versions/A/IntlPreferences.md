## IntlPreferences

> `/System/iOSSupport/System/Library/PrivateFrameworks/IntlPreferences.framework/Versions/A/IntlPreferences`

```diff

-454.500.0.0.0
-  __TEXT.__text: 0x17148
+454.501.0.0.0
+  __TEXT.__text: 0x17994
   __TEXT.__auth_stubs: 0xab0
-  __TEXT.__objc_methlist: 0x1004
-  __TEXT.__const: 0x162
+  __TEXT.__objc_methlist: 0x104c
+  __TEXT.__const: 0x172
   __TEXT.__cstring: 0x1115
-  __TEXT.__oslogstring: 0xb96
-  __TEXT.__gcc_except_tab: 0x120
+  __TEXT.__oslogstring: 0xcb8
+  __TEXT.__gcc_except_tab: 0x134
   __TEXT.__ustring: 0x4
   __TEXT.__swift5_typeref: 0x5a
-  __TEXT.__unwind_info: 0x4b0
+  __TEXT.__unwind_info: 0x4e0
   __TEXT.__objc_classname: 0x2c2
-  __TEXT.__objc_methname: 0x362a
-  __TEXT.__objc_methtype: 0x3f8
-  __TEXT.__objc_stubs: 0x2e80
-  __DATA_CONST.__got: 0x280
-  __DATA_CONST.__const: 0x518
+  __TEXT.__objc_methname: 0x379a
+  __TEXT.__objc_methtype: 0x42b
+  __TEXT.__objc_stubs: 0x2ee0
+  __DATA_CONST.__got: 0x290
+  __DATA_CONST.__const: 0x568
   __DATA_CONST.__objc_classlist: 0xb0
   __DATA_CONST.__objc_catlist: 0x28
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xed0
+  __DATA_CONST.__objc_selrefs: 0xf08
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x18
   __DATA_CONST.__objc_arraydata: 0x360
   __AUTH_CONST.__auth_got: 0x568
   __AUTH_CONST.__const: 0x260
   __AUTH_CONST.__cfstring: 0x1a00
-  __AUTH_CONST.__objc_const: 0x14e8
+  __AUTH_CONST.__objc_const: 0x14f8
   __AUTH_CONST.__objc_intobj: 0xc0
   __AUTH_CONST.__objc_arrayobj: 0x1b0
   __AUTH_CONST.__objc_dictobj: 0x78

   - /usr/lib/swift/libswift_time.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 379
-  Symbols:   1232
-  CStrings:  909
+  Functions: 388
+  Symbols:   1247
+  CStrings:  921
 
Symbols:
+ +[IntlUtility _migratePerAppLanguageSelectionOutOfGlobalDomain]
+ +[IntlUtility _perAppLanguageSelectionBundleIdentifiersFromPrivateDomain]
+ +[IntlUtility _updatePerAppLanguageSelectionInPrivateDomainForBundleID:selected:]
+ +[IntlUtility perAppLanguageSelectionBundleIdentifiersWithCompletion:]
+ GCC_except_table89
+ ___49+[IntlUtility _setPreferredLanguage:forBundleID:]_block_invoke
+ ___55+[IntlUtility perAppLanguageSelectionBundleIdentifiers]_block_invoke
+ ___70+[IntlUtility perAppLanguageSelectionBundleIdentifiersWithCompletion:]_block_invoke
+ ___NSArray0__struct
+ ___block_descriptor_40_e8_32r_e17_v16?0"NSArray"8lr32l8
+ ___block_descriptor_48_e8_32bs_e17_v16?0"NSError"8ls32l8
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
