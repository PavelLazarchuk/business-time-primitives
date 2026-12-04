---
'business-time-primitives': patch
---

The README now recommends `defineCalendar` for hot paths: a plain calendar object is re-serialized on every call to detect changes, which makes `isOpen` on a 2,000-holiday calendar about ten times slower.
