# ltx25_8gbvram_msr_optimized

A 30-second, two-character story video on **LTX 2.5** using **MSR (Multiple-Subject-Reference)**, tuned for **8 GB VRAM / 32 GB RAM**.

Three 10-second scenes, same characters in all of them, dialogue generated with the picture, concatenated into one 30 s file at 1152×640.

| | |
|---|---|
| Scenes | 3 × 10 s |
| Output | 1152×640, 24 fps, 30 s, with audio |
| Measured | ~8 min on RTX 5060 8 GB + 32 GB RAM |
| Text encoder | Gemma 4 12B int8 |
| Transformer | LTX 2.5 22B distilled int8 |

---

## Tested on

| Component | Spec |
|---|---|
| CPU | Intel Core i3-12100F (4 cores / 8 threads, 12th gen) |
| GPU | NVIDIA GeForce RTX 5060, 8 GB VRAM |
| RAM | 32 GB |
| OS | CachyOS Linux, NVIDIA driver 620.73.04 |
| ComfyUI | 0.42.0, Python 3.13 |

All timings in this README were measured on this machine. Models live on an NVMe
SSD and are streamed during sampling; swap is zram (RAM-backed), not disk.

## What it does

- **MSR** encodes a reference portrait as tokens inside the video latent, so the two characters keep their identity across separate scenes.
- Each scene **starts from the previous scene's last frame** and ends at the next keyframe image.
- **Audio is decoded per scene**, so spoken lines and effects stay in the final video.
- Scene joins are **cuts** (see Known behaviour).

---

## Requirements

### 1. ComfyUI

A build with native LTX 2.5 audio+video nodes (`LTXVConcatAVLatent`, `LTXVSeparateAVLatent`, `LTXVAudioVAEDecode`, `LTXVLatentUpsampler`). Tested on ComfyUI 0.42.0 with the 1.57 frontend.

### 2. MSR node pack

```
https://github.com/liconstudio/ComfyUI-LTX2.5-MSR
→ ComfyUI/custom_nodes/ComfyUI-LTX2.5-MSR
```

No extra Python packages.

### 3. MSR LoRA (2.1 GB)

```
https://huggingface.co/LiconStudio/LTX-2.5-Multiple-Subject-Reference/resolve/main/LTX-2.5-Licon-MSR-V2.safetensors
→ ComfyUI/models/loras/ltx2.5/LTX-2.5-Licon-MSR-V2.safetensors
```

The LoRA patches the int8-convrot transformer correctly — no Q4 GGUF needed.

### 4. LTX 2.5 model stack

The Lightricks repo is gated; accept the license on Hugging Face first.

```
# 22B distilled transformer, int8 (~21 GB)
https://huggingface.co/Lightricks/LTX-2.5/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors
→ ComfyUI/models/diffusion_models/

# Gemma 4 12B text encoder, int8 (~15 GB)
https://huggingface.co/Lightricks/LTX-2.5/resolve/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors
→ ComfyUI/models/text_encoders/

# Convolutional video VAE (1.35 GB)
https://huggingface.co/Lightricks/LTX-2.5/resolve/main/vae/ltx-2.5-video-vae-conv-bf16.safetensors
→ ComfyUI/models/vae/

# Audio VAE (0.34 GB)
https://huggingface.co/Lightricks/LTX-2.5/resolve/main/vae/ltx-2.5-audio-vae-bf16.safetensors
→ ComfyUI/models/vae/

# Latent spatial upscaler x2 (0.93 GB)
https://huggingface.co/Lightricks/LTX-2.5/resolve/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors
→ ComfyUI/models/latent_upscale_models/
```

---

## Install

Copy the two folders into your ComfyUI install:

```bash
# input images (referenced as people/... in the workflow)
cp -r input/people   /path/to/ComfyUI/input/

# workflow
cp workflows/ltx25_msr_story_3scene_30s.json   /path/to/ComfyUI/user/default/workflows/
```

Then restart ComfyUI so the MSR node pack and LoRA are registered.

---

## Run

1. Open `ltx25_msr_story_3scene_30s`.
2. The four images are already set: `people/scene1-3.png` and `people/msr_reference.png`.
3. Edit the three prompts if you want a different story, and set a **duration in seconds
   per scene** (default 10). Total runtime is the sum of the scenes.
4. Optional: negative prompt and seed (one seed drives all scenes).
5. Queue.

Output: `ComfyUI/output/video/ltx25_msr/story_3scene_30s_*.mp4`.

The graph is wrapped in a subgraph — the canvas shows only images, prompts, negative and seed. Double-click the subgraph to reach the samplers, MSR guides and upscaler.

---

## Prompt format

Start each scene with `Image 1 shows ...` so the MSR slot resolves, keep the character description identical, and keep dialogue to one or two short lines per 10 s.

This repo ships with these three:

**Scene 1 — rainy street at night**

