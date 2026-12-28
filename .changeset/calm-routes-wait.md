---
'gdu': minor
---

fix(AG-21664): require Next.js 16.4.6

GDU depended on Next.js 14, which has critical security advisories and no
patched release. GDU already ran `next build --webpack`, a flag Next.js 14
doesn't have, so apps needed their own newer copy to build.
