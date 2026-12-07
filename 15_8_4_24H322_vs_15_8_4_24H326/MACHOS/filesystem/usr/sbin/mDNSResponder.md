## mDNSResponder

> `/usr/sbin/mDNSResponder`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

 2600.140.3.706.1
-  __TEXT.__text: 0x100644
+  __TEXT.__text: 0x10067c
   __TEXT.__auth_stubs: 0x2e30
   __TEXT.__objc_stubs: 0xd00
   __TEXT.__objc_methlist: 0x2a4
   __TEXT.__const: 0x1218
-  __TEXT.__cstring: 0x184b4
+  __TEXT.__cstring: 0x18504
   __TEXT.__gcc_except_tab: 0x11c
   __TEXT.__oslogstring: 0x1da9a
   __TEXT.__objc_classname: 0x5eb

   - /usr/lib/libxml2.2.dylib
   Functions: 1752
   Symbols:   3718
-  CStrings:  4467
+  CStrings:  4469
 
Functions:
~ _putRData : 2484 -> 2552
~ _SetRData : 4540 -> 4536
~ _SanityCheckBitMap : 180 -> 172
CStrings:
+ "SetRData: Malformed NAPTR rdlength %d, rr->rdlength %d, savelen %d, name %##s"
+ "SetRData: Malformed TSIG/TKEY rdlength %d, rr->rdlength %d, rlen %d, name %##s"
+ "putRData: invalid NSEC length %d"
+ "putRData: invalid NSEC window length %d, avail %d"
- "SetRData: Malformed NAPTR rdlength %d, rr->rdlength %d, bmaplen %d, name %##s"
- "SetRData: Malformed TSIG/TKEY rdlength %d, rr->rdlength %d, bmaplen %d, name %##s"
```
