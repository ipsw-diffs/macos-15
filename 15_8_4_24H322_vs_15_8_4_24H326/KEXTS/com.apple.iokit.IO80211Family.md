## com.apple.iokit.IO80211Family

> `com.apple.iokit.IO80211Family`

```diff

 1485.19.0.0.0
   __TEXT.__const: 0x12f40
   __TEXT.__os_log: 0x9539
-  __TEXT.__cstring: 0x8c821
-  __TEXT_EXEC.__text: 0x2582cc
+  __TEXT.__cstring: 0x8c883
+  __TEXT_EXEC.__text: 0x2583e4
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x5100
   __DATA.__common: 0x4838

   __DATA_CONST.__kalloc_var: 0x7d0
   Functions: 12204
   Symbols:   16064
-  CStrings:  13775
+  CStrings:  13777
 
Functions:
~ __ZN23IO80211VirtualInterface11bpfTapInputEP6__mbufjPvm : 580 -> 860
~ __ZN23IO80211VirtualInterface11bpfTapInputEP13IO80211BufferjPvm -> __ZN23IO80211VirtualInterface8logDebugEyPKcz : 280 -> 128
~ __ZN23IO80211VirtualInterface12sendToBpfTapEP13IO80211BufferjPvm -> __ZN23IO80211VirtualInterface11bpfTapInputEP13IO80211BufferjPvm : 480 -> 280
~ __ZN23IO80211VirtualInterface24peerToPeerConfigureIfnetEv -> __ZN23IO80211VirtualInterface12sendToBpfTapEP13IO80211BufferjPvm : 488 -> 480
~ __ZN23IO80211VirtualInterface14configureIfnetEv -> __ZN23IO80211VirtualInterface24peerToPeerConfigureIfnetEv : 364 -> 488
~ __ZN23IO80211VirtualInterface16dequeueTxPacketsEP15TxPacketRequest -> __ZN23IO80211VirtualInterface14configureIfnetEv : 220 -> 364
~ __ZN23IO80211VirtualInterface35storeProcessNameAndIoctlInformationEm -> __ZN23IO80211VirtualInterface16dequeueTxPacketsEP15TxPacketRequest : 1076 -> 220
~ __ZN23IO80211VirtualInterface17storeIoctlInArrayEP7OSArrayP8OSNumber -> __ZN23IO80211VirtualInterface35storeProcessNameAndIoctlInformationEm : 388 -> 1076
~ __ZN23IO80211VirtualInterface8logDebugEyPKcz -> __ZN23IO80211VirtualInterface17storeIoctlInArrayEP7OSArrayP8OSNumber : 128 -> 388
CStrings:
+ "%s::%s dropping oversized mbuf chain (aflen %zu + mbuf_len %zu exceeds capacity %zu)\n"
+ "Nov 20 2026 14:59:04"
+ "bpfTapInput"
- "Nov 17 2026 20:56:56"
```
