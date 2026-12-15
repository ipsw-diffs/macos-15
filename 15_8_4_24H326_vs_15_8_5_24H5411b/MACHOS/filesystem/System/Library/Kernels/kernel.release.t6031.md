## kernel.release.t6031

> `/System/Library/Kernels/kernel.release.t6031`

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
- `__KLDDATA.__const`
- `__KLDDATA.__mod_init_func`
- `__KLDDATA.__mod_term_func`
- `__DATA.__data`
- `__HIBDATA.__data`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`
- `__BOOTDATA.__static_ifinit`

```diff

-11417.140.69.714.21
+11417.140.69.715.8
   __TEXT.__const: 0x36700
   __TEXT.__copyio_vectors: 0x120
-  __TEXT.__cstring: 0x9f537
+  __TEXT.__cstring: 0x9f578
   __TEXT.__os_log: 0x2adf4
   __TEXT.__thread_starts: 0x0
   __TEXT.__eh_frame: 0x4e0

   __DATA_CONST.__hib_const: 0x6f0
   __DATA_CONST.__sdt_cstring: 0x6b62
   __DATA_CONST.__sdt: 0x11208
-  __DATA_CONST.__kalloc_type: 0x16a80
+  __DATA_CONST.__kalloc_type: 0x169c0
   __DATA_CONST.__kalloc_var: 0x84d0
   __DATA_CONST.__assert: 0x1e0
-  __DATA_CONST.__kern_brk_desc: 0x60
+  __DATA_CONST.__kern_brk_desc: 0x78
   __TEXT_EXEC.__hib_text: 0x4088
-  __TEXT_EXEC.__text: 0x9036f0
+  __TEXT_EXEC.__text: 0x903fe8
   __TEXT_EXEC.__commpage_text: 0x2dc
   __KLD.__text: 0xafe8
   __PPLTEXT.__text: 0x316b0

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xd691c
-  Functions: 21938
+  __CTF.__ctf: 0xd5843
+  Functions: 21942
   Symbols:   6763
-  CStrings:  23570
+  CStrings:  23571
 
CStrings:
+ "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
```
