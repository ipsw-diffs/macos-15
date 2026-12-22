## mod_perl.so

> `/usr/libexec/apache2/mod_perl.so`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__const`
- `__DATA.__data`

```diff

 117.0.0.0.0
-  __TEXT.__text: 0x1a24c
+  __TEXT.__text: 0x1ae68
   __TEXT.__auth_stubs: 0x11a0
   __TEXT.__cstring: 0x3a5b
-  __TEXT.__const: 0x51
-  __TEXT.__unwind_info: 0x570
+  __TEXT.__const: 0x41
+  __TEXT.__unwind_info: 0x578
   __DATA_CONST.__auth_got: 0x8d0
   __DATA_CONST.__got: 0xa0
   __DATA_CONST.__auth_ptr: 0x10

   __DATA.__common: 0x10
   - /System/Library/Perl/5.34/darwin-thread-multi-2level/CORE/libperl.dylib
   - /usr/lib/libSystem.B.dylib
-  Functions: 511
+  Functions: 513
   Symbols:   681
   CStrings:  871
 
```
