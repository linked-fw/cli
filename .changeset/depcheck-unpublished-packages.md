---
'@_linked/cli': patch
---

`linked build`'s dependency check counts a package listed in `linked.unpublishedPackages` as listed: a package whose source imports another package that is on no registry (an asset package using a sibling's shape) builds instead of failing with "imported but not listed in package.json".
