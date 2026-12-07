## gamed

> `/usr/libexec/gamed`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__unwind_info`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 819.4.47.1.4
-  __TEXT.__text: 0x30792c
+  __TEXT.__text: 0x307a0c
   __TEXT.__auth_stubs: 0x34f0
-  __TEXT.__objc_stubs: 0x19360
+  __TEXT.__objc_stubs: 0x19380
   __TEXT.__objc_methlist: 0xd6e4
   __TEXT.__const: 0x6a3f8
   __TEXT.__objc_classname: 0x1d64
-  __TEXT.__oslogstring: 0x15a9e
+  __TEXT.__oslogstring: 0x15aee
   __TEXT.__cstring: 0x1b46f
   __TEXT.__objc_methname: 0x20e49
   __TEXT.__objc_methtype: 0x5b3d

   __TEXT.__eh_frame: 0x7ea8
   __DATA_CONST.__auth_got: 0x1a90
   __DATA_CONST.__got: 0x1b58
-  __DATA_CONST.__auth_ptr: 0x8a0
+  __DATA_CONST.__auth_ptr: 0x8a8
   __DATA_CONST.__const: 0x18ec8
   __DATA_CONST.__cfstring: 0xbe20
   __DATA_CONST.__objc_classlist: 0x918

   - /usr/lib/swift/libswiftsimd.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 10470
+  Functions: 10471
   Symbols:   1953
-  CStrings:  9981
+  CStrings:  9982
 
Functions:
~ sub_10012d0c0 : 1848 -> 1940
+ sub_100132f24
CStrings:
+ "shouldAcceptNewConnection: rejecting untrusted signer claiming reserved bundleID=%@ (pid:%d)"
```
