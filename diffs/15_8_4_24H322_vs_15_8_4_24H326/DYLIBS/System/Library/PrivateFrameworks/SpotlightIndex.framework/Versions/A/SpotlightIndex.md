## SpotlightIndex

> `/System/Library/PrivateFrameworks/SpotlightIndex.framework/Versions/A/SpotlightIndex`

```diff

 2333.57.1.14.0
-  __TEXT.__text: 0x45f770
+  __TEXT.__text: 0x45fc34
   __TEXT.__auth_stubs: 0x3840
   __TEXT.__objc_methlist: 0x20
   __TEXT.__const: 0xa3df
-  __TEXT.__cstring: 0x2f556
+  __TEXT.__cstring: 0x2f5aa
   __TEXT.__gcc_except_tab: 0x3e60
-  __TEXT.__oslogstring: 0x204d8
+  __TEXT.__oslogstring: 0x2052c
   __TEXT.__ustring: 0x1e4
   __TEXT.__dlopen_cstrs: 0x150
   __TEXT.__dof_mds: 0x29b
-  __TEXT.__unwind_info: 0x5a78
+  __TEXT.__unwind_info: 0x5a80
   __TEXT.__eh_frame: 0xf0
   __TEXT.__objc_classname: 0x28
   __TEXT.__objc_methname: 0x678

   __DATA_CONST.__objc_arraydata: 0x100
   __AUTH_CONST.__auth_got: 0x1c30
   __AUTH_CONST.__const: 0xb938
-  __AUTH_CONST.__cfstring: 0xec80
+  __AUTH_CONST.__cfstring: 0xeca0
   __AUTH_CONST.__objc_const: 0x1c8
   __AUTH_CONST.__objc_doubleobj: 0xd0
   __AUTH_CONST.__objc_dictobj: 0x50

   - /usr/lib/libicucore.A.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 7120
-  Symbols:   10089
-  CStrings:  9476
+  Functions: 7122
+  Symbols:   10091
+  CStrings:  9480
 
Symbols:
+ GCC_except_table6124
+ GCC_except_table6125
+ GCC_except_table6412
+ GCC_except_table6415
+ GCC_except_table6416
+ _SIQueryAddResultGeneratorFromGroups
+ _SIQueryDecorateMergedNode
- GCC_except_table6121
- GCC_except_table6122
- GCC_except_table6408
- GCC_except_table6409
- GCC_except_table6414
Functions:
~ _SIQueryCreateWithItemsAndCompletionString : 208 -> 216
~ _SIQueryCreateWithItemsAndCompletionStringWithCurrentTime : 204 -> 212
~ _initQuery : 6316 -> 6344
~ _preprocessQuery : 544 -> 548
~ _finishRegisterQuery : 9352 -> 9668
~ __splitAndGroupBySource : 1448 -> 1452
~ _createNodeFromScopes : 824 -> 820
~ _SIQueryCreate : 200 -> 208
~ _addNodeForCPath : 396 -> 392
~ _makeORNode : 568 -> 344
~ _SIQueryAddResultGenerator : 608 -> 604
+ _SIQueryAddResultGeneratorFromGroups
~ _SIQueryCreateWithItems : 212 -> 220
~ _SIQueryCreateWithItemsAndCompletionStringWithWeights : 212 -> 220
~ _SIQueryCreateWithItemsAndCompletionStringWithWeightsForCurrentTime : 208 -> 216
+ _SIQueryDecorateMergedNode
~ _processScopes : 1812 -> 1792
CStrings:
+ "%s:%d: Dropped malformed or oversized generator groups"
+ "Dropped malformed or oversized generator groups"
+ "Rejected generator member %@"
+ "SIQueryAddResultGeneratorFromGroups"
```
