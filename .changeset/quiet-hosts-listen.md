---
'gdu': minor
---

fix(AG-21664): serve the Vite dev server on localhost only and require Vite 8.4.5

Fixes CVE-2026-140097, which lets anyone who can reach the dev server over the
network run code on the developer's machine. The dev server can no longer be
opened from another device.
