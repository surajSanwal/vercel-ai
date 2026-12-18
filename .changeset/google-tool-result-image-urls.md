---
'@ai-sdk/google': patch
---

fix(google): download external tool-result file URLs and send them as inline data so Gemini can see multimodal tool results. Google Files API URLs continue to be forwarded directly. Adds a `toolResultDownloads.maxBytes` provider setting (defaults to 7 MiB).
