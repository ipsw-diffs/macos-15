## RunningBoard

> `/System/Library/PrivateFrameworks/RunningBoard.framework/Versions/A/RunningBoard`

```diff

-961.100.17.700.1
-  __TEXT.__text: 0x84484
+961.100.17.0.0
+  __TEXT.__text: 0x84104
   __TEXT.__auth_stubs: 0x1310
   __TEXT.__objc_methlist: 0x5e94
   __TEXT.__const: 0x210
-  __TEXT.__cstring: 0x6a4b
-  __TEXT.__oslogstring: 0xb01e
+  __TEXT.__cstring: 0x6a35
+  __TEXT.__oslogstring: 0xafd7
   __TEXT.__gcc_except_tab: 0xc58
-  __TEXT.__unwind_info: 0x1a30
+  __TEXT.__unwind_info: 0x1a28
   __TEXT.__objc_classname: 0xee8
-  __TEXT.__objc_methname: 0xca60
+  __TEXT.__objc_methname: 0xc9e4
   __TEXT.__objc_methtype: 0x2c94
-  __TEXT.__objc_stubs: 0x97e0
-  __DATA_CONST.__got: 0x730
+  __TEXT.__objc_stubs: 0x97c0
+  __DATA_CONST.__got: 0x728
   __DATA_CONST.__const: 0x2c8
   __DATA_CONST.__objc_classlist: 0x360
   __DATA_CONST.__objc_catlist: 0x168
   __DATA_CONST.__objc_protolist: 0x190
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2b40
+  __DATA_CONST.__objc_selrefs: 0x2b30
   __DATA_CONST.__objc_superrefs: 0x288
   __DATA_CONST.__objc_arraydata: 0x688
   __AUTH_CONST.__auth_got: 0x998
   __AUTH_CONST.__const: 0x1cd0
-  __AUTH_CONST.__cfstring: 0x5840
+  __AUTH_CONST.__cfstring: 0x5820
   __AUTH_CONST.__objc_const: 0xd150
   __AUTH_CONST.__objc_intobj: 0x240
   __AUTH_CONST.__objc_dictobj: 0x398

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libsqlite3.dylib
   - /usr/lib/libtailspin.dylib
-  Functions: 2730
-  Symbols:   5888
-  CStrings:  4263
+  Functions: 2726
+  Symbols:   5885
+  CStrings:  4259
 
Symbols:
+ -[RBSLegacyAttribute _isOriginatorValidForContext:errorReason:]
+ -[RBSLegacyAttribute _isTargetValidForContext:errorReason:]
- -[RBConnectionClient _rbs_clientTrustedForAssertionErrorDetail]
- -[RBSLegacyAttribute _isOriginatorValidForContext:errorReason:redactForUntrustedClient:]
- -[RBSLegacyAttribute _isTargetValidForContext:errorReason:redactForUntrustedClient:]
- _RBSErrorRedactForUntrustedClientKey
- _objc_msgSend$rbs_errorRedactedForUntrustedClient
CStrings:
+ "_isOriginatorValidForContext:errorReason:"
- "Assertion acquisition failed: target process %{public}@ does not exist"
- "_isOriginatorValidForContext:errorReason:redactForUntrustedClient:"
- "_isTargetValidForContext:errorReason:redactForUntrustedClient:"
- "outRedact is required"
- "rbs_errorRedactedForUntrustedClient"
```
