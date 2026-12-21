## com.apple.filesystems.hfs.kext

> `com.apple.filesystems.hfs.kext`

```diff

-683.120.3.708.2
+683.120.3.707.7
   __TEXT.__const: 0x1a98
-  __TEXT.__cstring: 0xafc4
-  __TEXT_EXEC.__text: 0x4ef20
+  __TEXT.__cstring: 0xaf9a
+  __TEXT_EXEC.__text: 0x4ee80
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x4d0
   __DATA.__common: 0x10

   __DATA_CONST.__kalloc_var: 0x690
   Functions: 512
   Symbols:   1575
-  CStrings:  887
+  CStrings:  886
 
Symbols:
+ _abort_transaction.kalloc_type_view_4627
+ _abort_transaction.kalloc_type_view_4650
+ _finish_end_transaction.kalloc_type_view_4207
+ _finish_end_transaction.kalloc_type_view_4331
+ _hfs_create_attr_btree.kalloc_type_view_711
+ _hfs_create_attr_btree.kalloc_type_view_928
+ _journal_allocate_transaction.kalloc_type_view_2600
+ _journal_allocate_transaction.kalloc_type_view_2604
+ _journal_close.kalloc_type_view_2417
+ _journal_create.kalloc_type_view_1782
+ _journal_create.kalloc_type_view_1896
+ _journal_modify_block_end.kalloc_type_view_2955
+ _journal_open.kalloc_type_view_1954
+ _journal_open.kalloc_type_view_2196
- _abort_transaction.kalloc_type_view_4662
- _abort_transaction.kalloc_type_view_4685
- _finish_end_transaction.kalloc_type_view_4242
- _finish_end_transaction.kalloc_type_view_4366
- _hfs_create_attr_btree.kalloc_type_view_724
- _hfs_create_attr_btree.kalloc_type_view_941
- _journal_allocate_transaction.kalloc_type_view_2619
- _journal_allocate_transaction.kalloc_type_view_2623
- _journal_close.kalloc_type_view_2436
- _journal_create.kalloc_type_view_1788
- _journal_create.kalloc_type_view_1902
- _journal_modify_block_end.kalloc_type_view_2990
- _journal_open.kalloc_type_view_1960
- _journal_open.kalloc_type_view_2215
Functions:
~ _GetBTreeBlock : 524 -> 484
~ _size_up_tbuffer : 376 -> 360
~ _journal_open : 1956 -> 1928
~ _journal_modify_block_end : 1892 -> 1816
CStrings:
- "jnl: %s: open: jhdr_size looks bad (%d) \n"
```
