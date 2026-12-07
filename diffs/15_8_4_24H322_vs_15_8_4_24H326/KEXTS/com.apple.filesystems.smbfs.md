## com.apple.filesystems.smbfs

> `com.apple.filesystems.smbfs`

```diff

 494.120.2.705.5
   __TEXT.__const: 0xbf5
   __TEXT.__cstring: 0x4692
-  __TEXT.__os_log: 0x16162
-  __TEXT_EXEC.__text: 0x7e408
+  __TEXT.__os_log: 0x161b0
+  __TEXT_EXEC.__text: 0x7e454
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0xdf8
   __DATA.__bss: 0x106c

   __DATA_CONST.__kalloc_var: 0x460
   Functions: 752
   Symbols:   2086
-  CStrings:  2492
+  CStrings:  2493
 
Functions:
~ _smb3_msg_decrypt : 1848 -> 1844
~ _smb2_smb_parse_ioctl : 1116 -> 1196
CStrings:
+ "%s: FSCTL_DFS_GET_REFERRALS/PIPE data too long: ret_output_len=%u avail=%lld\n"
```
