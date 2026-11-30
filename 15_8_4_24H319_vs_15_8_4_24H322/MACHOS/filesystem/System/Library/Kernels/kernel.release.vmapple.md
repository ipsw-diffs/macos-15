## kernel.release.vmapple

> `/System/Library/Kernels/kernel.release.vmapple`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__const`
- `__DATA_CONST.__sdt`
- `__DATA.__data`
- `__BOOTDATA.__init_entry_set`

```diff

-11417.140.69.714.20
+11417.140.69.714.21
   __TEXT.__const: 0x35cf0
   __TEXT.__copyio_vectors: 0x120
   __TEXT.__cstring: 0x8eb11

   __DATA_CONST.__assert: 0x1cc
   __DATA_CONST.__kern_brk_desc: 0x60
   __TEXT_EXEC.__hib_text: 0xde8
-  __TEXT_EXEC.__text: 0x8f1ef0
+  __TEXT_EXEC.__text: 0x8f1e34
   __TEXT_EXEC.__commpage_text: 0x2dc
   __KLD.__text: 0xb0d8
   __LASTDATA_CONST.__mod_init_func: 0x8

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4dd78
-  __CTF.__ctf: 0xcd8d6
+  __CTF.__ctf: 0xd0942
   Functions: 20955
   Symbols:   6741
   CStrings:  22090
Functions:
~ __ZN12OSDictionary14copyCollectionEPS_ : 1188 -> 1000
~ sub_fffffe0007b4f194 -> sub_fffffe0007b4f0d8 : 3692 -> 3880
```
