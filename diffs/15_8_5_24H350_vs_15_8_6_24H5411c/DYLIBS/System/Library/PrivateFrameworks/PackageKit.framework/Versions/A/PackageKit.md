## PackageKit

> `/System/Library/PrivateFrameworks/PackageKit.framework/Versions/A/PackageKit`

```diff

-1474.140.7.708.4
-  __TEXT.__text: 0x88318
+1474.140.7.709.1
+  __TEXT.__text: 0x8840c
   __TEXT.__auth_stubs: 0x2130
   __TEXT.__objc_methlist: 0x788c
   __TEXT.__const: 0x340
-  __TEXT.__cstring: 0x11ed1
+  __TEXT.__cstring: 0x11f94
   __TEXT.__constg_swiftt: 0x188
   __TEXT.__swift5_typeref: 0x7c
   __TEXT.__swift5_reflstr: 0x21

   __TEXT.__gcc_except_tab: 0x1558
   __TEXT.__oslogstring: 0x19
   __TEXT.__dof_PackageKi: 0x1ba4
-  __TEXT.__unwind_info: 0x20a8
+  __TEXT.__unwind_info: 0x20a0
   __TEXT.__eh_frame: 0x40
   __TEXT.__objc_classname: 0x1091
   __TEXT.__objc_methname: 0x11f0e

   - /usr/lib/swift/libswift_time.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 2815
-  Symbols:   7402
-  CStrings:  5456
+  Functions: 2816
+  Symbols:   7403
+  CStrings:  5458
 
Symbols:
+ _PKSIPCurrentProcessHasInstallerFlag
Functions:
~ -[PKInstallRequest encodeWithCoder:] : 1144 -> 1168
~ -[PKInstallRequest initWithCoder:] : 1868 -> 1900
+ _PKSIPCurrentProcessHasInstallerFlag
~ -[PKRunPackageScriptInstallOperation _runPackageScript:packageSpecifier:component:scriptName:error:] : 1808 -> 1848
CStrings:
+ "PackageKit: Cannot determine if the current process holds CS_INSTALLER. csops() failed. %s"
+ "PackageKit: Recursive install request in a CS_INSTALLER process; not running script as a child process."
```
