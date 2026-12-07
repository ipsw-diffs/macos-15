## AppleProResHWDecoder

> `/System/Library/Video/Plug-Ins/AppleProResHWDecoder.bundle/Contents/MacOS/AppleProResHWDecoder`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`

```diff

 477.0.0.0.0
-  __TEXT.__text: 0x21824
+  __TEXT.__text: 0x21dec
   __TEXT.__auth_stubs: 0xa30
   __TEXT.__const: 0x74120
-  __TEXT.__gcc_except_tab: 0x454
-  __TEXT.__cstring: 0x1100
-  __TEXT.__oslogstring: 0x3b8e
+  __TEXT.__gcc_except_tab: 0x470
+  __TEXT.__cstring: 0x1148
+  __TEXT.__oslogstring: 0x3dc1
   __TEXT.__unwind_info: 0x400
   __DATA_CONST.__auth_got: 0x520
   __DATA_CONST.__got: 0x1e0

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/Versions/A/CoreAnalytics
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
-  Functions: 464
+  Functions: 470
   Symbols:   230
-  CStrings:  361
+  CStrings:  370
 
CStrings:
+ "ERROR AppleProResHW (0x%x): %d: %s(): AppleProResHW: GetSubFrameInfo failed for YCbCr\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetDecodeChunkInfo failed (%d) for RAW\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetSubFrameInfo failed for RAW\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetSubFrameSliceInfo failed (%d) for YCbCr\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): Slice data for subframe %d picture %d exceeds frameSize %u\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): number of subframes (%d) exceeds maximum limit\n"
+ "ERROR AppleProResHW: %d: %s(): failed to make subframe Id=%d\n"
+ "ProResDecoder_GetSubFrameInfo"
+ "ProResDecoder_GetSubFramePictureSliceInfo"
```
