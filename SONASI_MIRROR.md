# Sonasi mirror of microsoft/onnxruntime-swift-package-manager

The upstream repository (MIT, Microsoft) and its binary host `download.onnxruntime.ai` stopped being
available in November 2026. This copy keeps Microsoft's history unchanged up to tag `1.24.2`
(commit `b7fb7f7dea8a2469e6335d95a61b8f36d0dc83b2`).

Branch `sonasi` / tag `1.24.2-sonasi.1` adds one commit: the two binary targets point at zips stored in
`Binaries/` instead of the dead URLs. The xcframeworks inside are the ones Swift Package Manager downloaded
from `download.onnxruntime.ai` and verified against Microsoft's checksums (`f7100a99…` for onnxruntime
1.24.2, `346522d1…` for onnxruntime-extensions 0.13.0) before the host went away, re-zipped with `ditto`.

Not affiliated with Microsoft. License: see `LICENSE` (MIT).
