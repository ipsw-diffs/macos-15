## AVConference

> `/System/Library/PrivateFrameworks/AVConference.framework/Versions/A/AVConference`

```diff

 2125.2.105.3.0
-  __TEXT.__text: 0x6c2d04
+  __TEXT.__text: 0x6c2d28
   __TEXT.__auth_stubs: 0x4f00
   __TEXT.__objc_methlist: 0x30858
   __TEXT.__const: 0x138b0
   __TEXT.__cstring: 0x7dd40
-  __TEXT.__oslogstring: 0xf7dc4
+  __TEXT.__oslogstring: 0xf7dcc
   __TEXT.__gcc_except_tab: 0x2a60
   __TEXT.__ustring: 0x144
   __TEXT.__unwind_info: 0xefa8
   __TEXT.__objc_classname: 0x47b9
   __TEXT.__objc_methname: 0x71562
   __TEXT.__objc_methtype: 0x244c4
-  __TEXT.__objc_stubs: 0x46c60
+  __TEXT.__objc_stubs: 0x46ca0
   __DATA_CONST.__got: 0x1508
   __DATA_CONST.__const: 0x3178
   __DATA_CONST.__objc_classlist: 0x1170

   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
   Functions: 28467
-  Symbols:   44153
+  Symbols:   44155
   CStrings:  46353
 
Symbols:
+ _objc_msgSend$setupLocalABTestSwitches
+ _objc_msgSend$setupLocalOnOffSwitches
Functions:
~ -[VCSwitchManager initializeLocalSwitches] : 472 -> 508
CStrings:
+ " [%s] %s:%d SwitchManager: A/B testing turned off - using master local switch: %08X"
- " [%s] %s:%d SwitchManager: Non-seed build - using master local switch: %08X"
```
