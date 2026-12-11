![ComfyUI-QwenVL-Mod Qwen Image Edit 2.1](https://raw.githubusercontent.com/huchukato/ComfyUI-Garage/master/img/b-qwen21edit-v.jpeg)

# Vast.ai - ComfyUI - Qwen Image 2.1 + Krea 2 - Uncensored - Qwen3.5

Custom ComfyUI on Vast.ai, provisioned with QwenVL-Mod and the Qwen 2.1 + Krea 2 wildcard-driven workflows with Qwen3-VL auto-prompting.

**Template**: Vast.ai ComfyUI template + `vastai/qwen21-provisioning.sh`

**Provisioning script**: `vastai/qwen21-provisioning.sh`

---

## 🚀 Features

- **Qwen Image 2.1 Turbo** INT8 ConvRot — T2I + edit, wildcard-driven
- **Krea 2 Turbo** — T2I + instruction edit (dual-ref: scene + subject), `Krea2EditModelPatch`/`Krea2EditGroundedEncode` nodes, v2 edit LoRAs baked in
- **QwenVL-Mod** with `IMG › Qwen Edit` / `KREA › Txt2img` / `KREA › Edit` presets — natural-language prompts from reference images
- **WildcardProcessor** (TagForge) + full PMP wildcard library — `__qwen21/edit/*__` + `__krea2/edit/*__` recipes expanded per-run
- **Heretic uncensored Qwen3-VL** encoders (8B for Qwen, 4B for Krea)
- **Elusarca detail-enhancer LoRA** bundled
- **Pony + Utils workflows included** — checkpoint models NOT pre-downloaded, grab them via Civicomfy
- **TensorRT** RIFE + upscaler nodes · **GGUF backend** via llama-cpp-python CUDA 13
- **Persistent** `/workspace` (models survive restarts)

---

## 📦 What's Included

### Base Template (Vast.ai ComfyUI)
CUDA 13.0, PyTorch, Python 3.12, ComfyUI core, ComfyUI-Manager.

### Custom Nodes (installed by provisioning)
QwenVL-Mod, TagForge, Pixaroma, comfyui-krea2edit, rgthree-comfy, VideoHelperSuite, KJNodes, RIFE-TensorRT-Auto, Upscaler-TensorRT-Auto, HuggingFace, Civicomfy, PerfectVideoResolution, Gallery, Impact-Pack/Subpack.

### Workflows (downloaded by provisioning)
- **Qwen 2.1 Turbo** (2): `QwenImage21-Turbo-T2I-Wildcards-Qwen3.5.json`, `QwenImage21-Turbo-Edit-Wildcards-Qwen3.5.json`
- **Krea 2** (2): `Krea2-Turbo-T2I-Qwen3.5.json`, `Krea2-Turbo-Edit-Lora-Qwen3.5.json`
- **Pony** (1): `PimpMyPony-Wildcards-HiResFix-FaceDet.json` — checkpoints via Civicomfy
- **Utils** (3): `2in1-LoRaStack-Merge`, `Pony-XL-Outpaint`, `RIFE-Upscale-TensorRT`

### Models auto-downloaded at provisioning (~50 GB, persistent)

| Subfolder | Model | Source | Size |
|---|---|---|---|
| `diffusion_models` | `qwen_image_2.1_turbo_int8_convrot` + `krea2_turbo_int8_convrot` | Comfy-Org | ~20.8 GB |
| `text_encoders` | `qwen3-vl-8b-heretic` (Qwen) + `qwen3-vl-4b-heretic_int8` (Krea) | craftingmod / DreamFast | ~15.7 GB |
| `vae` | `qwen_image_2.1_vae_bf16` + `qwen_image_vae` | Comfy-Org | ~0.9 GB |
| `loras` | `elusarcas-qwen2-1-detailer-v1` + `krea2_identity_edit_v2` + `krea2_general_edit_v2` | garage / conradlocke | ~3.7 GB |
| `LLM/GGUF` | `Qwen3.5-9B-…-Q6_K` + `mmproj-BF16` | DavidAU | ~9.4 GB |
| `ultralytics/bbox` + `sams` | face_yolov8m + sam_vit_b (FaceDetailer) | Bingsu / Meta | ~0.5 GB |

> Models download during provisioning. ComfyUI starts after provisioning completes.
> Pony checkpoints (`pimpmypony_*`, SDXL VAE, LoRAs) are NOT downloaded — use Civicomfy.

---

## 🛠️ Requirements

- **GPU**: RTX 4090 / 5090 or better; works on 24 GB with offload
- **VRAM**: 24 GB+ recommended
- **Storage**: 90 GB+ SSD
- **Vast.ai template**: ComfyUI (CUDA 13.0)

---

## 🔑 Environment Variables

Set in Vast.ai template launch options:

```
HF_TOKEN=hf_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

---

## 🚀 Quick Start

1. **Launch**: Select Vast.ai ComfyUI template (CUDA 13.0)
2. **Provisioning**: Set `vastai/qwen21-provisioning.sh` as the launch script
3. **First boot**: Provisioning installs nodes, workflows, and downloads models
4. **Load workflow**: `ComfyUI > Load > qwen21/QwenImageEdit21-Wildcards-Qwen3.5.json`
5. **Access**: ComfyUI on the assigned port (check Vast.ai instance details)

---

## ✏️ Using the Edit Workflow

1. Drop your image into **Load Image 1** (and optionally **Load Image 2**)
2. Set the `WildcardProcessor` text — e.g. `__qwen21/edit/prosheet__` or `__krea2/edit/sheet__` for a character sheet
3. `QwenVL_Unified` must be **enabled** (not bypassed) with preset **`QWEN › Edit`** (Krea: **`KREA › Edit`**)
4. Queue — references are injected by the encoder (`<image1>` on Qwen, natural language on Krea)

---

## ⚙️ ComfyUI Args

Add to the Vast.ai ComfyUI launch arguments:
```
--disable-auto-launch --port 18188 --enable-cors-header --fast-disk --fast fp16_accumulation --cuda-malloc --enable-triton-backend --force-fp16
```

---

## 🔄 Persistence

`/workspace/ComfyUI` survives restarts: models, nodes, workflows, outputs. No re-downloads on restart.

---

Based on the Vast.ai ComfyUI template with QwenVL-Mod, Qwen Image 2.1 and Krea 2 enhancements.
