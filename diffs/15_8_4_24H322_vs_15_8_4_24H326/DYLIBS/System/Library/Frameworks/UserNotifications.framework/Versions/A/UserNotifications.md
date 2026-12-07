## UserNotifications

> `/System/Library/Frameworks/UserNotifications.framework/Versions/A/UserNotifications`

```diff

 579.6.4.100.0
-  __TEXT.__text: 0x32904
+  __TEXT.__text: 0x32f50
   __TEXT.__auth_stubs: 0x4b0
-  __TEXT.__objc_methlist: 0x33f8
+  __TEXT.__objc_methlist: 0x3450
   __TEXT.__cstring: 0x323a
   __TEXT.__const: 0xd0
   __TEXT.__oslogstring: 0x1f85
   __TEXT.__gcc_except_tab: 0x220
   __TEXT.__dlopen_cstrs: 0x8a
-  __TEXT.__unwind_info: 0xc30
-  __TEXT.__objc_classname: 0x8e5
-  __TEXT.__objc_methname: 0x92f6
+  __TEXT.__unwind_info: 0xc50
+  __TEXT.__objc_classname: 0x8f8
+  __TEXT.__objc_methname: 0x93aa
   __TEXT.__objc_methtype: 0x1257
-  __TEXT.__objc_stubs: 0x4e60
+  __TEXT.__objc_stubs: 0x4f20
   __DATA_CONST.__got: 0x390
   __DATA_CONST.__const: 0x318
   __DATA_CONST.__objc_classlist: 0x180
   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0x98
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1b68
+  __DATA_CONST.__objc_selrefs: 0x1ba0
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x118
   __AUTH_CONST.__auth_got: 0x268

   - /System/Library/PrivateFrameworks/SoftLinking.framework/Versions/A/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1280
-  Symbols:   2752
-  CStrings:  1963
+  Functions: 1286
+  Symbols:   2764
+  CStrings:  1971
 
Symbols:
+ -[UNNotification(ClientSanitization) clientSanitizedNotification]
+ -[UNNotificationContent(ClientSanitization) clientSanitizedContent]
+ -[UNNotificationRequest(ClientSanitization) clientSanitizedRequest]
+ -[_UNNotificationCommunicationContext(ClientSanitization) clientSanitizedCommunicationContext]
+ -[_UNNotificationContact(ClientSanitization) clientSanitizedContact]
+ -[_UNNotificationContact(ClientSanitization) hasResolvedContactProperties]
+ __OBJC_$_CLASS_METHODS__UNNotificationContact(Private|ClientSanitization|UserNotifications_INPerson)
+ __OBJC_$_INSTANCE_METHODS_UNNotification(ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS_UNNotificationContent(UserNotifications_INSendMessageIntent|UserNotifications_UNNotificationAttributedMessageContext|UserNotifications_INStartCallIntentIntent|UserNotifications_INStartCallIntentIntent|ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS_UNNotificationRequest(ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS__UNNotificationCommunicationContext(ClientSanitization|DEPRECATED)
+ __OBJC_$_INSTANCE_METHODS__UNNotificationContact(Private|ClientSanitization|UserNotifications_INPerson)
+ _objc_msgSend$clientSanitizedCommunicationContext
+ _objc_msgSend$clientSanitizedContact
+ _objc_msgSend$clientSanitizedContent
+ _objc_msgSend$clientSanitizedRequest
+ _objc_msgSend$hasResolvedContactProperties
+ _objc_msgSend$initWithCapacity:
- __OBJC_$_CLASS_METHODS__UNNotificationContact(Private|UserNotifications_INPerson)
- __OBJC_$_INSTANCE_METHODS_UNNotification
- __OBJC_$_INSTANCE_METHODS_UNNotificationContent(UserNotifications_INSendMessageIntent|UserNotifications_UNNotificationAttributedMessageContext|UserNotifications_INStartCallIntentIntent|UserNotifications_INStartCallIntentIntent)
- __OBJC_$_INSTANCE_METHODS_UNNotificationRequest
- __OBJC_$_INSTANCE_METHODS__UNNotificationCommunicationContext(DEPRECATED)
- __OBJC_$_INSTANCE_METHODS__UNNotificationContact(Private|UserNotifications_INPerson)
CStrings:
+ "ClientSanitization"
+ "clientSanitizedCommunicationContext"
+ "clientSanitizedContact"
+ "clientSanitizedContent"
+ "clientSanitizedNotification"
+ "clientSanitizedRequest"
+ "hasResolvedContactProperties"
+ "initWithCapacity:"
```
