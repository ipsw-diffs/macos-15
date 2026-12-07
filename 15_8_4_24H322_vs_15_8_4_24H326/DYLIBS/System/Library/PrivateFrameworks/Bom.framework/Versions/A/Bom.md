## Bom

> `/System/Library/PrivateFrameworks/Bom.framework/Versions/A/Bom`

```diff

 269.6.0.0.0
-  __TEXT.__text: 0x5d248
+  __TEXT.__text: 0x5d64c
   __TEXT.__auth_stubs: 0x1990
-  __TEXT.__cstring: 0x13387
+  __TEXT.__cstring: 0x133b0
   __TEXT.__const: 0x14f8
   __TEXT.__oslogstring: 0x108c
   __TEXT.__unwind_info: 0xb30

   - /usr/lib/libarchive.2.dylib
   - /usr/lib/libbz2.1.0.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1076
-  Symbols:   1549
-  CStrings:  2406
+  Functions: 1078
+  Symbols:   1551
+  CStrings:  2407
 
Symbols:
+ __verifyPathIsEncapsulated
+ _path_is_within_root
Functions:
~ __BOMFileDirectRead : 948 -> 968
~ _BOMPKZipReadLocalHeader : 1092 -> 1108
~ __checkForDestinationConflict : 696 -> 864
~ _BOMPKZipReadCentralHeader : 708 -> 728
~ _parse_entry_pkzip : 5328 -> 5444
~ _create_entry_filesystem : 6908 -> 7164
+ _path_is_within_root
~ _BOMBomHLIndexGet : 236 -> 276
~ __BOMCopierCopyFromPKZip : 2440 -> 2416
+ __verifyPathIsEncapsulated
~ __copyDataFork : 6628 -> 6476
~ _BOMCPIOReadHeader : 568 -> 580
~ _BOMCPIOSeek : 260 -> 264
~ _parse_copier_options : 12292 -> 12332
CStrings:
+ "Nov 20 2026"
+ "PKZip file name contains an embedded NUL"
- "Nov  8 2026"
```
