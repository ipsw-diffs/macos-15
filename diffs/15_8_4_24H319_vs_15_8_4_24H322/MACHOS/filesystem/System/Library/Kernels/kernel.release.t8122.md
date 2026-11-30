## kernel.release.t8122

> `/System/Library/Kernels/kernel.release.t8122`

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
   __TEXT.__cstring: 0x9da15

   __DATA_CONST.__assert: 0x1cc
   __DATA_CONST.__kern_brk_desc: 0x60
   __TEXT_EXEC.__hib_text: 0x3fc0
-  __TEXT_EXEC.__text: 0x8fef04
+  __TEXT_EXEC.__text: 0x8fee70
   __TEXT_EXEC.__commpage_text: 0x2dc
   __KLD.__text: 0xafe8
   __PPLTEXT.__text: 0x2d760

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xd9d22
+  __CTF.__ctf: 0xdad94
   Functions: 21869
   Symbols:   6763
   CStrings:  23427
Functions:
~ __ZN12OSDictionary14copyCollectionEPS_ : 1108 -> 960
~ sub_fffffe0007bbf1a8 -> sub_fffffe0007bbf114 : 3672 -> 3820
```
