## kernel.release.t6000

> `/System/Library/Kernels/kernel.release.t6000`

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
   __TEXT.__const: 0x366c0
   __TEXT.__copyio_vectors: 0x120
   __TEXT.__cstring: 0x9d4aa

   __DATA_CONST.__assert: 0x1cc
   __DATA_CONST.__kern_brk_desc: 0x60
   __TEXT_EXEC.__hib_text: 0x3ff0
-  __TEXT_EXEC.__text: 0x91aaf0
+  __TEXT_EXEC.__text: 0x91aa34
   __TEXT_EXEC.__commpage_text: 0x2dc
   __KLD.__text: 0xb0d8
   __PPLTEXT.__text: 0x315f0

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xe1765
+  __CTF.__ctf: 0xe1de9
   Functions: 21869
   Symbols:   6763
   CStrings:  23365
Functions:
~ __ZN12OSDictionary14copyCollectionEPS_ : 1188 -> 1000
~ sub_fffffe0007bded94 -> sub_fffffe0007bdecd8 : 4716 -> 4904
```
