## PhotoLibraryServices

> `/System/Library/PrivateFrameworks/PhotoLibraryServices.framework/Versions/A/PhotoLibraryServices`

```diff

 770.0.188.0.0
-  __TEXT.__text: 0x721dcc
+  __TEXT.__text: 0x721fdc
   __TEXT.__auth_stubs: 0x3bb0
   __TEXT.__objc_methlist: 0x4045c
   __TEXT.__const: 0x5f18
   __TEXT.__dlopen_cstrs: 0x5f6
-  __TEXT.__gcc_except_tab: 0x21f34
-  __TEXT.__oslogstring: 0x743bf
-  __TEXT.__cstring: 0x5f63f
+  __TEXT.__gcc_except_tab: 0x21f58
+  __TEXT.__oslogstring: 0x743ff
+  __TEXT.__cstring: 0x5f673
   __TEXT.__ustring: 0x57c
   __TEXT.__unwind_info: 0x13f70
   __TEXT.__objc_classname: 0x9b10

   __DATA_CONST.__objc_arraydata: 0x1998
   __AUTH_CONST.__auth_got: 0x1de8
   __AUTH_CONST.__const: 0x16d50
-  __AUTH_CONST.__cfstring: 0x4bc40
+  __AUTH_CONST.__cfstring: 0x4bc60
   __AUTH_CONST.__objc_const: 0x66e30
   __AUTH_CONST.__objc_intobj: 0x48a8
   __AUTH_CONST.__objc_arrayobj: 0x1278

   - /usr/lib/libz.1.dylib
   Functions: 25482
   Symbols:   58987
-  CStrings:  44717
+  CStrings:  44719
 
Functions:
~ -[PLAssetsdResourceService updateInternalResourcePath:objectURI:sandboxExtension:reply:] : 1424 -> 1672
~ +[PLAssetsdResourceService(Internal) reconnectResource:atURL:error:] : 528 -> 808
CStrings:
+ "Opening %@ for reconnect failed with error %@"
+ "Reconnect attempt failed because path is not a file"
+ "Refusing to bind a resource to a path the client can't read"
- "Get file size for %@ failed with error %@"
```
