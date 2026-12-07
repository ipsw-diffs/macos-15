## sharingd

> `/usr/libexec/sharingd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__DATA_CONST.__got`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_doubleobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 2060.80.31.1.18
-  __TEXT.__text: 0x63eb10
-  __TEXT.__auth_stubs: 0x89f0
+  __TEXT.__text: 0x63f0d8
+  __TEXT.__auth_stubs: 0x89e0
   __TEXT.__objc_stubs: 0x27240
   __TEXT.__objc_methlist: 0x1a41c
   __TEXT.__cstring: 0x35fc8

   __TEXT.__objc_classname: 0x25f7
   __TEXT.__objc_methtype: 0x83f2
   __TEXT.__const: 0x14f71
-  __TEXT.__oslogstring: 0x2e079
+  __TEXT.__oslogstring: 0x2e139
   __TEXT.__gcc_except_tab: 0x2cec
   __TEXT.__ustring: 0x50
   __TEXT.__dlopen_cstrs: 0xb0

   __TEXT.__swift5_protos: 0x1f8
   __TEXT.__swift5_capture: 0x3118
   __TEXT.__swift5_mpenum: 0x14
-  __TEXT.__unwind_info: 0x10ef0
-  __TEXT.__eh_frame: 0x20800
-  __DATA_CONST.__auth_got: 0x4508
+  __TEXT.__unwind_info: 0x10ef8
+  __TEXT.__eh_frame: 0x20830
+  __DATA_CONST.__auth_got: 0x4500
   __DATA_CONST.__got: 0x2a80
-  __DATA_CONST.__auth_ptr: 0x19b8
+  __DATA_CONST.__auth_ptr: 0x1da0
   __DATA_CONST.__const: 0x17798
   __DATA_CONST.__cfstring: 0x14260
   __DATA_CONST.__objc_classlist: 0xd18

   - /usr/lib/swift/libswiftsimd.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 23129
-  Symbols:   3833
-  CStrings:  21704
+  Functions: 23130
+  Symbols:   3832
+  CStrings:  21707
 
Symbols:
- _$s10Foundation4DataV15withUnsafeBytesyxxSPyq_GKXEKr0_lF
CStrings:
+ "Rejecting AirDrop stream header with negative declared length %ld"
+ "Rejecting truncated AirDrop stream header (%ld bytes)"
+ "SDAirDropCompressor: rejecting bogus chunk size %ld"
```
