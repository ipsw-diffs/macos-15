## PrintKit

> `/System/Library/PrivateFrameworks/PrintKit.framework/Versions/A/PrintKit`

```diff

-306.3.0.0.0
-  __TEXT.__text: 0x4d3d4
+306.4.0.0.0
+  __TEXT.__text: 0x4d594
   __TEXT.__auth_stubs: 0x8d0
-  __TEXT.__objc_methlist: 0x3020
+  __TEXT.__objc_methlist: 0x2fe8
   __TEXT.__const: 0x438
-  __TEXT.__gcc_except_tab: 0x8eb0
-  __TEXT.__cstring: 0x7a12
+  __TEXT.__gcc_except_tab: 0x8eec
+  __TEXT.__cstring: 0x7aea
   __TEXT.__oslogstring: 0xf03
   __TEXT.__unwind_info: 0x2bf0
   __TEXT.__objc_classname: 0x467
-  __TEXT.__objc_methname: 0x6516
-  __TEXT.__objc_methtype: 0xff5
-  __TEXT.__objc_stubs: 0x5060
+  __TEXT.__objc_methname: 0x653b
+  __TEXT.__objc_methtype: 0xfcc
+  __TEXT.__objc_stubs: 0x5040
   __DATA_CONST.__got: 0x258
-  __DATA_CONST.__const: 0xcda8
+  __DATA_CONST.__const: 0xcde8
   __DATA_CONST.__objc_classlist: 0x188
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arraydata: 0x6190
   __AUTH_CONST.__auth_got: 0x480
   __AUTH_CONST.__const: 0x21e8
-  __AUTH_CONST.__cfstring: 0xd880
-  __AUTH_CONST.__objc_const: 0x53b8
+  __AUTH_CONST.__cfstring: 0xd940
+  __AUTH_CONST.__objc_const: 0x5388
+  __AUTH_CONST.__objc_intobj: 0x13f8
   __AUTH_CONST.__objc_dictobj: 0xf0
-  __AUTH_CONST.__objc_intobj: 0x1350
   __AUTH_CONST.__objc_arrayobj: 0x228
   __AUTH.__objc_data: 0xf50
   __AUTH.__data: 0x8

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1563
-  Symbols:   3586
-  CStrings:  3410
+  Functions: 1564
+  Symbols:   3594
+  CStrings:  3414
 
Symbols:
+ +[PKDefaults updateiCloudPrinterCustomLocation:customLocation:]
+ +[PKDefaults updateiCloudPrinterCustomName:customName:]
+ -[PKPrinterTool_Client logiCloudPrintersWithCompletionHandler:]
+ -[PKPrinterTool_Client updateiCloudPrinter:withInfo:forInfoKey:]
+ _PKPrinterCustomLocationKey
+ _PKPrinterCustomNameKey
+ _PKiCloudCommandKey
+ _PKiCloudPrinterInfoKey
+ _PKiCloudPrinterNewInfo
+ _PKiCloudPrinterNewInfoKey
+ _PKiCloudPrintersKey
+ _PrinterTooliCloudPrintersChangedNotification
+ ___63-[PKPrinterTool_Client logiCloudPrintersWithCompletionHandler:]_block_invoke
+ _objc_msgSend$dictionaryWithObject:forKey:
+ _objc_msgSend$iCloudPrintingCommand:
+ _objc_msgSend$iCloudPrintingCommand:withCompletionHandler:
+ _objc_msgSend$updateiCloudPrinter:withInfo:forInfoKey:
+ _objc_msgSend$updateiCloudPrinterCustomLocation:customLocation:
+ _objc_msgSend$updateiCloudPrinterCustomName:customName:
- -[PKPrinterTool_Client logiCloudPrintersCompletionHandler:]
- -[PKPrinterTool_Client updateiCloudPrinterDisplayName:newDisplayName:]
- -[PKPrinterTool_Client updateiCloudPrinterLocation:location:]
- ___59-[PKPrinterTool_Client logiCloudPrintersCompletionHandler:]_block_invoke
- _objc_msgSend$addPrinterToiCloudWithInfo:
- _objc_msgSend$getiCloudPrintersReply:
- _objc_msgSend$logiCloudPrintersReply:
- _objc_msgSend$removePrinterFromiCloudWithInfo:
- _objc_msgSend$updateiCloudPrinterDisplayName:newDisplayName:
- _objc_msgSend$updateiCloudPrinterLocation:location:
- _objc_msgSend$updateiCloudPrinterLocation:newLocation:
CStrings:
+ "com.apple.printkit.icloud-command"
+ "com.apple.printkit.icloud-printer-info"
+ "com.apple.printkit.icloud-printers"
+ "com.apple.printkit.new-icloud-info"
+ "com.apple.printkit.new-icloud-info-key"
+ "com.apple.printkit.printer-custom-location"
+ "com.apple.printkit.printer-custom-name"
+ "dictionaryWithObject:forKey:"
+ "iCloudPrintingCommand:"
+ "iCloudPrintingCommand:withCompletionHandler:"
+ "logiCloudPrintersWithCompletionHandler:"
+ "updateiCloudPrinter:withInfo:forInfoKey:"
+ "updateiCloudPrinterCustomLocation:customLocation:"
+ "updateiCloudPrinterCustomName:customName:"
+ "v32@0:8@\"NSDictionary\"16@?<v@?@\"NSArray\">24"
- "PRINTERTOOL_ICLOUDPRINTERS_CHANGED_NOTIFICATION"
- "addPrinterToiCloudWithInfo:"
- "getiCloudPrintersReply:"
- "logiCloudPrintersCompletionHandler:"
- "logiCloudPrintersReply:"
- "removePrinterFromiCloudWithInfo:"
- "updateiCloudPrinterDisplayName:newDisplayName:"
- "updateiCloudPrinterLocation:newLocation:"
- "v24@0:8@\"NSArray\"16"
- "v24@0:8@?<v@?@\"NSArray\">16"
- "v32@0:8@\"NSDictionary\"16@\"NSString\"24"
```
