# Internal knowledge — things we know from testing, not in docs

## RunPod storage
- Global volumes are noticeably slower than regional network volumes in our tests — recommend network volumes in the same datacenter as the workers, even when global volumes have a free-GB promo. User-reported data point (clausmacher): ~8 min cold start for a Qwen 2.1 image job, and ref2vid workflows consistently timed out — video workflows are impractical on global volumes because model restore from object storage adds too much latency.

## Custom LoRAs
- Since ForgeHub 0.3.3 the app ships a **LoRA panel** on the Qwen Image 2.1, MiniMax H3 and LTX 2.5 workflows: it lists LoRAs on the endpoint's network volume, downloads from a HuggingFace URL or the built-in huchukato/garage collection, deletes files, and applies selected LoRAs with per-LoRA weights (worker-side graph injection — needs the updated worker images).
- The panel only sees the endpoint's volume — a worker that hasn't been updated to the LoRA-enabled image will fail the ops with an "update the worker image" hint.

## Qwen Image Edit 2.1 — steps/CFG and identity retention
- Shipped defaults: the **standard** Edit workflow runs **25 steps, CFG 1.0** (CFG is already at the floor — lowering it further is not a fix); the **Turbo** variant runs the turbo sampler at CFG 1.0 with its own low step count.
- Distorted output / lost identity on the standard workflow is usually NOT a CFG problem: recommend the Turbo workflow first (users report it retains identity much better), keeping the reference image at/near the target resolution, then re-running with a different seed.
- Wildcard-driven batch edits (e.g. __pmp/prosheet__) amplify variance — test a single image first to isolate whether the issue is the edit settings or a bad wildcard draw.
