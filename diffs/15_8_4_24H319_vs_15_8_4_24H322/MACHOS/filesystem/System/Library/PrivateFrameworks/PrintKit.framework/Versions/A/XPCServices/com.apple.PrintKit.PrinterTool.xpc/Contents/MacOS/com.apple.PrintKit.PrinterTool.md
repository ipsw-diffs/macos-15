## com.apple.PrintKit.PrinterTool

> `/System/Library/PrivateFrameworks/PrintKit.framework/Versions/A/XPCServices/com.apple.PrintKit.PrinterTool.xpc/Contents/MacOS/com.apple.PrintKit.PrinterTool`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-306.3.0.0.0
-  __TEXT.__text: 0x5f6e8
+306.4.0.0.0
+  __TEXT.__text: 0x5ef24
   __TEXT.__auth_stubs: 0x1470
-  __TEXT.__objc_stubs: 0x6280
-  __TEXT.__objc_methlist: 0x2c38
+  __TEXT.__objc_stubs: 0x6260
+  __TEXT.__objc_methlist: 0x2b98
   __TEXT.__const: 0x9c0
-  __TEXT.__gcc_except_tab: 0xaa9c
-  __TEXT.__oslogstring: 0x3bd4
-  __TEXT.__cstring: 0x8d9d
-  __TEXT.__objc_methname: 0x6402
+  __TEXT.__gcc_except_tab: 0xa990
+  __TEXT.__oslogstring: 0x3bf2
+  __TEXT.__cstring: 0x8ce8
+  __TEXT.__objc_methname: 0x637d
   __TEXT.__objc_classname: 0x462
-  __TEXT.__objc_methtype: 0x1eb9
+  __TEXT.__objc_methtype: 0x1e90
   __TEXT.__ustring: 0x66
-  __TEXT.__unwind_info: 0x2b38
+  __TEXT.__unwind_info: 0x2ac8
   __DATA_CONST.__auth_got: 0xa50
-  __DATA_CONST.__got: 0x4d8
+  __DATA_CONST.__got: 0x518
   __DATA_CONST.__auth_ptr: 0x10
-  __DATA_CONST.__const: 0xecd0
-  __DATA_CONST.__cfstring: 0xe880
+  __DATA_CONST.__const: 0xeca0
+  __DATA_CONST.__cfstring: 0xe7e0
   __DATA_CONST.__objc_classlist: 0x168
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x70

   __DATA_CONST.__objc_arrayobj: 0x120
   __DATA_CONST.__objc_dictobj: 0xa0
   __DATA_CONST.__objc_intobj: 0xfc0
-  __DATA.__objc_const: 0x51d0
-  __DATA.__objc_selrefs: 0x1ca8
+  __DATA.__objc_const: 0x51a0
+  __DATA.__objc_selrefs: 0x1c80
   __DATA.__objc_ivar: 0x394
   __DATA.__objc_data: 0xe10
   __DATA.__data: 0x3048

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1569
-  Symbols:   826
-  CStrings:  3962
+  Functions: 1557
+  Symbols:   833
+  CStrings:  3952
 
Symbols:
+ _PKPrinterCustomLocationKey
+ _PKPrinterCustomNameKey
+ _PKiCloudCommandKey
+ _PKiCloudPrinterInfoKey
+ _PKiCloudPrinterNewInfo
+ _PKiCloudPrinterNewInfoKey
+ _PKiCloudPrintersKey
+ _PrinterTooliCloudPrintersChangedNotification
+ __Z27liteUpdateiCloudPrinterInfoP12NSDictionaryP8NSObjectP8NSString
- __Z31liteUpdateiCloudPrinterLocationP12NSDictionaryP8NSString
- __Z34liteUpdateiCloudPrinterDisplayNameP12NSDictionaryP8NSString
CStrings:
+ "iCloudPrintingCommand:"
+ "iCloudPrintingCommand:withCompletionHandler:"
+ "logiCloudPrintersReply"
+ "removePrinterFromiCloudWithInfo"
+ "updateiCloudPrinter:newInfo:newInfoKey:"
+ "updateiCloudPrinterInfo"
+ "v32@0:8@\"NSDictionary\"16@?<v@?@\"NSArray\">24"
- " (on '%@')"
- "%@ UUID:%@%@"
- "**************************      %@"
- "************************** log_iCloudPrinters numPrinters:%ld, Network '%@'"
- "com.apple.printerTool.iCloud-printers-changed"
- "getiCloudPrintersReply:"
- "logiCloudPrinters"
- "logiCloudPrintersReply:"
- "setiCloudPrinters:"
- "updateiCloudPrinter:newDisplayName:"
- "updateiCloudPrinter:newLocation:"
- "updateiCloudPrinterDisplayName"
- "updateiCloudPrinterDisplayName:newDisplayName:"
- "updateiCloudPrinterLocation:newLocation:"
- "v24@0:8@\"NSArray\"16"
- "v24@0:8@?<v@?@\"NSArray\">16"
- "v32@0:8@\"NSDictionary\"16@\"NSString\"24"
```
