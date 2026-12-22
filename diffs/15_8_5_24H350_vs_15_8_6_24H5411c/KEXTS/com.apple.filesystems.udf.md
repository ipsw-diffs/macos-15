## com.apple.filesystems.udf

> `com.apple.filesystems.udf`

```diff

-319.0.0.703.8
+319.0.0.704.7
   __TEXT.__const: 0x1b28
-  __TEXT.__cstring: 0x3315
-  __TEXT_EXEC.__text: 0x30534
+  __TEXT.__cstring: 0x34f5
+  __TEXT_EXEC.__text: 0x306c8
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x4f8
   __DATA.__common: 0x4d8

   __DATA_CONST.__kalloc_var: 0xa0
   Functions: 860
   Symbols:   1179
-  CStrings:  361
+  CStrings:  370
 
Functions:
~ __ZN12UDFAllocDesc15AppendAllocDescEtjxjPi : 1104 -> 1116
~ __Z15UDFCalcTagCkSumPvj : 112 -> 180
~ __ZN8DynArray6InsertEmPv : 188 -> 192
~ __Z16UDFInitFileEntryP8UDFMountPhttt14UDFLogicalAddr14UDFICBFileTypetjjjtyRK11UDFEntityIDyRK12UDFTimestampb : 848 -> 852
~ __ZN16UDFStreamDirNodeC2EP8UDFMountRK14UDFLogicalAddrjP11UDFFileNodePKctPhb : 372 -> 412
~ __ZN22UDFForgedStreamDirNodeC2EP8UDFMountRK14UDFLogicalAddrjP11UDFFileNodePKctPh : 164 -> 172
~ __Z13CreateUDFNodeP8UDFMountj13UDFNodeIdTypePKcmP7UDFNodexPK14UDFLogicalAddrPS5_ : 980 -> 1020
~ __ZN19UDFVirtualPartition11AllocExtentExjPjS0_Pibj : 460 -> 528
~ __ZN19UDFVirtualPartition10FreeExtentEjjPi : 156 -> 248
~ __ZN19UDFVirtualPartition8PostInitEv : 1408 -> 1428
~ __ZN9UDFBitmapC2EP8UDFMounttjjt : 800 -> 840
~ __ZN9UDFBitmap4GrowEtjj : 464 -> 472
CStrings:
+ "Creating stream dir node with invalid parent node type %d"
+ "The VAT entries start at a misaligned offset %hu"
+ "UDFCalcTagCkSum: CRC length %u exceeds buffer of %u bytes"
+ "UDFCalcTagCkSum: buffer of %u bytes is smaller than a tag"
+ "UDFVirtualPartition::FreeExtent: VAT page %zu for blknum %u out of range"
+ "UDFVirtualPartition::FreeExtent: blknum %u out of range"
+ "VAT entry %u does not fit in a VAT page"
+ "invalid metadata bitmap tag: id %u crcLen %u"
+ "stream dir has invalid parent node type %d"
```
