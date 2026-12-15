## kernel

> `/System/Library/Kernels/kernel`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__eh_frame`
- `__DATA.__data`
- `__DATA_CONST.__got`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__const`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__kern_brk_desc`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__assert`
- `__KLDDATA.__init`
- `__KLDDATA.__init_entry_set`
- `__KLDDATA.__static_ifinit`
- `__LASTDATA_CONST.__mod_init_func`

```diff

-11417.140.69.714.21
-  __TEXT.__text: 0x8786d0
+11417.140.69.715.8
+  __TEXT.__text: 0x8788f0
   __TEXT.__const: 0x42b34
-  __TEXT.__cstring: 0x98304
+  __TEXT.__cstring: 0x98334
   __TEXT.__os_log: 0x31bab
   __TEXT.__eh_frame: 0x118
   __DATA.__llvm_prf_cnts: 0x0

   __DATA_CONST.__mod_init_func: 0x2c8
   __DATA_CONST.__const: 0x9c870
   __DATA_CONST.__kalloc_var: 0x8250
-  __DATA_CONST.__kalloc_type: 0x16b40
+  __DATA_CONST.__kalloc_type: 0x16a80
   __DATA_CONST.__kern_brk_desc: 0x60
   __DATA_CONST.__sdt_cstring: 0x6b40
   __DATA_CONST.__sdt: 0x11220

   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
   __LINKINFO.__symbolsets: 0x4c55a
-  __CTF.__ctf: 0xa7c47
-  Functions: 26314
+  __CTF.__ctf: 0xa832f
+  Functions: 26315
   Symbols:   23433
-  CStrings:  23498
+  CStrings:  23499
 
CStrings:
+ "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
```
