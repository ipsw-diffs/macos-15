## kernel.release.t8132

> `/System/Library/Kernels/kernel.release.t8132`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__copyio_vectors`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__const`
- `__DATA_CONST.__hib_const`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__assert`
- `__KLDDATA.__const`
- `__KLDDATA.__mod_init_func`
- `__KLDDATA.__mod_term_func`
- `__DATA.__data`
- `__HIBDATA.__data`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`
- `__BOOTDATA.__static_ifinit`

```diff

-11417.140.69.715.8
+11417.140.69.714.21
   __TEXT.__const: 0x35f80
   __TEXT.__copyio_vectors: 0x120
-  __TEXT.__cstring: 0x95d18
+  __TEXT.__cstring: 0x95cd7
   __TEXT.__os_log: 0x2ad9a
   __TEXT.__eh_frame: 0x610
   __DATA_CONST.__auth_ptr: 0x10

   __DATA_CONST.__hib_const: 0x328
   __DATA_CONST.__sdt_cstring: 0x6b62
   __DATA_CONST.__sdt: 0x111f0
-  __DATA_CONST.__kalloc_type: 0x16940
+  __DATA_CONST.__kalloc_type: 0x16a00
   __DATA_CONST.__kalloc_var: 0x82f0
   __DATA_CONST.__assert: 0x1cc
-  __DATA_CONST.__kern_brk_desc: 0x78
+  __DATA_CONST.__kern_brk_desc: 0x60
   __DATA_SPTM.__const: 0x54000
   __TEXT_EXEC.__hib_text: 0x1720
-  __TEXT_EXEC.__text: 0x909fb0
+  __TEXT_EXEC.__text: 0x909674
   __TEXT_EXEC.__commpage_text: 0x2dc
   __TEXT_BOOT_EXEC.__bootcode: 0x514c
   __KLD.__text: 0xafe8

   __DATA.__lock_grp: 0x166c0
   __DATA.__percpu: 0x6e90
   __DATA.__common: 0x7eed8
-  __DATA.__bss: 0x46e10
+  __DATA.__bss: 0x46e00
   __HIBDATA.__data: 0x31
   __HIBDATA.__bss: 0x660
   __HIBDATA.__common: 0x108

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xe137c
-  Functions: 21565
+  __CTF.__ctf: 0xe40bd
+  Functions: 21561
   Symbols:   6763
-  CStrings:  22861
+  CStrings:  22860
 
CStrings:
- "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
```
