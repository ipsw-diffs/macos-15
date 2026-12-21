## com.apple.filesystems.udf

> `com.apple.filesystems.udf`

```diff

-319.0.0.704.7
+319.0.0.703.8
   __TEXT.__const: 0x1b28
-  __TEXT.__cstring: 0x34f5
-  __TEXT_EXEC.__text: 0x306c8
+  __TEXT.__cstring: 0x3315
+  __TEXT_EXEC.__text: 0x30534
   __TEXT_EXEC.__auth_stubs: 0x0
   __DATA.__data: 0x4f8
   __DATA.__common: 0x4d8

   __DATA_CONST.__kalloc_var: 0xa0
   Functions: 860
   Symbols:   1179
-  CStrings:  370
+  CStrings:  361
 
Functions:
~ __ZN12UDFAllocDesc15AppendAllocDescEtjxjPi : 1116 -> 1104
~ __Z15UDFCalcTagCkSumPvj : 180 -> 112
~ __ZN8DynArray6InsertEmPv : 192 -> 188
~ __Z16UDFInitFileEntryP8UDFMountPhttt14UDFLogicalAddr14UDFICBFileTypetjjjtyRK11UDFEntityIDyRK12UDFTimestampb : 852 -> 848
~ __ZN16UDFStreamDirNodeC2EP8UDFMountRK14UDFLogicalAddrjP11UDFFileNodePKctPhb : 412 -> 372
~ __ZN22UDFForgedStreamDirNodeC2EP8UDFMountRK14UDFLogicalAddrjP11UDFFileNodePKctPh : 172 -> 164
~ __Z13CreateUDFNodeP8UDFMountj13UDFNodeIdTypePKcmP7UDFNodexPK14UDFLogicalAddrPS5_ : 1020 -> 980
~ __ZN19UDFVirtualPartition11AllocExtentExjPjS0_Pibj : 528 -> 460
~ __ZN19UDFVirtualPartition10FreeExtentEjjPi : 248 -> 156
~ __ZN19UDFVirtualPartition8PostInitEv : 1428 -> 1408
~ __ZN9UDFBitmapC2EP8UDFMounttjjt : 840 -> 800
~ __ZN9UDFBitmap4GrowEtjj : 472 -> 464
CStrings:
- "Creating stream dir node with invalid parent node type %d"
- "The VAT entries start at a misaligned offset %hu"
- "UDFCalcTagCkSum: CRC length %u exceeds buffer of %u bytes"
- "UDFCalcTagCkSum: buffer of %u bytes is smaller than a tag"
- "UDFVirtualPartition::FreeExtent: VAT page %zu for blknum %u out of range"
- "UDFVirtualPartition::FreeExtent: blknum %u out of range"
- "VAT entry %u does not fit in a VAT page"
- "invalid metadata bitmap tag: id %u crcLen %u"
- "stream dir has invalid parent node type %d"
```
