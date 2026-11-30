## kernel.release.t8112

> `/System/Library/Kernels/kernel.release.t8112`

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
   __TEXT.__const: 0x366a0
   __TEXT.__copyio_vectors: 0x120
   __TEXT.__cstring: 0x9c442

   __DATA_CONST.__assert: 0x1cc
   __DATA_CONST.__kern_brk_desc: 0x60
   __TEXT_EXEC.__hib_text: 0x3fc0
-  __TEXT_EXEC.__text: 0x8fc48c
+  __TEXT_EXEC.__text: 0x8fc3f8
   __TEXT_EXEC.__commpage_text: 0x2dc
   __KLD.__text: 0xafe8
   __PPLTEXT.__text: 0x2d734

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xdd8b8
+  __CTF.__ctf: 0xda9cc
   Functions: 21840
   Symbols:   6763
   CStrings:  23291
Functions:
~ __ZN12OSDictionary14copyCollectionEPS_ : 1108 -> 960
~ sub_fffffe0007bb8730 -> sub_fffffe0007bb869c : 14544 -> 14692
```
