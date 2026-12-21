## kernel.release.t6030

> `/System/Library/Kernels/kernel.release.t6030`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__copyio_vectors`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__const`
- `__DATA_CONST.__hib_const`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__assert`
- `__PPLDATA_CONST.__const`
- `__LASTDATA_CONST.__mod_init_func`
- `__DATA.__data`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`
- `__BOOTDATA.__static_ifinit`

```diff

-11417.140.69.715.8
+11417.140.69.714.21
   __TEXT.__const: 0x366a0
   __TEXT.__copyio_vectors: 0x120
-  __TEXT.__cstring: 0x9da41
+  __TEXT.__cstring: 0x9da00
   __TEXT.__os_log: 0x2ad9a
   __TEXT.__thread_starts: 0x0
   __TEXT.__eh_frame: 0x4e0

   __DATA_CONST.__hib_const: 0x6f0
   __DATA_CONST.__sdt_cstring: 0x6b62
   __DATA_CONST.__sdt: 0x11238
-  __DATA_CONST.__kalloc_type: 0x16940
+  __DATA_CONST.__kalloc_type: 0x16a00
   __DATA_CONST.__kalloc_var: 0x82f0
   __DATA_CONST.__assert: 0x1cc
-  __DATA_CONST.__kern_brk_desc: 0x78
+  __DATA_CONST.__kern_brk_desc: 0x60
   __TEXT_EXEC.__hib_text: 0x3fe0
-  __TEXT_EXEC.__text: 0x8ff8e4
+  __TEXT_EXEC.__text: 0x8fefec
   __TEXT_EXEC.__commpage_text: 0x2dc
   __KLD.__text: 0xafe8
   __PPLTEXT.__text: 0x2d76c

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xd7091
-  Functions: 21874
+  __CTF.__ctf: 0xdd64b
+  Functions: 21870
   Symbols:   6763
-  CStrings:  23427
+  CStrings:  23426
 
CStrings:
- "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
```
