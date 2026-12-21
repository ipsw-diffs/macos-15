## CMCapture

> `/System/Library/PrivateFrameworks/CMCapture.framework/Versions/A/CMCapture`

```diff

-587.140.13.0.11
-  __TEXT.__text: 0x342210
-  __TEXT.__auth_stubs: 0x3ca0
+587.140.13.0.0
+  __TEXT.__text: 0x340884
+  __TEXT.__auth_stubs: 0x3c40
   __TEXT.__objc_methlist: 0x20dac
-  __TEXT.__const: 0x1420d8
-  __TEXT.__cstring: 0x49d3e
-  __TEXT.__oslogstring: 0x1881a
+  __TEXT.__const: 0x1420c8
+  __TEXT.__cstring: 0x48d83
+  __TEXT.__oslogstring: 0x18721
   __TEXT.__gcc_except_tab: 0x10c8
   __TEXT.__dlopen_cstrs: 0xa8
   __TEXT.__ustring: 0xc
-  __TEXT.__unwind_info: 0x7e28
+  __TEXT.__unwind_info: 0x7de0
   __TEXT.__objc_classname: 0x46cb
   __TEXT.__objc_methname: 0x72e35
   __TEXT.__objc_methtype: 0xd1e6
   __TEXT.__objc_stubs: 0x2d840
   __DATA_CONST.__got: 0x5588
-  __DATA_CONST.__const: 0x49b8
+  __DATA_CONST.__const: 0x4998
   __DATA_CONST.__objc_classlist: 0x1028
   __DATA_CONST.__objc_catlist: 0x10
   __DATA_CONST.__objc_protolist: 0x258

   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0xf48
   __DATA_CONST.__objc_arraydata: 0x12b0
-  __AUTH_CONST.__auth_got: 0x1e60
-  __AUTH_CONST.__const: 0x4920
+  __AUTH_CONST.__auth_got: 0x1e30
+  __AUTH_CONST.__const: 0x4890
   __AUTH_CONST.__cfstring: 0x2d1a0
   __AUTH_CONST.__objc_const: 0x5ccd8
   __AUTH_CONST.__objc_intobj: 0x2fa0

   __DATA.__objc_ivar: 0x6e5c
   __DATA.__data: 0x2c04
   __DATA.__common: 0xa40
-  __DATA.__bss: 0x18b3
+  __DATA.__bss: 0x18a3
   __DATA_DIRTY.__objc_data: 0x64a0
   __DATA_DIRTY.__data: 0x30
   - /System/Library/Frameworks/Accelerate.framework/Versions/A/Accelerate

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 18296
-  Symbols:   37999
-  CStrings:  26031
+  Functions: 18263
+  Symbols:   37974
+  CStrings:  25967
 
Symbols:
- _CFStringCreateWithBytes
- _CFStringGetCString
- _CMBlockBufferCreateEmpty
- _FigRemoteQueueReceiverCreateFromXPCObjectWithOptions
- _FigRemoteQueueReceiverIsSenderTrusted
- _FigSharedMemBlockAllocatedByCreator
- ___copy_helper_block_8_32r
- ___copy_helper_block_8_32r40r
- ___copy_helper_block_8_32r40r48r
- ___destroy_helper_block_8_32r
- ___destroy_helper_block_8_32r40r
- ___destroy_helper_block_8_32r40r48r
- ___memmove_chk
- ___rqSenderEnqueue_block_invoke
- ___rqSenderReset_block_invoke_2
- _memchr
- _roDeserializeDictionaryData
- _roResolveReceivedPointer
- _roStorageGetDataPointer
- _rqInvariantViolated
- _rqSenderHandlePeerTermination
- _sRegionRegistry
- _sRegionRegistryLock
- _shmemBlockGetHeader
- _vsnprintf
CStrings:
+ "blkHdr->magic == 'shbk'"
+ "blkHdr->useCount > 0"
+ "count <= sender->queueData->count"
+ "count <= sender->totalCapacity"
+ "description=CameraCapture-587.140.13"
+ "fcntl(sender->recvPipe[0], 4, 0x00000004) != -1"
+ "fcntl(sender->sendPipe[0], 4, 0x00000004) != -1 && fcntl(sender->sendPipe[1], 4, 0x00000004) != -1"
+ "fcntl(sender->sendPipe[1], 73, 1) != -1"
+ "newElements"
+ "offset"
+ "sender->queueData->count > 0"
+ "sender->queueData->countsByType[messg.msgType] > 0"
+ "sender->queueData->countsByType[msgType] > 0"
+ "sender->recvPipe[1] >= 0"
- "%p isn't a block of the message's region %p"
- "(sender->head + (uint32_t)count) % sender->totalCapacity == sender->tail"
- "({ Boolean rqInvariantHolds = (FigSharedMemBlockGetRegion( (void*)(uintptr_t)copy->remotePtr ) == region) ? 1 : 0; if (__builtin_expect(!rqInvariantHolds, 0)) rqInvariantViolated(\"FigSharedMemBlockGetRegion( (void*)(uintptr_t)copy->remotePtr ) == region\", 1667, \"message data %p isn't a block of the message's region\", (void*)(uintptr_t)copy->remotePtr); rqInvariantHolds; })"
- "({ Boolean rqInvariantHolds = (addr == 0 || senderTrusted) ? 1 : 0; if (__builtin_expect(!rqInvariantHolds, 0)) rqInvariantViolated(\"addr == 0 || senderTrusted\", 1757, \"untrusted sender supplied the absolute queue address 0x%llx\", (unsigned long long)addr); rqInvariantHolds; })"
- "({ Boolean rqInvariantHolds = (end != ((void*)0)) ? 1 : 0; if (__builtin_expect(!rqInvariantHolds, 0)) rqInvariantViolated(\"end != NULL\", 287, \"name string %p isn't terminated inside its block\", cachePtr); rqInvariantHolds; })"
- "({ Boolean rqInvariantHolds = (header.magic == kRemoteOperationOSType) ? 1 : 0; if (__builtin_expect(!rqInvariantHolds, 0)) rqInvariantViolated(\"header.magic == kRemoteOperationOSType\", 1637, \"message %p doesn't hold an operation\", messg->ptr); rqInvariantHolds; })"
- "({ Boolean rqInvariantHolds = (region && usable >= sizeof(roStorage)) ? 1 : 0; if (__builtin_expect(!rqInvariantHolds, 0)) rqInvariantViolated(\"region && usable >= sizeof(roStorage)\", 1634, \"message %p isn't a block holding an operation (usable size %zu)\", messg->ptr, usable); rqInvariantHolds; })"
- "<<<< FigRemoteOperation >>>> %s: FigRemoteOperation: %{public}s [%{public}s] (line %d)"
- "<<<< FigRemoteQueue >>>> %s: FigRemoteQueue: %{public}s [%{public}s] (line %d)"
- "<<<< FigSharedMemPool >>>> %s: FigSharedMemPool: %{public}s [%{public}s] (line %d)"
- "FigSharedMemBlockGetRegion( (void*)(uintptr_t)copy->remotePtr ) == region"
- "FigSharedMemBlockGetRegion( ptr ) == FigSharedMemBlockGetRegion( opData )"
- "FigSharedMemBlockGetRegion( ptr ) == context->messageRegion"
- "FigSharedMemBlockGetRegion((void *)(uintptr_t)element.remoteAddr) == recver->queueRegion"
- "FigSharedMemBlockRetain( opPtr )"
- "addr == 0 || senderTrusted"
- "allocationRegion && allocationRegion == FigSharedMemBlockGetRegion( opData )"
- "assertion failed"
- "blkHdr"
- "block %p has %zu usable bytes, %zu needed"
- "callbacks != NULL"
- "context && context->messageRegion"
- "count <= sender->count"
- "count >= 0 && (size_t)count <= capacity"
- "dequeue index %d does not match expected %d, retiring expected slot"
- "dequeue with nothing outstanding, ignoring"
- "description=CameraCapture-587.140.13.0.11"
- "drained %d entries but only %d outstanding"
- "drained index %d does not match ring position %d"
- "drained.entries[i] == index"
- "dropping flat dictionary attachment '%s' from an untrusted sender"
- "element.msgType < kFigRemoteQueueMessageType_Count"
- "end != NULL"
- "expected a dictionary property list"
- "fcntl(sender->recvPipe[(0)], 4, 0x00000004) != -1"
- "fcntl(sender->sendPipe[(0)], 4, 0x00000004) != -1 && fcntl(sender->sendPipe[(1)], 4, 0x00000004) != -1"
- "fcntl(sender->sendPipe[(1)], 73, 1) != -1"
- "head < recver->queueCapacity"
- "head == sender->head"
- "header.magic == kRemoteOperationOSType"
- "message %p doesn't hold an operation"
- "message %p isn't a block holding an operation (usable size %zu)"
- "message %p lists %p, which isn't in its shared region"
- "message %p refers to %p, which isn't in its shared region"
- "message block 0x%llx is not in the queue's region"
- "message data %p isn't a block of the message's region"
- "message type %u out of range"
- "name && op->opDictionaryPayload.payload"
- "name string %p isn't terminated inside its block"
- "newElements && newSlots"
- "no message region to resolve %p against"
- "offset && offset < FigSharedMemPoolSharedRegionGetSize(region)"
- "plist && CFGetTypeID( plist ) == CFDictionaryGetTypeID()"
- "recver->queueData"
- "recver->queueData->magic == 'shmq'"
- "recver->queueRegion && (region == ((void*)0) || recver->queueRegion == region)"
- "region && usable >= sizeof(roStorage)"
- "release of %p, which is not a block in a known shared region, ignoring"
- "release of block %p with use count %d, ignoring"
- "retain of %p, which is not a block in a known shared region, ignoring"
- "retain of block %p with use count %d, ignoring"
- "roSenderIsTrusted( context )"
- "rqInvariantViolated"
- "rqSenderHandlePeerTermination"
- "sample buffer message %p claims %d shared allocations, room for %zu"
- "sender index %u out of range (capacity %u), treating peer as terminated"
- "sender->count > 0"
- "sender->countsByType[msgType] > 0"
- "sender->recvPipe[(1)] >= 0"
- "sender->slots"
- "sender->totalCapacity > 0"
- "unsupported FigRemoteOperationType %d"
- "unsupported FigRemoteOperationType %d for incoming message %p"
- "untrusted sender supplied the absolute queue address 0x%llx"
- "usable >= minUsableSize"
- "usable >= needed"
- "usable >= sizeof(live)"
- "usable >= sizeof(struct sharedQueue)"
```
