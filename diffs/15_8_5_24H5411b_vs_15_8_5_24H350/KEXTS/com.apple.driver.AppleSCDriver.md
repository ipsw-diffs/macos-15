## com.apple.driver.AppleSCDriver

> `com.apple.driver.AppleSCDriver`

```diff

 25.75.0.0.0
-  __TEXT.__cstring: 0x3ce7
-  __TEXT.__os_log: 0x6732
+  __TEXT.__cstring: 0x3db9
+  __TEXT.__os_log: 0x67dd
   __TEXT.__const: 0x110
-  __TEXT_EXEC.__text: 0x21cb8
+  __TEXT_EXEC.__text: 0x22048
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x1298
   __DATA.__common: 0x1b8

   __DATA_CONST.__kalloc_type: 0x3c0
   __DATA_CONST.__kalloc_var: 0xf0
   Functions: 518
-  Symbols:   1444
-  CStrings:  876
+  Symbols:   1449
+  CStrings:  888
 
Symbols:
+ __ZZ11ACE_Log_SetE11_os_log_fmt
+ __ZZ16ACE_Log_SetLevelE11_os_log_fmt
+ __ZZ17ACE_Log_PresetCfgE11_os_log_fmt
+ __ZZ17ACE_Log_PresetCfgE11_os_log_fmt_0
+ __ZZ17ACE_Log_UpdateCfgE11_os_log_fmt
Functions:
~ _ACE_Log_Set : 44 -> 256
~ _ACE_Log_SetLevel : 56 -> 268
~ _ACE_Log_UpdateCfg : 140 -> 340
~ _ACE_Log_SetCfg : 52 -> 56
~ __Z14ACE_Log_PresetPhj : 80 -> 112
~ _ACE_Log_PresetCfg : 328 -> 580
CStrings:
+ "%lld %d ACE %s: %s:%d %d 0x%llx"
+ "%lld %d ACE %s: %s:%d %d 0x%llx\n"
+ "%lld %d ACE %s: %s:%d %d 0x%x"
+ "%lld %d ACE %s: %s:%d %d 0x%x\n"
+ "%lld %d ACE %s: %s:%d %lld %lld %lld\n"
+ "%lld %d ACE %s: %s:%d %lld %lld %lld\n\n"
+ "%lld %d ACE %s: log id array exceeded %d"
+ "%lld %d ACE %s: log id array exceeded %d\n"
+ "17:00:05"
+ "17:00:07"
+ "17:00:23"
+ "ACE_Log_PresetCfg"
+ "ACE_Log_Set"
+ "ACE_Log_SetLevel"
+ "ACE_Log_UpdateCfg"
+ "Nov 20 2026"
- "19:49:43"
- "19:49:45"
- "19:49:57"
- "Dec 12 2026"
```
