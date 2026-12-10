# Internal knowledge — things we know from testing, not in docs

## RunPod storage
- Global volumes are noticeably slower than regional network volumes in our tests — recommend network volumes in the same datacenter as the workers, even when global volumes have a free-GB promo.

## Custom LoRAs
- LoRA support is worker-side, not app-side: LoRAs must be baked into the worker image (or passed via workflow parameters if the worker supports it). Requests go to #ideas-and-suggestions.
