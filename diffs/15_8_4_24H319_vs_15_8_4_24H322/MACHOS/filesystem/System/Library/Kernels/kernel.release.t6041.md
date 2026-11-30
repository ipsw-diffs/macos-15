## kernel.release.t6041

> `/System/Library/Kernels/kernel.release.t6041`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__const`
- `__DATA_CONST.__hib_const`
- `__DATA_CONST.__sdt`
- `__BOOTDATA.__init_entry_set`

```diff

-11417.140.69.714.20
+11417.140.69.714.21
   __TEXT.__const: 0x35f90
   __TEXT.__copyio_vectors: 0x120
   __TEXT.__cstring: 0x965a4

   __DATA_CONST.__kern_brk_desc: 0x60
   __DATA_SPTM.__const: 0x54000
   __TEXT_EXEC.__hib_text: 0x1720
-  __TEXT_EXEC.__text: 0x90d238
+  __TEXT_EXEC.__text: 0x90d1a4
   __TEXT_EXEC.__commpage_text: 0x2dc
   __TEXT_BOOT_EXEC.__bootcode: 0x514c
   __KLD.__text: 0xafe8

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xe1784
+  __CTF.__ctf: 0xe14b8
   Functions: 21590
   Symbols:   6763
   CStrings:  22927
Functions:
~ __ZN12OSDictionary14copyCollectionEPS_ : 1108 -> 960
~ sub_fffffe0007bc34dc -> sub_fffffe0007bc3448 : 2852 -> 3000
```
