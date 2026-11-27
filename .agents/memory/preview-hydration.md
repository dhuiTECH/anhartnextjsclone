---
name: Preview hydration
description: Why the proxied Replit preview can fail hydration while clean local browser captures work.
---

Treat the proxied preview as a distinct hydration environment, and avoid positional matching of unmanaged head content.

**Why:** Replit preview tooling injects an external script into the head before hydration. Raw stylesheet and structured-data tags can be mistaken for that injected script even when clean localhost captures render normally.

**How to apply:** Use React/Next stylesheet resource handling, keep JSON-LD in the body where supported, and defer DOM-mutating tracking loaders until after hydration. Confirm the actual proxied preview logs rather than relying only on a localhost screenshot.
