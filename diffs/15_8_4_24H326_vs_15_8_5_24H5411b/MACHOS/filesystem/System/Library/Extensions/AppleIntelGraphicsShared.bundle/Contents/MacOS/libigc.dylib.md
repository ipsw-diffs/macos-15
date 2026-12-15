## libigc.dylib

> `/System/Library/Extensions/AppleIntelGraphicsShared.bundle/Contents/MacOS/libigc.dylib`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__eh_frame`
- `__DATA.__data`

```diff

 23.7.10.0.0
-  __TEXT.__text: 0xd5375f
-  __TEXT.__stubs: 0x5a0
-  __TEXT.__stub_helper: 0x92a
+  __TEXT.__text: 0xd5370f
+  __TEXT.__stubs: 0x59a
+  __TEXT.__stub_helper: 0x920
   __TEXT.__init_offsets: 0x5f8
   __TEXT.__const: 0x5d730
   __TEXT.__cstring: 0x8a8e7
   __TEXT.__gcc_except_tab: 0x25b98
-  __TEXT.__unwind_info: 0xd200
+  __TEXT.__unwind_info: 0xd1f8
   __TEXT.__eh_frame: 0x58
-  __DATA_CONST.__got: 0x1a8
-  __DATA_CONST.__const: 0x1289e0
-  __DATA.__la_symbol_ptr: 0x748
+  __DATA_CONST.__got: 0x1b8
+  __DATA_CONST.__const: 0x1289b0
+  __DATA.__la_symbol_ptr: 0x740
   __DATA.__data: 0x1aaf0
   __DATA.__thread_vars: 0x150
   __DATA.__thread_data: 0x8

   __DATA.__common: 0x4518
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
-  Functions: 14767
-  Symbols:   20434
+  Functions: 14765
+  Symbols:   20431
   CStrings:  19206
 
Symbols:
- __ZNKSt9exception4whatEv
- __ZNSt3__117bad_function_callD0Ev
- __ZNSt9exceptionD2Ev
```
