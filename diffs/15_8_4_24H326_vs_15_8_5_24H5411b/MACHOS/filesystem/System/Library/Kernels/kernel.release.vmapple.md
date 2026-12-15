## kernel.release.vmapple

> `/System/Library/Kernels/kernel.release.vmapple`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__copyio_vectors`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__const`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__assert`
- `__DATA.__data`
- `__BOOTDATA.__init`
- `__BOOTDATA.__init_entry_set`
- `__BOOTDATA.__static_ifinit`

```diff

-11417.140.69.714.21
+11417.140.69.715.8
   __TEXT.__const: 0x35cf0
   __TEXT.__copyio_vectors: 0x120
-  __TEXT.__cstring: 0x8eb11
+  __TEXT.__cstring: 0x8eb52
   __TEXT.__os_log: 0x2aa8d
   __TEXT.__thread_starts: 0x0
   __TEXT.__eh_frame: 0x4e0

   __DATA_CONST.__hib_const: 0x120
   __DATA_CONST.__sdt_cstring: 0x6b00
   __DATA_CONST.__sdt: 0x11370
-  __DATA_CONST.__kalloc_type: 0x167c0
+  __DATA_CONST.__kalloc_type: 0x16700
   __DATA_CONST.__kalloc_var: 0x8390
   __DATA_CONST.__assert: 0x1cc
-  __DATA_CONST.__kern_brk_desc: 0x60
+  __DATA_CONST.__kern_brk_desc: 0x78
   __TEXT_EXEC.__hib_text: 0xde8
-  __TEXT_EXEC.__text: 0x8f1fb4
+  __TEXT_EXEC.__text: 0x8f289c
   __TEXT_EXEC.__commpage_text: 0x2dc
   __KLD.__text: 0xb0d8
   __LASTDATA_CONST.__mod_init_func: 0x8

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4dd78
-  __CTF.__ctf: 0xca8fa
-  Functions: 20956
+  __CTF.__ctf: 0xd13e0
+  Functions: 20960
   Symbols:   6741
-  CStrings:  22090
+  CStrings:  22091
 
CStrings:
+ "com.apple.private.enable-coredump-on-panic-seed-privacy-approved"
```
