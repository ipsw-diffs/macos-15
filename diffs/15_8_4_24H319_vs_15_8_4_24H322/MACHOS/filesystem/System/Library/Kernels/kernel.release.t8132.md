## kernel.release.t8132

> `/System/Library/Kernels/kernel.release.t8132`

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
   __TEXT.__const: 0x35f80
   __TEXT.__copyio_vectors: 0x120
   __TEXT.__cstring: 0x95cd7

   __DATA_CONST.__kern_brk_desc: 0x60
   __DATA_SPTM.__const: 0x54000
   __TEXT_EXEC.__hib_text: 0x1720
-  __TEXT_EXEC.__text: 0x909568
+  __TEXT_EXEC.__text: 0x9094d4
   __TEXT_EXEC.__commpage_text: 0x2dc
   __TEXT_BOOT_EXEC.__bootcode: 0x514c
   __KLD.__text: 0xafe8

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xe0b09
+  __CTF.__ctf: 0xe2353
   Functions: 21560
   Symbols:   6763
   CStrings:  22860
Functions:
~ __ZN12OSDictionary14copyCollectionEPS_ : 1108 -> 960
~ sub_fffffe0007bbf80c -> sub_fffffe0007bbf778 : 2036 -> 2184
```
