## Const.bundle

> `/System/Library/Perl/Extras/5.34/darwin-thread-multi-2level/auto/ModPerl/Const/Const.bundle`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA.__data`

```diff

 117.0.0.0.0
-  __TEXT.__text: 0x3d64
-  __TEXT.__auth_stubs: 0x100
+  __TEXT.__text: 0x3d98
+  __TEXT.__auth_stubs: 0x110
   __TEXT.__cstring: 0x1b84
   __TEXT.__unwind_info: 0x78
-  __DATA_CONST.__auth_got: 0x80
+  __DATA_CONST.__auth_got: 0x88
+  __DATA_CONST.__got: 0x8
   __DATA.__data: 0xfa0
   - /usr/lib/libSystem.B.dylib
   Functions: 11
-  Symbols:   27
+  Symbols:   29
   CStrings:  513
 
Symbols:
+ ___stack_chk_fail
+ ___stack_chk_guard
Functions:
~ _XS_modperl_const_compile : 1176 -> 1228
```
