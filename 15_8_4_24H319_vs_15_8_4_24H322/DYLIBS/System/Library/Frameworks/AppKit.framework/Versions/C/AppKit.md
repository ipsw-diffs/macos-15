## AppKit

> `/System/Library/Frameworks/AppKit.framework/Versions/C/AppKit`

```diff

-2575.70.58.1.0
-  __TEXT.__text: 0xeef4f8
+2575.70.58.2.0
+  __TEXT.__text: 0xef2054
   __TEXT.__auth_stubs: 0xfd80
-  __TEXT.__objc_methlist: 0xcab38
+  __TEXT.__objc_methlist: 0xcad80
   __TEXT.__const: 0x1d5c8
   __TEXT.__dlopen_cstrs: 0xe9d
-  __TEXT.__cstring: 0xc3af3
+  __TEXT.__cstring: 0xc3bb2
   __TEXT.__swift5_typeref: 0x75ce
   __TEXT.__swift5_reflstr: 0x4edf
   __TEXT.__swift5_assocty: 0x1958

   __TEXT.__swift5_builtin: 0x5c8
   __TEXT.__swift5_capture: 0x1f10
   __TEXT.__swift5_mpenum: 0x38
-  __TEXT.__oslogstring: 0x1a7a0
+  __TEXT.__oslogstring: 0x1ab04
   __TEXT.__swift5_protos: 0xd8
   __TEXT.__swift_as_entry: 0xd4
   __TEXT.__swift_as_ret: 0xa4
-  __TEXT.__gcc_except_tab: 0xa5454
-  __TEXT.__ustring: 0x15ea
+  __TEXT.__gcc_except_tab: 0xa5aec
+  __TEXT.__ustring: 0x1760
   __TEXT.__dof_NSTrackin: 0x7e7
   __TEXT.__dof_NSApplica: 0x809
   __TEXT.__dof_NSAccessi: 0x1eb
-  __TEXT.__unwind_info: 0x53680
+  __TEXT.__unwind_info: 0x53830
   __TEXT.__eh_frame: 0x5b18
-  __TEXT.__objc_classname: 0x15674
-  __TEXT.__objc_methname: 0x153cd7
-  __TEXT.__objc_methtype: 0x3f0a6
-  __TEXT.__objc_stubs: 0xfbb60
-  __DATA_CONST.__got: 0x4f10
+  __TEXT.__objc_classname: 0x156bd
+  __TEXT.__objc_methname: 0x153f77
+  __TEXT.__objc_methtype: 0x3f0b9
+  __TEXT.__objc_stubs: 0xfbda0
+  __DATA_CONST.__got: 0x4f18
   __DATA_CONST.__const: 0xa188
-  __DATA_CONST.__objc_classlist: 0x4798
+  __DATA_CONST.__objc_classlist: 0x47b0
   __DATA_CONST.__objc_nlclslist: 0x20
   __DATA_CONST.__objc_catlist: 0x1e0
-  __DATA_CONST.__objc_protolist: 0xf90
+  __DATA_CONST.__objc_protolist: 0xf98
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4caf0
+  __DATA_CONST.__objc_selrefs: 0x4cb90
   __DATA_CONST.__objc_protorefs: 0x558
-  __DATA_CONST.__objc_superrefs: 0x3cd0
+  __DATA_CONST.__objc_superrefs: 0x3ce8
   __DATA_CONST.__objc_arraydata: 0x4050
   __AUTH_CONST.__auth_got: 0x7ed8
-  __AUTH_CONST.__const: 0x36070
-  __AUTH_CONST.__cfstring: 0x97640
-  __AUTH_CONST.__objc_const: 0xf2f50
+  __AUTH_CONST.__const: 0x36100
+  __AUTH_CONST.__cfstring: 0x97740
+  __AUTH_CONST.__objc_const: 0xf3448
   __AUTH_CONST.__objc_intobj: 0x2d00
   __AUTH_CONST.__objc_dictobj: 0x7a8
   __AUTH_CONST.__objc_doubleobj: 0x3c0
   __AUTH_CONST.__objc_arrayobj: 0x19f8
   __AUTH_CONST.__objc_floatobj: 0x20
-  __AUTH.__objc_data: 0xf420
+  __AUTH.__objc_data: 0xf510
   __AUTH.__data: 0x4238
-  __DATA.__objc_ivar: 0x72b4
-  __DATA.__data: 0x10468
+  __DATA.__objc_ivar: 0x72dc
+  __DATA.__data: 0x104c8
   __DATA.__crash_info: 0x40
   __DATA.__bss: 0x2b318
   __DATA.__common: 0xee4
-  __DATA_DIRTY.__objc_ivar: 0x44c8
+  __DATA_DIRTY.__objc_ivar: 0x44cc
   __DATA_DIRTY.__objc_data: 0x22970
   __DATA_DIRTY.__data: 0xab8
   __DATA_DIRTY.__common: 0x1e0

   - /usr/lib/swift/libswiftsimd.dylib
   - /usr/lib/swift/libswiftsys_time.dylib
   - /usr/lib/swift/libswiftunistd.dylib
-  Functions: 87298
-  Symbols:   146776
-  CStrings:  83059
+  Functions: 87341
+  Symbols:   146884
+  CStrings:  83119
 
Symbols:
+ -[NSOSPFileSelection .cxx_destruct]
+ -[NSOSPFileSelection URL]
+ -[NSOSPFileSelection URLs]
+ -[NSOSPFileSelection errorWithCode:forEntry:]
+ -[NSOSPFileSelection extensionsWithSandboxPermissions:auditToken:error:]
+ -[NSOSPFileSelection filename]
+ -[NSOSPFileSelection initWithFolderURL:filename:]
+ -[NSOSPFileSelection initWithURLs:]
+ -[NSOSPFileSelection invalidURLs]
+ -[NSOSPFileSelection setFilename:]
+ -[NSOSPFileSelection validate:]
+ -[NSOSPOpenEntry .cxx_destruct]
+ -[NSOSPOpenEntry extensionFlags]
+ -[NSOSPOpenEntry extensionPath]
+ -[NSOSPOpenEntry filename]
+ -[NSOSPOpenEntry initWithPathURL:]
+ -[NSOSPOpenEntry isUsefulAtIssuedPath:]
+ -[NSOSPOpenEntry isValid]
+ -[NSOSPOpenEntry pathURL]
+ -[NSOSPOpenEntry setFilename:]
+ -[NSOSPSaveEntry .cxx_destruct]
+ -[NSOSPSaveEntry _updateReferenceURL]
+ -[NSOSPSaveEntry extensionFlags]
+ -[NSOSPSaveEntry extensionPath]
+ -[NSOSPSaveEntry filename]
+ -[NSOSPSaveEntry initWithFolderURL:filename:]
+ -[NSOSPSaveEntry isUsefulAtIssuedPath:]
+ -[NSOSPSaveEntry isValid]
+ -[NSOSPSaveEntry pathURL]
+ -[NSOSPSaveEntry setFilename:]
+ -[NSOpenPanel _isKeyWithNewDocumentDelegate]
+ -[NSOpenPanel doesNotRecognizeSelector:]
+ -[NSOpenPanel respondsToSelector:]
+ -[NSOpenPanel validateMenuItem:]
+ -[NSRemoteSavePanel _cancelAndCreateNewDocument:]
+ -[NSRemoteSavePanel _createNewDocumentWithFileSelection:]
+ -[NSRemoteSavePanel _issueSandboxExtensionForNewFile:]
+ -[NSRemoteSavePanel _issueSandboxExtensionsForFileSelection:]
+ -[NSRemoteSavePanel _issueSandboxExtensionsForURLs:]
+ -[NSRemoteSavePanel _openPathsWereChangedAlert:]
+ -[NSRemoteSavePanel _savePathWasChangedAlert:]
+ -[NSRemoteSavePanel _showSandboxExtensionsError:]
+ -[NSRemoteSavePanel fileSelection]
+ -[NSRemoteSavePanel setFileSelection:]
+ GCC_except_table357
+ GCC_except_table396
+ GCC_except_table498
+ GCC_except_table508
+ _OBJC_CLASS_$_NSOSPFileSelection
+ _OBJC_CLASS_$_NSOSPOpenEntry
+ _OBJC_CLASS_$_NSOSPSaveEntry
+ _OBJC_IVAR_$_NSOSPFileSelection._entries
+ _OBJC_IVAR_$_NSOSPFileSelection._extensions
+ _OBJC_IVAR_$_NSOSPFileSelection._invalidURLs
+ _OBJC_IVAR_$_NSOSPFileSelection._state
+ _OBJC_IVAR_$_NSOSPOpenEntry._pathURL
+ _OBJC_IVAR_$_NSOSPOpenEntry._referenceURL
+ _OBJC_IVAR_$_NSOSPSaveEntry._fileReferenceURL
+ _OBJC_IVAR_$_NSOSPSaveEntry._folderReferenceURL
+ _OBJC_IVAR_$_NSOSPSaveEntry._isSymlink
+ _OBJC_IVAR_$_NSOSPSaveEntry._pathURL
+ _OBJC_METACLASS_$_NSOSPFileSelection
+ _OBJC_METACLASS_$_NSOSPOpenEntry
+ _OBJC_METACLASS_$_NSOSPSaveEntry
+ _SANDBOX_EXTENSION_CANONICAL
+ __EntryReferenceURL
+ __FolderReferenceURL
+ __NSResolveSymlinksInPath
+ __NoFollowPathForURL
+ __OBJC_$_INSTANCE_METHODS_NSOSPFileSelection
+ __OBJC_$_INSTANCE_METHODS_NSOSPOpenEntry
+ __OBJC_$_INSTANCE_METHODS_NSOSPSaveEntry
+ __OBJC_$_INSTANCE_VARIABLES_NSOSPFileSelection
+ __OBJC_$_INSTANCE_VARIABLES_NSOSPOpenEntry
+ __OBJC_$_INSTANCE_VARIABLES_NSOSPSaveEntry
+ __OBJC_$_PROP_LIST_NSOSPFileSelection
+ __OBJC_$_PROP_LIST_NSOSPFileSelectionEntry
+ __OBJC_$_PROP_LIST_NSOSPOpenEntry
+ __OBJC_$_PROP_LIST_NSOSPSaveEntry
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSOSPFileSelectionEntry
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSOSPFileSelectionEntry
+ __OBJC_$_PROTOCOL_REFS_NSOSPFileSelectionEntry
+ __OBJC_CLASS_PROTOCOLS_$_NSOSPOpenEntry
+ __OBJC_CLASS_PROTOCOLS_$_NSOSPSaveEntry
+ __OBJC_CLASS_RO_$_NSOSPFileSelection
+ __OBJC_CLASS_RO_$_NSOSPOpenEntry
+ __OBJC_CLASS_RO_$_NSOSPSaveEntry
+ __OBJC_LABEL_PROTOCOL_$_NSOSPFileSelectionEntry
+ __OBJC_METACLASS_RO_$_NSOSPFileSelection
+ __OBJC_METACLASS_RO_$_NSOSPOpenEntry
+ __OBJC_METACLASS_RO_$_NSOSPSaveEntry
+ __OBJC_PROTOCOL_$_NSOSPFileSelectionEntry
+ __PathByRemovingNoFollowPrefix
+ __ResolvedReferenceURL
+ ___49-[NSRemoteSavePanel _cancelAndCreateNewDocument:]_block_invoke
+ ___49-[NSRemoteSavePanel _showSandboxExtensionsError:]_block_invoke
+ ___56-[NSRemoteSavePanel _continueDismissingAfterValidCheck:]_block_invoke
+ ___block_descriptor_48_ea8_32s40w_e18_v16?0"NSString"8l
+ ___block_descriptor_64_ea8_32s40s48bs56r_e18_v16?0"NSString"8l
+ ___block_descriptor_80_ea8_32s40s48s56bs64r72w_e5_v8?0l
+ _objc_msgSend$_createNewDocumentWithFileSelection:
+ _objc_msgSend$_isKeyWithNewDocumentDelegate
+ _objc_msgSend$_issueSandboxExtensionsForFileSelection:
+ _objc_msgSend$_openPathsWereChangedAlert:
+ _objc_msgSend$_savePathWasChangedAlert:
+ _objc_msgSend$_showSandboxExtensionsError:
+ _objc_msgSend$_updateReferenceURL
+ _objc_msgSend$errorWithCode:forEntry:
+ _objc_msgSend$extensionFlags
+ _objc_msgSend$extensionPath
+ _objc_msgSend$extensionsWithSandboxPermissions:auditToken:error:
+ _objc_msgSend$fileReferenceURL
+ _objc_msgSend$fileSelection
+ _objc_msgSend$initWithFolderURL:filename:
+ _objc_msgSend$initWithPathURL:
+ _objc_msgSend$invalidURLs
+ _objc_msgSend$isUsefulAtIssuedPath:
+ _objc_msgSend$pathURL
+ _objc_msgSend$sandboxExtensions
+ _objc_msgSend$setFileSelection:
+ _objc_msgSend$validate:
- -[NSRemoteOpenPanel newDocument:]
- -[NSRemoteSavePanel _createNewDocumentWithName:]
- -[NSRemoteSavePanel _generateFileInfoForPaths:sandboxPermissions:auditToken:outError:]
- -[NSRemoteSavePanel _getOutOfTheWayAndPostNewDocumentAction:]
- -[NSRemoteSavePanel _issueSandboxExtensionsToHostForURLs:]
- -[NSRemoteSavePanel _shouldIssueBlanketExtensions]
- GCC_except_table397
- GCC_except_table515
- ___58-[NSRemoteSavePanel _issueSandboxExtensionsToHostForURLs:]_block_invoke
- ___61-[NSRemoteSavePanel _getOutOfTheWayAndPostNewDocumentAction:]_block_invoke
- _objc_msgSend$_generateFileInfoForPaths:sandboxPermissions:auditToken:outError:
- _objc_msgSend$_issueSandboxExtensionsToHostForURLs:
- _objc_msgSend$_shouldIssueBlanketExtensions
CStrings:
+ "(path was nil)"
+ "-[NSOSPFileSelection extensionsWithSandboxPermissions:auditToken:error:]"
+ "/.nofollow"
+ "@\"NSOSPFileSelection\""
+ "@64@0:8r*16{?=[8I]}24^@56"
+ "A different file is at the path the sandbox extension was issued for. %{private}@"
+ "Cancel Open"
+ "Cancel Save"
+ "Cannot create a new document. The folder does not exist. %{private}@"
+ "Cannot create sandbox extensions. The files have not been validated."
+ "Cannot open files."
+ "Cannot save to folder “%@”."
+ "Cannot save. The folder does not exist, or there is no file name. %{private}@"
+ "Cannot set the filename. This is not a save panel selection."
+ "File to be opened does not exist. %{private}@"
+ "Ignoring retry request before displaying the panel. The panel has not been displayed."
+ "NSOSPFileSelection"
+ "NSOSPFileSelection.m"
+ "NSOSPFileSelectionEntry"
+ "NSOSPOpenEntry"
+ "NSOSPSaveEntry"
+ "Not a file URL. %{private}@"
+ "OKed the open/save panel but there were no validated URLs."
+ "Save folder does not exist. %{private}@"
+ "T@\"NSArray\",R,N,V_invalidURLs"
+ "T@\"NSOSPFileSelection\",&,N,V_fileSelection"
+ "T@\"NSURL\",R,C,N"
+ "T@\"NSURL\",R,C,N,V_pathURL"
+ "T@\"NSURL\",R,N"
+ "The file is not the file that was chosen. %{private}@"
+ "The folder’s location was changed while it was being saved. That may be a security problem. The new location is “%@”. For security, the save will be canceled."
+ "The location of one or more files was changed while they were being opened. That may be a security problem. For security, the open will be canceled."
+ "The selected files do not exist and cannot be opened."
+ "The user's path no longer leads to the file the sandbox extension was issued for. %{private}@ was issued for %{private}@"
+ "There is no folder or filename to save to. %{private}@ %{private}@"
+ "_cancelAndCreateNewDocument:"
+ "_createNewDocumentWithFileSelection:"
+ "_entries"
+ "_extensions"
+ "_fileReferenceURL"
+ "_fileSelection"
+ "_folderReferenceURL"
+ "_invalidURLs"
+ "_isKeyWithNewDocumentDelegate"
+ "_isSymlink"
+ "_issueSandboxExtensionForNewFile:"
+ "_issueSandboxExtensionsForFileSelection:"
+ "_issueSandboxExtensionsForURLs:"
+ "_openPathsWereChangedAlert:"
+ "_pathURL"
+ "_referenceURL"
+ "_savePathWasChangedAlert:"
+ "_showSandboxExtensionsError:"
+ "_updateReferenceURL"
+ "errorWithCode:forEntry:"
+ "extensionFlags"
+ "extensionPath"
+ "extensionsWithSandboxPermissions:auditToken:error:"
+ "fileReferenceURL"
+ "fileSelection"
+ "initWithFolderURL:filename:"
+ "initWithPathURL:"
+ "invalidURLs"
+ "isUsefulAtIssuedPath:"
+ "pathURL"
+ "sandbox_extension_issue_file_to_process failed for: %{private}@"
+ "setFileSelection:"
+ "validate:"
- "-[NSRemoteSavePanel _generateFileInfoForPaths:sandboxPermissions:auditToken:outError:]"
- "@72@0:8@16r*24{?=[8I]}32^@64"
- "Cannot dismiss save panel with OK. Current URL is nil."
- "_generateFileInfoForPaths:sandboxPermissions:auditToken:outError:"
- "_issueSandboxExtensionsToHostForURLs:"
- "_shouldIssueBlanketExtensions"
- "no urls to generate file info for"
- "sandbox_extension_issue_file_to_process failed for: %@"
```