```
Image 1 shows the man and the woman. They walk close together along a
rain-soaked city street at night, neon signs reflecting on the wet pavement,
strangers with umbrellas passing. The woman says in a soft, slightly hoarse
voice: "We're late." The man answers quietly: "Then stop walking so slowly."
Camera tracks beside them.
Audio: rain hiss, wet footsteps, distant traffic, low city hum.
Cinematic, photorealistic.
```

**Scene 2 — café**

```
Image 1 shows the man and the woman. They sit across from each other in a warm
cafe, coffee cups on the wooden table, soft window light, quiet interior. The
man says in a low voice: "I've been thinking about what you said." She looks
up: "And?" He pauses, then: "You were right." Camera slowly pushes in.
Audio: quiet cafe murmur, cups clinking, rain against the window.
Cinematic, photorealistic.
```

**Scene 3 — rooftop at sunset**

```
Image 1 shows the man and the woman. They stand on a rooftop at sunset, the
city skyline behind them, warm orange light, wind moving her hair and coat.
She says softly: "One more minute." He answers: "We can stay as long as you
want." Camera holds a wide shot.
Audio: wind over the rooftops, distant traffic, a faint siren far away.
Cinematic, photorealistic.
```

**Negative prompt** (inert at default settings, see below)

```
blurry, low quality, low resolution, distorted faces, deformed hands,
extra fingers, extra limbs, merged bodies, duplicate people,
flickering, jittery motion, warped perspective,
text, watermark, subtitles, cartoon, 3d render, cgi, plastic skin
```

---

## How it works

```
Stage 1  576×320, 8 steps   reference -> MSR guide (pic1)
          ↓
latent ×2 upscale
          ↓
Stage 2  1152×640, 3 steps  same reference -> MSR guide again
          ↓
VAE decode + audio decode -> CreateVideo -> concatenate 3 scenes
```

- Scene N starts at the previous scene's last frame (`ImageFromBatch`, index `frames - 1`) and ends at keyframe N+1. Scene 3 ends free.
- Each scene's frame count is `duration × 24 + 1`, driven by its exposed duration input, so every
  `8n + 1` LTX grid stays valid for any whole-second duration.
- The MSR guide is applied at **both** stages, as the LoRA expects.
- Audio is decoded per scene with `LTXVAudioVAEDecode` and muxed by `CreateVideo`.

---

## Known behaviour

- **Scene joins are cuts.** MSR conditioning overrides the `LTXVAddGuide` first-frame pin (tested in both orders: 12–17 dB PSNR across the seam, vs 34 dB without MSR). Crossfade in post if you want them smooth.
- **Audio is one mixed track per scene** — voice, effects and ambience together. There are no stems, so a music bed has to sit under it or replace it.
- **If speech sounds rough**, insert an `LTXVFreezeLatent` between the stage-1
  `LTXVSeparateAVLatent` audio output and the second `LTXVConcatAVLatent`. That keeps the
  8-step audio instead of letting the 3-step stage-2 pass regenerate it.
- **The negative prompt is ignored** at `video_cfg = audio_cfg = 1.0`: CFG at 1.0 cancels the uncond branch. Raise both to ~1.4 if you want negatives to act, and expect a harsher look.
- **Use a neutral portrait as the reference**, not a scene image. MSR references the background too, and it leaks into every scene.
- **Editing the subgraph:** the stage-2 MSR guide must receive the original conditioning. Feeding it the output of `LTXVCropGuides` crashes with `guide_attention_entries ... NoneType`.

---

## Files

```
input/people/
├── msr_reference.png   reference portrait (both characters, neutral background)
├── scene1.png          rainy city street
├── scene2.png          cafe
└── scene3.png          rooftop at sunset

workflows/
└── ltx25_msr_story_3scene_30s.json
```

The test images were generated with Z-Image Turbo from text prompts.

---

## License

Copyright (c) 2026 Rio Anggara Pratama.

The contents of this repository — the workflow JSON, this README, and the images in
`input/people/` — are licensed under the **MIT License**. See [LICENSE](LICENSE).

The work is provided **"as is", without warranty of any kind**, express or implied.
You are solely responsible for how you use, redistribute, or publish anything
generated with it.

### Third-party components

These are **not** included in this repository and keep their own licenses. This
repository's MIT license does not cover them and cannot relicense them:

- **LTX 2.5 models** — Lightricks, [LTX-2.x Community License](https://huggingface.co/Lightricks/LTX-2.5).
  The Hugging Face repo is gated; accept the license before downloading.
- **Licon MSR V2 LoRA and ComfyUI-LTX2.5-MSR** — LiconStudio, Apache 2.0.
- **ComfyUI** — its own license (GPL-3.0).

The sample images were generated with Z-Image Turbo and are AI-generated. They are
distributed here under the MIT license to the extent permitted by law; no claim is
made about the copyright status of machine-generated media in your jurisdiction.

## Credits

- **LTX 2.5** — Lightricks.
- **Licon MSR V2 LoRA and ComfyUI-LTX2.5-MSR** — LiconStudio.
- Workflow, prompts and sample images — Rio Anggara Pratama.
