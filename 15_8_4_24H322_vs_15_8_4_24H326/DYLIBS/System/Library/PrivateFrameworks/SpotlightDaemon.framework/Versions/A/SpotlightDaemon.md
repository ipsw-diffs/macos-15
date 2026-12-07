## SpotlightDaemon

> `/System/Library/PrivateFrameworks/SpotlightDaemon.framework/Versions/A/SpotlightDaemon`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_classname`

```diff

 2333.57.1.14.0
-  __TEXT.__text: 0xa79a4
-  __TEXT.__auth_stubs: 0x1bd0
-  __TEXT.__objc_methlist: 0x3e8c
+  __TEXT.__text: 0xa7ff0
+  __TEXT.__auth_stubs: 0x1bf0
+  __TEXT.__objc_methlist: 0x3eac
   __TEXT.__const: 0x350
-  __TEXT.__cstring: 0x7a69
-  __TEXT.__oslogstring: 0x8dca
+  __TEXT.__cstring: 0x7a76
+  __TEXT.__oslogstring: 0x8e85
   __TEXT.__gcc_except_tab: 0x3d64
   __TEXT.__unwind_info: 0x2068
   __TEXT.__objc_classname: 0x46a
-  __TEXT.__objc_methname: 0xd05d
+  __TEXT.__objc_methname: 0xd110
   __TEXT.__objc_methtype: 0x227a
-  __TEXT.__objc_stubs: 0xa860
+  __TEXT.__objc_stubs: 0xa8c0
   __DATA_CONST.__got: 0x938
-  __DATA_CONST.__const: 0x4a8
+  __DATA_CONST.__const: 0x4c8
   __DATA_CONST.__objc_classlist: 0x150
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x3168
+  __DATA_CONST.__objc_selrefs: 0x3180
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0xf8
   __DATA_CONST.__objc_arraydata: 0x380
-  __AUTH_CONST.__auth_got: 0xe00
+  __AUTH_CONST.__auth_got: 0xe10
   __AUTH_CONST.__const: 0x4798
-  __AUTH_CONST.__cfstring: 0x6a00
-  __AUTH_CONST.__objc_const: 0x5320
+  __AUTH_CONST.__cfstring: 0x69c0
+  __AUTH_CONST.__objc_const: 0x5370
   __AUTH_CONST.__objc_arrayobj: 0x2a0
   __AUTH_CONST.__objc_intobj: 0x120
   __AUTH_CONST.__objc_dictobj: 0x78
   __AUTH.__objc_data: 0x5f0
-  __DATA.__objc_ivar: 0x3d8
+  __DATA.__objc_ivar: 0x3e0
   __DATA.__data: 0xb30
   __DATA.__bss: 0x3f8
   __DATA.__common: 0x10

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libutil.dylib
-  Functions: 2676
-  Symbols:   5354
-  CStrings:  4393
+  Functions: 2681
+  Symbols:   5366
+  CStrings:  4408
 
Symbols:
+ -[SDConnectionConfiguration mayUseSupplementalQueryFields]
+ -[SDConnectionConfiguration platformBinary]
+ -[SDConnectionConfiguration shouldLogSupplementalQueryFieldRejection]
+ -[SPCoreSpotlightTask _makeAdditionalQueryGroupsForQueryContext:]
+ -[SPCoreSpotlightTask _makeInstantAnswersQueryGroupsForQueryContext:]
+ GCC_except_table51
+ GCC_except_table53
+ GCC_except_table55
+ GCC_except_table60
+ GCC_except_table63
+ GCC_except_table66
+ GCC_except_table74
+ GCC_except_table81
+ GCC_except_table99
+ _OBJC_IVAR_$_SDConnectionConfiguration._platformBinary
+ _OBJC_IVAR_$_SDConnectionConfiguration._supplementalQueryFieldRejectionLogged
+ _SecTaskGetCodeSignStatus
+ _bundleIDsOutsideScope
+ _csops_audittoken
+ _objc_msgSend$_makeAdditionalQueryGroupsForQueryContext:
+ _objc_msgSend$_makeInstantAnswersQueryGroupsForQueryContext:
+ _objc_msgSend$initWithXPCDictionary:decodeOptions:
+ _objc_msgSend$mayUseSupplementalQueryFields
+ _objc_msgSend$platformBinary
+ _objc_msgSend$shouldLogSupplementalQueryFieldRejection
- -[SPCoreSpotlightTask _makeAdditionalQueryStringForQueryContext:]
- -[SPCoreSpotlightTask _makeInstantAnswersQueryStringForQueryContext:]
- GCC_except_table50
- GCC_except_table52
- GCC_except_table54
- GCC_except_table59
- GCC_except_table62
- GCC_except_table64
- GCC_except_table80
- GCC_except_table97
- _objc_msgSend$_makeAdditionalQueryStringForQueryContext:
- _objc_msgSend$_makeInstantAnswersQueryStringForQueryContext:
- _objc_msgSend$initWithXPCDictionary:
CStrings:
+ "Client %@ sent a query without a context dictionary"
+ "Ignoring search allowed-bundleIDs/allow-mail entitlements from %s client %@ (pid %d)"
+ "Ignoring supplemental query fields from client %@"
+ "TB,R,N,V_platformBinary"
+ "_makeAdditionalQueryGroupsForQueryContext:"
+ "_makeInstantAnswersQueryGroupsForQueryContext:"
+ "_platformBinary"
+ "_supplementalQueryFieldRejectionLogged"
+ "abi"
+ "ad-hoc"
+ "aq"
+ "developer-id"
+ "development"
+ "iab"
+ "iaq"
+ "initWithXPCDictionary:decodeOptions:"
+ "mayUseSupplementalQueryFields"
+ "platformBinary"
+ "self-signed"
+ "shouldLogSupplementalQueryFieldRejection"
- "((%@) && (%@ == \"%@\") && (%@))"
- "((%@) && (%@))"
- "_makeAdditionalQueryStringForQueryContext:"
- "_makeInstantAnswersQueryStringForQueryContext:"
- "initWithXPCDictionary:"
```
