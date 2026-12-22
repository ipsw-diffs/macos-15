## dyld

> `/usr/lib/dyld`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__cstring`

```diff
CStrings:
+ "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Sat Dec 12 17:24:50 PST 2026; root:libignition-56~62759/libignition_core/RELEASE_ARM64E"
+ "Darwin Ignition Sequence Version 1.0.0: Sat Dec 12 17:24:50 PST 2026; root:libignition-56~62759/libignition_core/RELEASE_ARM64E"
- "@(#)VERSION:Darwin Ignition Sequence Version 1.0.0: Fri Nov 20 15:04:03 PST 2026; root:libignition-56~62752/libignition_core/RELEASE_ARM64E"
- "Darwin Ignition Sequence Version 1.0.0: Fri Nov 20 15:04:03 PST 2026; root:libignition-56~62752/libignition_core/RELEASE_ARM64E"
```
