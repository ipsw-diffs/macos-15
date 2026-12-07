## securityd

> `/usr/sbin/securityd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__dof_security_`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-61439.140.12.709.1
-  __TEXT.__text: 0x6b45c
-  __TEXT.__auth_stubs: 0x18d0
+61439.140.12.709.2
+  __TEXT.__text: 0x6ba7c
+  __TEXT.__auth_stubs: 0x1900
   __TEXT.__objc_stubs: 0x220
   __TEXT.__init_offsets: 0x14
   __TEXT.__objc_methlist: 0x20
   __TEXT.__const: 0x250f
-  __TEXT.__gcc_except_tab: 0x7de8
-  __TEXT.__cstring: 0x1bc4
-  __TEXT.__oslogstring: 0x41d9
+  __TEXT.__gcc_except_tab: 0x7e68
+  __TEXT.__cstring: 0x1c1a
+  __TEXT.__oslogstring: 0x42b3
   __TEXT.__dlopen_cstrs: 0x66
   __TEXT.__objc_classname: 0x19
   __TEXT.__objc_methtype: 0x65
   __TEXT.__objc_methname: 0x180
   __TEXT.__dof_security_: 0x466
-  __TEXT.__unwind_info: 0x2568
-  __DATA_CONST.__auth_got: 0xc80
+  __TEXT.__unwind_info: 0x2580
+  __DATA_CONST.__auth_got: 0xc98
   __DATA_CONST.__got: 0x220
   __DATA_CONST.__auth_ptr: 0x20
   __DATA_CONST.__const: 0x7400
-  __DATA_CONST.__cfstring: 0x680
+  __DATA_CONST.__cfstring: 0x6a0
   __DATA_CONST.__objc_protolist: 0x8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8

   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libxar.1.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1702
-  Symbols:   473
-  CStrings:  770
+  Functions: 1704
+  Symbols:   476
+  CStrings:  778
 
Symbols:
+ _SecCoreAnalyticsSendLegacyKeychainEntitlementRejectedEvent
+ _SecTaskCopyValueForEntitlement
+ _SecTaskCreateWithAuditToken
CStrings:
+ "Extraction requested for %s"
+ "Rejecting client(%s) due to lack of entitlement: '%@'"
+ "checking entitlements of %s"
+ "com.apple.private.securityd.keychain-master-key-extraction"
+ "extractMasterKey"
+ "securityd"
+ "securityd: error getting entitlement value: client(%s): %@"
+ "securityd: no SecTask for client(%s); denying %@"
```
