![ComfyUI-Garage](https://raw.githubusercontent.com/huchukato/ComfyUI-Garage/master/img/banner-garage.jpg)

# ComfyUI-Garage

Workflow, provisioning e Docker image per ComfyUI su VastAI e RunPod.

[![Discord](https://img.shields.io/discord/1578889783093231737?style=for-the-badge&logo=discord&logoColor=white&label=Discord&color=5865F2)](https://discord.gg/kFJ26Hvazm) <a href="https://ko-fi.com/S6S21U9QDE"><img src="https://ko-fi.com/img/githubbutton_sm.svg" height="28" alt="ko-fi"></a>

---

## OneClick Templates

### Vast.ai

| Template | Link |
|---|---|
| WAN 2.2 Uncensored - Qwen3.5 AutoPrompt | [Deploy on Vast.ai](https://cloud.vast.ai/?ref_id=188688&creator_id=188688&name=OneClick%20-%20ComfyUI%20-%20Wan%202.2%20Uncensored%20-%20Qwen3.5%20AutoPrompt) |
| MiniMax H3 Turbo Uncensored - Qwen3.5 | [Deploy on Vast.ai](https://cloud.vast.ai/?ref_id=188688&template_id=f6b12e98d43e051e503f6c3910f6bf02) |
| MiniMax H3 + Qwen Image 2.1 - Qwen 3.5 Autoprompt | [Deploy on Vast.ai](https://cloud.vast.ai/?ref_id=188688&creator_id=188688&name=OneClick%20-%20ComfyUI%20-%20MiniMax%20H3%20%2B%20Qwen%20Image%202.1%20-%20Qwen%203.5%20Autoprompt) |
| LTX 2.5 Uncensored - Qwen3.5 AutoPrompt | [Deploy on Vast.ai](https://cloud.vast.ai/?ref_id=188688&creator_id=188688&name=OneClick%20-%20ComfyUI%20-%20LTX%202.5%20Uncensored%20-%20Qwen3.5%20AutoPrompt) |
| LTX 2.5 + Qwen 2.1 Image Edit - Qwen3.5 AutoPrompt | [Deploy on Vast.ai](https://cloud.vast.ai/?ref_id=188688&creator_id=188688&name=OneClick%20-%20ComfyUI%20-%20LTX%202.5%20-%20Qwen%202.1%20Image%20Edit%20-%20Qwen3.5%20AutoPrompt) |
| Qwen Image Edit 2.1 - Qwen3.5 AutoPrompt | [Deploy on Vast.ai](https://cloud.vast.ai/?ref_id=188688&creator_id=188688&name=OneClick%20-%20ComfyUI%20-%20Qwen%20Image%20Edit%202.1%20-%20Qwen3.5%20AutoPrompt) |

### RunPod

| Template | Link |
|---|---|
| WAN 2.2 - CUDA 13 (Blackwell) | [Deploy on RunPod](https://console.runpod.io/hub/template/1v8gfux2zd?ref=ioakclrv) |
| WAN 2.2 - CUDA 12.8 (Ada) | [Deploy on RunPod](https://console.runpod.io/hub/template/nis3j4utig?ref=ioakclrv) |
| MiniMax H3 Turbo | [Deploy on RunPod](https://console.runpod.io/hub/template/bii5d425kp?ref=ioakclrv) |
| MiniMax H3 + Qwen 2.1 | [Deploy on RunPod](https://console.runpod.io/hub/template/janme4pbim?ref=ioakclrv) |
| LTX 2.5 + Qwen 2.1 | [Deploy on RunPod](https://console.runpod.io/hub/template/mixtytd9um?ref=ioakclrv) |
| UmeAiRT Toolkit - Pony/SDXL | [Deploy on RunPod](https://console.runpod.io/hub/template/c6sucxx0tu?ref=ioakclrv) |

---

## Struttura

```
ComfyUI-Garage/
├── vastai/                 Provisioning script per Vast.ai
│   ├── wan22-provisioning.sh
│   ├── ltx25-provisioning.sh
│   ├── ltx25-qwen21-provisioning.sh
│   ├── mmh3-provisioning.sh
│   ├── mmh3-qwen21-provisioning.sh
│   └── qwen21-provisioning.sh
├── workflows/              Workflow JSON pronti da caricare in ComfyUI
│   ├── wan22/              WAN 2.2
│   ├── ltx/                LTX 2.5
│   ├── minimax/            MiniMax H3 Turbo
│   ├── minimax-image/      MiniMax H3 Image
│   ├── krea2/              Krea 2 Turbo
│   ├── pony/               PimpMyPony
│   ├── qwen21/             Qwen Image 2.1
│   └── utils/              Utility
└── img/                    Banner per README
```

## Link raw dei provisioning (Vast.ai)

```
https://github.com/huchukato/ComfyUI-Garage/raw/master/vastai/wan22-provisioning.sh
https://github.com/huchukato/ComfyUI-Garage/raw/master/vastai/ltx25-provisioning.sh
https://github.com/huchukato/ComfyUI-Garage/raw/master/vastai/ltx25-qwen21-provisioning.sh
https://github.com/huchukato/ComfyUI-Garage/raw/master/vastai/mmh3-provisioning.sh
https://github.com/huchukato/ComfyUI-Garage/raw/master/vastai/mmh3-qwen21-provisioning.sh
https://github.com/huchukato/ComfyUI-Garage/raw/master/vastai/qwen21-provisioning.sh
```

## Workflow disponibili

### WAN 2.2 (8)
T2V, I2V, I2V-20s, FL2V, SVI-20s, Story I2V/SVI/T2V-I2V — tutti con Qwen3.5 AutoPrompt

### Pixal3D / Trellis 2 (1)
Image-to-3D Model con PBR textures (base color, metallic, roughness, AO, normal)

### MiniMax H3 Turbo (4)
FL2VA, I2VA, R2VA, T2VA — tutti con Qwen3.5 AutoPrompt

### LTX Video (5)
- **2.3/** — FL2VA, I2VA-T2VA, I2VA-AudioInput
- **2.5/** — FL2VA, I2VA-T2VA — con LoRA **10Eros v1.5** sopra il distilled int8

> Il workflow **I2VA-AudioInput** (solo 2.3) carica una canzone (`LoadAudio`), la codifica tramite `AD_LTX_audio_input` e usa l’audio come conditioning per LTX. L’audio finale è quello originale: il modello genera il video sincronizzato al brano, ma non riproduce la canzone esatta.

### Pony (3)
PimpMyPony TagComplete + Wildcards, HiresFix, FaceDet

### UmeAiRT Toolkit (9)
AllToolkitNodes, ControlNet, Img2Img, Inpaint, LoraTester, Outpaint, Txt2Img, UltimateSD-Upscale, ALL2IMG

### T2I (2)
FluxDev1-T2I, ZImageTurbo-T2I

### Utils (3)
2in1-LoRaStack-Merge, Pony-XL-Outpaint, RIFE-Upscale-TensorRT

### Qwen21 (1)
QwenImageEdit21-Wildcards-Qwen3.5

---

## Note

- I provisioning script VastAI scaricano i WF da questa repo via `raw/master/`.
- I Docker RunPod sono pre-baked con nodi e modelli essenziali, i modelli pesanti si scaricano al primo boot.
- Il nodo `ComfyUI-QwenVL-Mod` vive in [repo separata](https://github.com/huchukato/ComfyUI-QwenVL-Mod).
