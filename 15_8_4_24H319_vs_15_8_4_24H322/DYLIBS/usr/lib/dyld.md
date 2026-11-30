## dyld

> `/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff
CStrings:
+ "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Mon Nov 16 21:00:59 PST 2026; root:libignition-56~62751/libignition_core/RELEASE_ARM64E"
+ "Darwin Ignition Sequence Version 1.0.0: Mon Nov 16 21:00:59 PST 2026; root:libignition-56~62751/libignition_core/RELEASE_ARM64E"
- "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Mon Nov  9 22:17:05 PST 2026; root:libignition-56~62749/libignition_core/RELEASE_ARM64E"
- "Darwin Ignition Sequence Version 1.0.0: Mon Nov  9 22:17:05 PST 2026; root:libignition-56~62749/libignition_core/RELEASE_ARM64E"
```
