## AppleVideoDecoder

> `/System/Library/Video/Plug-Ins/AppleVideoDecoder.bundle/Contents/MacOS/AppleVideoDecoder`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`

```diff

 871.0.0.0.0
-  __TEXT.__text: 0x1547dc
+  __TEXT.__text: 0x154b28
   __TEXT.__auth_stubs: 0xeb0
   __TEXT.__const: 0xc1df
-  __TEXT.__oslogstring: 0xff4f
-  __TEXT.__cstring: 0x5d72
+  __TEXT.__oslogstring: 0x1010c
+  __TEXT.__cstring: 0x5dc6
   __TEXT.__gcc_except_tab: 0x8dc
   __TEXT.__unwind_info: 0x1970
   __DATA_CONST.__auth_got: 0x760

   - /usr/lib/libobjc.A.dylib
   Functions: 2254
   Symbols:   349
-  CStrings:  1911
+  CStrings:  1921
 
Functions:
~ sub_d538c : 2152 -> 2252
~ sub_e4a64 -> sub_e4ac8 : 1360 -> 1484
~ sub_ebee8 -> sub_ebfc8 : 7496 -> 7564
~ sub_1161f0 -> sub_116314 : 2424 -> 2812
~ sub_11a568 -> sub_11a810 : 10840 -> 11004
CStrings:
+ "17:18:47"
+ "17:18:48"
+ "17:18:49"
+ "AppleAVD: ERROR: %u reference pictures already marked, cannot add another\n"
+ "AppleAVD: ERROR: [pred] rps->NumDeltaPocs >= HEVC_MAX_DPB, is %d"
+ "AppleAVD: ERROR: [pred] rps->NumNegativePics >= HEVC_MAX_DPB, is %d"
+ "AppleAVD: ERROR: [pred] rps->NumPositivePics >= HEVC_MAX_DPB, is %d"
+ "AppleAVD: ERROR: rps->NumNegativePics >= HEVC_MAX_DPB, is %d"
+ "AppleAVD: ERROR: rps->NumPositivePics >= HEVC_MAX_DPB, is %d"
+ "AppleAVD: tile %u size header past buffer end\n"
+ "Nov 20 2026"
+ "reference count exceeds AvcRefPrms bound"
+ "slice->short_term_ref_pic_set_idx"
- "21:04:15"
- "21:04:16"
- "Nov 17 2026"
```
