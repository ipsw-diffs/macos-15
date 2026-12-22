## MPM.bundle

> `/System/Library/Perl/Extras/5.34/darwin-thread-multi-2level/auto/Apache2/MPM/MPM.bundle`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`

```diff

 117.0.0.0.0
-  __TEXT.__text: 0x1e0
-  __TEXT.__auth_stubs: 0xb0
+  __TEXT.__text: 0x23c
+  __TEXT.__auth_stubs: 0xc0
   __TEXT.__cstring: 0x69
   __TEXT.__unwind_info: 0x60
-  __DATA_CONST.__auth_got: 0x58
+  __DATA_CONST.__auth_got: 0x60
+  __DATA_CONST.__got: 0x8
   - /usr/lib/libSystem.B.dylib
   Functions: 2
-  Symbols:   13
+  Symbols:   15
   CStrings:  7
 
Symbols:
+ ___stack_chk_fail
+ ___stack_chk_guard
Functions:
~ _boot_Apache2__MPM : 256 -> 300
~ sub_4e0 -> sub_55c : 224 -> 272
```
