## DesktopServicesHelper

> `/System/Library/PrivateFrameworks/DesktopServicesPriv.framework/Versions/Current/Resources/DesktopServicesHelper`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__DATA_CONST.__auth_ptr`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1732.6.2.3.102
-  __TEXT.__text: 0x605d8
-  __TEXT.__auth_stubs: 0x1b80
-  __TEXT.__objc_stubs: 0x1700
+1732.6.2.3.103
+  __TEXT.__text: 0x60490
+  __TEXT.__auth_stubs: 0x1ba0
+  __TEXT.__objc_stubs: 0x1720
   __TEXT.__init_offsets: 0x4
   __TEXT.__objc_methlist: 0x564
-  __TEXT.__gcc_except_tab: 0x8678
+  __TEXT.__gcc_except_tab: 0x8634
   __TEXT.__const: 0x1220
-  __TEXT.__objc_methname: 0x15ca
+  __TEXT.__objc_methname: 0x15d5
   __TEXT.__objc_classname: 0xc5
   __TEXT.__objc_methtype: 0xb51
-  __TEXT.__cstring: 0x1daa
-  __TEXT.__oslogstring: 0x1403
+  __TEXT.__cstring: 0x1dba
+  __TEXT.__oslogstring: 0x144f
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0x2b18
-  __DATA_CONST.__auth_got: 0xdd8
-  __DATA_CONST.__got: 0x530
+  __TEXT.__unwind_info: 0x2b08
+  __DATA_CONST.__auth_got: 0xde8
+  __DATA_CONST.__got: 0x518
   __DATA_CONST.__auth_ptr: 0x18
   __DATA_CONST.__const: 0x1128
   __DATA_CONST.__cfstring: 0xe20

   __DATA_CONST.__objc_superrefs: 0x30
   __DATA_CONST.__objc_intobj: 0x48
   __DATA.__objc_const: 0x968
-  __DATA.__objc_selrefs: 0x6b0
+  __DATA.__objc_selrefs: 0x6b8
   __DATA.__objc_ivar: 0x58
   __DATA.__objc_data: 0x280
   __DATA.__data: 0x159

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libfakelink.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1520
-  Symbols:   624
-  CStrings:  803
+  Functions: 1518
+  Symbols:   623
+  CStrings:  806
 
Symbols:
+ _acl_get_fd
+ _acl_set_fd
+ _fchmod
+ _fchown
- __ZNSt19bad_optional_accessD1Ev
- __ZTISt19bad_optional_access
- __ZTVSt19bad_optional_access
- _fchmodat
- _lchmod
CStrings:
+ "%{public}s default permissions of '%{public}@'"
+ "Adding"
+ "Clearing"
+ "Failed to open directory for %{public}@ errno=%{errno}d"
+ "Failed to revert acls on %{public}@ error=%{errno}d"
+ "Failed to revert mode on %{public}@ error=%{errno}d"
+ "Failed to revert uid to %d on %{public}@ error=%{errno}d"
+ "Failed with error(%{errno}d) to repair owner to %d for %{public}@"
+ "Rejecting invalid subdirectory name '%{public}@'"
+ "Set acl on '%{public}@' failed with error=%{errno}d"
+ "Set permissions failed with error=%{errno}d"
+ "Unable to open directory %{public}@ error=%{errno}d"
+ "Unable to stat directory %{public}@ error=%{errno}d"
+ "hasPrefix:"
- "'%{public}@' resolves outside a trash, refusing it"
- "Adding Default permissions to '%{public}@'"
- "Clearing default permissions of '%{public}@'"
- "Failed to remove ACLs for %@ errno=%d"
- "Failed to revert acls on %{public}@ error=%d"
- "Failed to revert mode on %{public}@ error=%d"
- "Failed to revert uid to %d on %{public}@ error=%d"
- "Failed with error(%d) to repair owner to %d for %{public}@"
- "Set acl on '%{public}@' failed with error=%d"
- "Set permissions failed with error=%d"
- "Unable to find directory %{public}@ error=%d"
```
