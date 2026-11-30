## nsurlsessiond

> `/usr/libexec/nsurlsessiond`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__DATA_CONST.__got`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-3826.600.41.1.1
-  __TEXT.__text: 0x543d4
-  __TEXT.__auth_stubs: 0xd70
+3826.600.41.1.2
+  __TEXT.__text: 0x54b38
+  __TEXT.__auth_stubs: 0xdc0
   __TEXT.__delay_helper: 0x14c
-  __TEXT.__objc_stubs: 0x8200
+  __TEXT.__objc_stubs: 0x8240
   __TEXT.__objc_methlist: 0x25b4
   __TEXT.__const: 0x248
-  __TEXT.__gcc_except_tab: 0xb2c8
-  __TEXT.__objc_methname: 0x9f0e
+  __TEXT.__gcc_except_tab: 0xb3c8
+  __TEXT.__objc_methname: 0x9f48
   __TEXT.__objc_classname: 0x4d6
   __TEXT.__objc_methtype: 0x1d97
-  __TEXT.__cstring: 0x2f4e
-  __TEXT.__oslogstring: 0x9c94
-  __TEXT.__unwind_info: 0x1a50
-  __DATA_CONST.__auth_got: 0x6d0
+  __TEXT.__cstring: 0x3301
+  __TEXT.__oslogstring: 0x9e86
+  __TEXT.__unwind_info: 0x1a58
+  __DATA_CONST.__auth_got: 0x6f8
   __DATA_CONST.__got: 0x5a8
   __DATA_CONST.__auth_ptr: 0x8
-  __DATA_CONST.__const: 0x1318
-  __DATA_CONST.__cfstring: 0x15e0
+  __DATA_CONST.__const: 0x1530
+  __DATA_CONST.__cfstring: 0x1840
   __DATA_CONST.__objc_classlist: 0xd0
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0xd8

   __DATA_CONST.__objc_dictobj: 0x28
   __DATA_CONST.__objc_arrayobj: 0x18
   __DATA.__objc_const: 0x3950
-  __DATA.__objc_selrefs: 0x2570
+  __DATA.__objc_selrefs: 0x2580
   __DATA.__objc_ivar: 0x358
   __DATA.__objc_data: 0x820
   __DATA.__data: 0xa28

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
-  Functions: 865
-  Symbols:   407
-  CStrings:  2568
+  Functions: 866
+  Symbols:   412
+  CStrings:  2622
 
Symbols:
+ _SecTaskCopySigningIdentifier
+ _SecTaskCreateWithAuditToken
+ _SecTaskGetCodeSignStatus
+ _csops_audittoken
+ _strerror
CStrings:
+ "0x%08x (%@)"
+ "CS_ADHOC"
+ "CS_CHECK_EXPIRATION"
+ "CS_DATAVAULT_CONTROLLER"
+ "CS_DEBUGGED"
+ "CS_DEV_CODE"
+ "CS_ENFORCEMENT"
+ "CS_ENTITLEMENTS_VALIDATED"
+ "CS_EXEC_INHERIT_SIP"
+ "CS_EXEC_SET_ENFORCEMENT"
+ "CS_EXEC_SET_HARD"
+ "CS_EXEC_SET_KILL"
+ "CS_FORCED_LV"
+ "CS_GET_TASK_ALLOW"
+ "CS_HARD"
+ "CS_INSTALLER"
+ "CS_INVALID_ALLOWED"
+ "CS_KILL"
+ "CS_KILLED"
+ "CS_LINKER_SIGNED"
+ "CS_NO_UNTRUSTED_HELPERS"
+ "CS_NVRAM_UNRESTRICTED"
+ "CS_PLATFORM_BINARY"
+ "CS_PLATFORM_PATH"
+ "CS_REQUIRE_LV"
+ "CS_RESTRICT"
+ "CS_RUNTIME"
+ "CS_SIGNED"
+ "CS_VALID"
+ "CS_VALIDATION_CATEGORY_APP_STORE"
+ "CS_VALIDATION_CATEGORY_DEVELOPER_ID"
+ "CS_VALIDATION_CATEGORY_DEVELOPMENT"
+ "CS_VALIDATION_CATEGORY_ENTERPRISE"
+ "CS_VALIDATION_CATEGORY_INVALID"
+ "CS_VALIDATION_CATEGORY_LOCAL_SIGNING"
+ "CS_VALIDATION_CATEGORY_NONE"
+ "CS_VALIDATION_CATEGORY_OOPJIT"
+ "CS_VALIDATION_CATEGORY_PLATFORM"
+ "CS_VALIDATION_CATEGORY_ROSETTA"
+ "CS_VALIDATION_CATEGORY_TESTFLIGHT"
+ "Client %{public}@ (pid %d) validation category %{public}@, csFlags %{public}@"
+ "DoesSZExtractorConsumeExtractedData"
+ "Failed to create secure task to read identity tier. Treating client as unsigned"
+ "Failed to read validation category for %@, error: %s. Treating client as unsigned"
+ "HasSZExtractor"
+ "NDSession <%{public}@> Client tried to set an SZExtractor but is not a platform binary and is missing the %@ entitlement"
+ "NDSession <%{public}@> Client tried to set an SZExtractor via resume data but is not a platform binary and is missing the %@ entitlement"
+ "UNKNOWN(%u)"
+ "UNKNOWN(0x%08x)"
+ "_resumeDataByRemovingExtractor:"
+ "com.apple.private.nsurlsession.custom-extractor"
+ "componentsJoinedByString:"
+ "none"
+ "|"
```
