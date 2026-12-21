## cl-llvm-link

> `/System/Library/PrivateFrameworks/GPUCompiler.framework/Versions/A/Libraries/cl-llvm-link`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__const`

```diff

 51.5.0.0.0
-  __TEXT.__text: 0x102aa8
-  __TEXT.__stubs: 0x588
+  __TEXT.__text: 0x10031c
+  __TEXT.__stubs: 0x570
   __TEXT.__init_offsets: 0x34
   __TEXT.__cstring: 0x20e63
   __TEXT.__const: 0x965b
-  __DATA_CONST.__got: 0x458
-  __DATA_CONST.__const: 0xbea8
+  __DATA_CONST.__got: 0x448
+  __DATA_CONST.__const: 0xbe48
   __DATA.__data: 0x60
-  __DATA.__bss: 0x1e68
+  __DATA.__bss: 0x1e70
   __DATA.__common: 0x20
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
-  Functions: 2222
-  Symbols:   3027
+  Functions: 2221
+  Symbols:   3024
   CStrings:  5442
 
Symbols:
+ __ZN4llvm2cl6parserIPKNS_8PassInfoEE16addLiteralOptionIS4_EEvPKcRKT_S8_
+ __ZN4llvm5ValIDD1Ev
+ __ZN4llvm8LLParser10ParseValueEPNS_4TypeERPNS_5ValueEPNS0_16PerFunctionStateE
+ __ZN4llvm8LLParser22ParseTypeAndBasicBlockERPNS_10BasicBlockERNS0_16PerFunctionStateE
+ __ZNSt3__114__split_bufferINS_4pairIN4llvm5ValIDEPNS2_11GlobalValueEEERNS_9allocatorIS6_EEE17__destruct_at_endB8nn190102EPS6_
+ __ZNSt3__119__allocator_destroyB8nn190102INS_9allocatorINS_4pairIN4llvm5ValIDEPNS3_11GlobalValueEEEEEPS7_S9_EEvRT_T0_T1_
+ __ZNSt3__14pairIKN4llvm5ValIDENS_6vectorINS0_IS2_PNS1_11GlobalValueEEENS_9allocatorIS7_EEEEED2Ev
+ __ZNSt3__14pairIN4llvm5ValIDEPNS1_11GlobalValueEED1Ev
+ __ZNSt3__14pairIN4llvm5ValIDEPNS1_14GlobalVariableEED1Ev
+ __ZNSt3__16vectorINS_4pairIN4llvm5ValIDEPNS2_11GlobalValueEEENS_9allocatorIS6_EEE22__base_destruct_at_endB8nn190102EPS6_
+ __ZdaPv
+ __Znam
+ _calloc
+ _malloc
+ _realloc
- __ZN4llvm23SmallVectorTemplateBaseINS_2cl6parserIPKNS_8PassInfoEE10OptionInfoELb0EE9push_backERKS7_
- __ZN4llvm2cl15OptionValueCopyIN12_GLOBAL__N_114PassDebugLevelEED0Ev
- __ZN4llvm2cl15OptionValueCopyIN12_GLOBAL__N_114PassDebugLevelEED1Ev
- __ZN4llvm2cl15OptionValueCopyIPKNS_8PassInfoEED0Ev
- __ZN4llvm2cl15OptionValueCopyIPKNS_8PassInfoEED1Ev
- __ZN4llvm5APIntC1ERKS0_
- __ZN4llvm5ValIDD2Ev
- __ZN4llvm7APFloat26initFromF80LongDoubleAPIntERKNS_5APIntE
- __ZNSt3__16__treeINS_12__value_typeIN4llvm5ValIDENS_6vectorINS_4pairIS3_PNS2_11GlobalValueEEENS_9allocatorIS8_EEEEEENS_19__map_value_compareIS3_SC_NS_4lessIS3_EELb1EEENS9_ISC_EEE5eraseENS_21__tree_const_iteratorISC_PNS_11__tree_nodeISC_PvEElEE
- __ZTVN4llvm2cl15OptionValueCopyIN12_GLOBAL__N_114PassDebugLevelEEE
- __ZTVN4llvm2cl15OptionValueCopyIPKNS_8PassInfoEEE
- __ZdaPvSt19__type_descriptor_t
- __ZdlPvSt19__type_descriptor_t
- __ZnamSt19__type_descriptor_t
- __ZnwmSt19__type_descriptor_t
- _malloc_type_calloc
- _malloc_type_malloc
- _malloc_type_realloc
```
