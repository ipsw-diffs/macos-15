## kernel.release.t8103

> `/System/Library/Kernels/kernel.release.t8103`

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
   __TEXT.__const: 0x366d0
   __TEXT.__copyio_vectors: 0x120
   __TEXT.__cstring: 0x9b162

   __DATA_CONST.__assert: 0x1cc
   __DATA_CONST.__kern_brk_desc: 0x60
   __TEXT_EXEC.__hib_text: 0x3f88
-  __TEXT_EXEC.__text: 0x9193dc
+  __TEXT_EXEC.__text: 0x919320
   __TEXT_EXEC.__commpage_text: 0x2dc
   __KLD.__text: 0xb0d8
   __PPLTEXT.__text: 0x2bd1c

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xdc65d
+  __CTF.__ctf: 0xdb578
   Functions: 21820
   Symbols:   6763
   CStrings:  23204
Functions:
~ __ZN12OSDictionary14copyCollectionEPS_ : 1188 -> 1000
~ sub_fffffe0007bd5680 -> sub_fffffe0007bd55c4 : 10624 -> 10812
```
