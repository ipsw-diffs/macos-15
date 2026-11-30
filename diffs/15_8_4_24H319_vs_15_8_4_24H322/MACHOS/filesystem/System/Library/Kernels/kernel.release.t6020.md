## kernel.release.t6020

> `/System/Library/Kernels/kernel.release.t6020`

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
   __TEXT.__const: 0x36700
   __TEXT.__copyio_vectors: 0x120
   __TEXT.__cstring: 0x9f553

   __DATA_CONST.__assert: 0x1e0
   __DATA_CONST.__kern_brk_desc: 0x60
   __TEXT_EXEC.__hib_text: 0x4048
-  __TEXT_EXEC.__text: 0x9022dc
+  __TEXT_EXEC.__text: 0x902248
   __TEXT_EXEC.__commpage_text: 0x2dc
   __KLD.__text: 0xafe8
   __PPLTEXT.__text: 0x316d0

   __PLK_LLVM_COV.__llvm_covmap: 0x0
   __PLK_LINKEDIT.__data: 0x0
   __LINKINFO.__symbolsets: 0x4e225
-  __CTF.__ctf: 0xda71c
+  __CTF.__ctf: 0xdaa4c
   Functions: 21939
   Symbols:   6763
   CStrings:  23569
Functions:
~ __ZN12OSDictionary14copyCollectionEPS_ : 1108 -> 960
~ sub_fffffe0007bca580 -> sub_fffffe0007bca4ec : 6784 -> 6932
```
