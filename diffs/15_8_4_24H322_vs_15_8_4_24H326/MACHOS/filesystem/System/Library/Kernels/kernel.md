## kernel

> `/System/Library/Kernels/kernel`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__eh_frame`
- `__DATA.__data`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__const`
- `__DATA_CONST.__kalloc_var`
- `__DATA_CONST.__kalloc_type`
- `__DATA_CONST.__kern_brk_desc`
- `__DATA_CONST.__sdt`
- `__DATA_CONST.__assert`
- `__KLDDATA.__init`
- `__KLDDATA.__init_entry_set`
- `__KLDDATA.__static_ifinit`

```diff

 11417.140.69.714.21
-  __TEXT.__text: 0x878660
+  __TEXT.__text: 0x8786d0
   __TEXT.__const: 0x42b34
   __TEXT.__cstring: 0x98304
   __TEXT.__os_log: 0x31bab

   __PRELINK_TEXT.__text: 0x0
   __PRELINK_INFO.__info: 0x0
   __LINKINFO.__symbolsets: 0x4c55a
-  __CTF.__ctf: 0xa5f98
-  Functions: 26313
+  __CTF.__ctf: 0xa7c47
+  Functions: 26314
   Symbols:   23433
   CStrings:  23498
 
```
