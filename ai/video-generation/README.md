**EN** | [RU](README.ru.md)

# AI Video Generation

[← Back to Helpers](../../README.md) · [AI Video Editing](../video-editing/README.md)

A curated collection of tools and released video models for generating new footage from text or images, including models capable of generating synchronized audio. It is not a guarantee of free or unrestricted use: local inference requires resources, and each model has its own license and hardware requirements.

## Projects

| Project | Purpose | Example |
| --- | --- | --- |
| [MiniMax H3](https://github.com/MiniMax-AI/MiniMax-H3) · [Model overview](https://www.minimax.io/news/minimax-h3-open-source) | Generates video with native stereo audio from multimodal inputs. | A short atmospheric rain scene with synchronized sound |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) · [Docs](https://docs.comfy.org/) | Node-based interface and inference engine for compatible models; not a video model itself. | Build and save an image-to-video workflow |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) · [Models](https://huggingface.co/Wan-AI) | Models for text-to-video, image-to-video and other video tasks, depending on checkpoint. | Generate a cinematic office B-roll shot |
| [LTX 2.5](https://github.com/Lightricks/LTX-2) · [Docs](https://docs.ltx.io/models/ltx-2-5) | Synchronized audio-video generation with multi-shot capability. | A short scene of a train arriving with ambient station sounds |
| [HunyuanVideo 1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5) · [ComfyUI guide](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5/tree/main/ComfyUI) | Text-to-video and image-to-video generation with an 8.3B parameter model. | Animate an original photo of a lake |
| [PixRenderer](https://github.com/Enderfga/PixRenderer) | Streams styled video from structural references. | Render a gray-box camera move with realistic materials. |
| [Seedance 2.6 Flash](https://dreamina.capcut.com/) · [Pricing](https://dreamina.capcut.com/seedance/seedance-2-6-price) | Hosted video generation for rapid, lower-cost draft clips. | Test multiple short product shots before choosing a final take. |
| [MAGI-2.5](https://higgsfield.ai/magi/2-5) · [Guide](https://higgsfield.ai/blog/magi-2-5-on-higgsfield) | Cloud-based multimodal generation, audio, video editing and extension. | Restyle an original animated scene or extend a product shot. |
| [MAGI-2](https://github.com/SandAI-org/MAGI-2) · [Weights](https://huggingface.co/sand-ai/MAGI-2) | Downloadable audio-video model with restricted non-commercial licensing and high hardware requirements. | Non-commercial synchronized dialogue test. |
| [Awesome Kling 4.5 Prompts](https://github.com/WizstarOfficial/awesome-kling-4.5-prompts) | Searchable animation prompt gallery with previews and agent-friendly retrieval. | Prototype a multi-shot ink-wash sequence. |

## Upstream examples and quick starts

### Awesome Kling 4.5 Prompts (Wizstar)

[Repository](https://github.com/WizstarOfficial/awesome-kling-4.5-prompts) · [Prompting guide](https://github.com/WizstarOfficial/awesome-kling-4.5-prompts/blob/main/docs/KLING_4_5_PROMPTING_GUIDE.md) · [Agent skill](https://github.com/WizstarOfficial/awesome-kling-4.5-prompts/blob/main/SKILL.md) · [Data licensing](https://github.com/WizstarOfficial/awesome-kling-4.5-prompts/blob/main/DATA_LICENSE.md)

A public reference gallery for designing animation prompts for Kling 4.5, rather than a standalone video model. The maintainers report 200 source-verified prompts and 13 visual categories, including cel animation, stylized CGI, ink wash, pencil sketches, stop-motion, motion graphics and pixel art. The collection includes video previews and time-coded shot descriptions; Kling 4.5 supports up to 45 seconds per generation according to the gallery. Longer archived examples may be extended edits.

**Local prompt search (Node.js 20+):**

```bash
git clone https://github.com/WizstarOfficial/awesome-kling-4.5-prompts.git
cd awesome-kling-4.5-prompts
node scripts/search.mjs styles
node scripts/search.mjs search "ink wash" --lang en --limit 5 --json
node scripts/search.mjs get 2131720079981310390 --raw
```

For Claude Code, Cursor, Codex or a retrieval pipeline, start with [llms.txt](https://github.com/WizstarOfficial/awesome-kling-4.5-prompts/blob/main/llms.txt) and inspect the skill before using it. Filter `data/index.json` first, then retrieve only selected records from `prompts/<id>.txt` or `data/prompts/<id>.json` instead of loading the entire dataset into context.

**Original illustrative prompt (15 seconds):**

```text
Ink-wash animation, 16:9, soft gray palette with a single turquoise accent.
0–5s: Wide view of a quiet harbor at dawn; a paper boat drifts toward the camera.
5–10s: Low tracking shot following the boat among gentle ripples.
10–15s: Slow pullback as morning light spreads across the water.
Keep the boat's shape and palette consistent across cuts.
Water and wind ambience only; no music or on-screen text.
```

Use cases: short animated stories, visual explainers, style exploration and storyboard prototyping. Inspect a draft for continuity, framing, pacing and unwanted artifacts before producing the final version.

**Limitations:** the repository code is MIT-licensed and its original curated metadata and guides are CC BY 4.0; third-party prompts and previews retain their respective copyrights. A free gallery is not a promise of free Kling generation. The CLI and video generation have not been independently tested here.

### MiniMax H3

- [Official repository and deployment guide](https://github.com/MiniMax-AI/MiniMax-H3)
- [Official examples and technical overview](https://www.minimax.io/news/minimax-h3-open-source)

The authors describe 4–15 second video outputs. H3-Base can run locally for 768p output; the documented full 2K pipeline also uses the MiniMax API. Follow the local deployment guide to select the checkpoint and compatible hardware.

### ComfyUI

- [Installation](https://docs.comfy.org/installation)
- [Official workflow templates](https://github.com/Comfy-Org/workflow_templates)

Install ComfyUI, select a video workflow compatible with your device, download its required model files, enter a prompt, queue the workflow and inspect the output.

### Wan 2.2

- [Installation](https://github.com/Wan-Video/Wan2.2/blob/main/INSTALL.md)
- [Examples and generation commands](https://github.com/Wan-Video/Wan2.2#readme)

```bash
git clone https://github.com/Wan-Video/Wan2.2.git
cd Wan2.2
# Follow INSTALL.md for the matching PyTorch/CUDA setup.
```

Download the checkpoint for your chosen task and use the matching generation command from the official README (model variants have different requirements).

### LTX 2.5

- [Official quick start](https://docs.ltx.io/open-source-model/getting-started/quick-start/)
- [Model weights](https://huggingface.co/Lightricks/LTX-2.5)

```bash
git clone https://github.com/Lightricks/LTX-2.git
cd LTX-2
uv sync
source .venv/bin/activate
```

Follow the quick start to access and download the transformer, text encoder, audio/video VAE and the other required files, then use its documented generation command. The repository name is LTX-2 even for version 2.5.

### HunyuanVideo 1.5

- [Official examples and setup](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5#readme)
- [720p image-to-video ComfyUI workflow](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_hunyuan_video_1.5_720p_i2v.json)
- [720p text-to-video ComfyUI workflow](https://github.com/Comfy-Org/workflow_templates/blob/main/templates/video_hunyuan_video_1.5_720p_t2v.json)

Import one of the JSON templates into ComfyUI, download the model files specified in the guide, supply an image or text depending on the workflow, and generate a clip.

### PixRenderer

[GitHub](https://github.com/Enderfga/PixRenderer) · [Project and gallery](https://enderfga.cn/PixRenderer) · [Paper](https://arxiv.org/abs/2612.41443) · [Weights](https://huggingface.co/Enderfga/PixRenderer) · [Browser demo](https://huggingface.co/spaces/Enderfga/PixRenderer) · [ComfyUI integration](https://github.com/Enderfga/PixRenderer/blob/main/comfyui/README.md)

A 5B reference-driven video renderer derived from Wan2.2-TI2V-5B. It converts rough structural video (gray-box scenes, depth, semantic maps, line art, point clouds, skeletons or meshes) into styled footage using a text prompt and optionally a first-frame image. Useful for game-engine previs, animation, architectural visualization and virtual production.

It replaces inference-time VAE encoding and decoding with a 5.5M-parameter structure encoder and a 26.7M-parameter output readout. Its streaming mode processes successive 12-frame blocks in four denoising steps (the first block is different). The authors report 2.1× speed and 46% lower memory relative to their 3D-VAE baseline, not to all video models.

| Requirement | Published configuration |
| --- | --- |
| GPU | CUDA, 24 GB VRAM streaming; 32 GB offline |
| First download | About 21 GB (weights + text encoder) |
| Standard output | 1280 × 704, 24 fps |
| Optional refinement | 3840 × 2112, via `--upscale` |
| License | Apache 2.0 code and weights |

Quick start (official coastal-road example):

```bash
git clone https://github.com/Enderfga/PixRenderer.git
cd PixRenderer
pip install -e .
python scripts/render.py --structure examples/coast/structure.mp4 \
  --first-frame examples/coast/morning.jpg \
  --prompt examples/coast/morning.txt --seed 13 --out render.mp4
```

Use `--variant offline` for PixRenderer-Bi, or the three official ComfyUI nodes for a visual workflow. For your own project, export a simple 3D camera move, supply an original reference image and describe the desired lighting and materials.

**Important:** the paper's 25.65 FPS result uses a two-GPU 8-bit engine which the current release does not include. Do not equate 24 fps output with 24 fps generation speed. Some training data cannot be redistributed; check provenance and applicable licenses. CUDA support is required by the documented release, so do not assume macOS/Apple Silicon compatibility.

### Seedance 2.6 Flash (Dreamina)

[Dreamina](https://dreamina.capcut.com/) · [Official model and pricing comparison](https://dreamina.capcut.com/seedance/seedance-2-6-price) · [BytePlus ModelArk API pricing](https://docs.byteplus.com/th/docs/ModelArk/model-pricing)

A hosted video generator suited to low-cost previews, short social videos, storyboards and A/B testing of camera moves. Generate inexpensive drafts in Flash, then refine selected shots in the full Seedance 2.6 model. It is a paid cloud service, not a local GGUF or ComfyUI checkpoint.

**Pricing snapshot (2026-12-28):** the official Dreamina guide lists the following 720p Web rates for eligible introductory offers:

| Model | Regular credits/sec | Offer credits/sec | Example cost for 10 seconds (eligible US Ultra annual introductory plan) |
| --- | ---: | ---: | ---: |
| Seedance 2.6 Flash | 14 | 10 | $0.18 |
| Seedance 2.6 | 37 | 29 | $0.53 |

Dreamina also lists a temporary 67% credit discount for Flash at 480p on eligible subscriptions. The Threads post claims $0.0073 per second at 480p ($0.073 per 10 seconds) and shows 30 versus 35 credits for Flash and 2.0 Mini respectively; the exact dollar rate and comparison were not independently verified. Do not treat them as universal prices. Verify resolution, duration, input mode, plan, region and active offer in the account before budgeting. API/CLI prices and Web offers may differ; the BytePlus API guide separately lists a promotional 480p Flash rate starting around $0.04/sec.

**Example workflow:** open Dreamina, select Seedance 2.6 Flash, choose 480p or 720p and a short duration, review the credit quote, and generate three variants of the same original shot. Compare motion, composition and prompt adherence; upscale or regenerate the preferred version as needed. For YouTube Shorts and other short-form platforms, use original or licensed assets and check commercial-use terms.

Example prompt: “Vertical 9:16 product B-roll, an original ceramic coffee mug on a wooden desk, slow cinematic camera slide, warm morning light, no text or music.”

Source of discovery: user-provided Threads screenshots from @korolkow.a. Rates and examples are not independently tested.

### MAGI-2.5 (Higgsfield / Sand AI)

[Model page and generator](https://higgsfield.ai/magi/2-5) · [Official settings, workflow and pricing](https://higgsfield.ai/blog/magi-2-5-on-higgsfield) · [Developer](https://sand.ai/)

A hosted multimodal video model for creating original scenes, advertising footage, Shorts/Reels and revising existing shots. Higgsfield announced the update on December 28, 2026.

| Feature | What it enables |
| --- | --- |
| New video | 4–30-second clips at 1080p; text alone or reference media |
| Audio | Optional synchronized speech, music, effects and surrounding sounds |
| References | Up to 50 still images, 10 video files and 10 audio files per generation (70 total) |
| Editing | Modify a source clip of up to 30 seconds; request changes to scenery, colors or visual style |
| Extension | Add an opening or continuation to a 2–30-second source clip, within a 30-second total output |
| Formats | 21:9, 16:9, 4:3, 1:1, 3:4 or 9:16 for new clips |
| Access | Hosted web app, free-plan access with limited credits, and API via Higgsfield |

**Practical workflow:** open Video → Create video, select MAGI-2.5, choose References, Edit video or Extend video, then supply the relevant files and prompt. In References, tag uploaded media with `@`, choose duration and aspect ratio, set the audio option, and check the credit quote before generating.

**Example prompts and use cases:**

- **Short-form product ad:** “Vertical 9:16, eight seconds. Use my original product photo as the visual reference. Slowly orbit the product on a desk under soft daylight; include subtle room ambience, no music.”
- **Video restyling:** “Turn my original animated scene into a photorealistic shot. Retain the sequence of actions and camera movement; use natural lighting and realistic materials.” Review the output for continuity; fidelity is not guaranteed.
- **3D previs:** Render a rough camera move and basic object layout in Blender, upload the rendered clip as a video reference, and ask for cinematic lighting, textures and characters. This is a proposed reference-video workflow, not a verified native 3D-file import or a guarantee of matching geometry.
- **Extend:** Upload your own shot, select Sequel, and describe the next action. Use Prequel to generate a lead-in instead.

**Pricing snapshot (2026-12-28):** Higgsfield's official guide lists 80 credits for 5 seconds and 480 credits for 30 seconds in References with 16:9 and sound enabled. Its example Plus subscription ($59 for 1,200 credits) corresponds to about $3.93 and $23.60 in included credit value, respectively. Free-plan availability does not imply unlimited free rendering. Check the current credit balance and quote before starting; API pricing may differ.

For production, check character consistency, camera movement, lip sync, unwanted visual artifacts and rights to uploaded assets. The documented workflow uses a hosted service; local MAGI-2.5 weights or ComfyUI support are not established here.

Discovery: user-provided Threads screenshots from @promty_tochka. Specifications and prices were checked against Higgsfield's official guide and model listing; the examples were not rendered or tested.

### MAGI-2 (Sand AI, downloadable weights)

[Inference code](https://github.com/SandAI-org/MAGI-2) · [Weights](https://huggingface.co/sand-ai/MAGI-2) · [Video decoder](https://huggingface.co/sand-ai/MAGI-2-TurboVAED) · [License](https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE)

Released on December 29, 2026, MAGI-2 is distinct from the hosted MAGI-2.5 service above. The 482B-parameter mixture-of-experts model activates about 27B parameters per token and produces video and synchronized audio together. It accepts text (T2V), an initial image (I2V) or reference images, video and audio (R2V).

| Specification | Published details |
| --- | --- |
| Output | 540p or 720p, 12.5 or 25 fps; upstream documents a 30-second 720p run |
| Original deployment | 8 GPUs with approximately 240 GB VRAM each |
| Checkpoints | Approximately 1 TB altogether, including text encoder and VAEs |
| Other runtimes | vLLM-Omni and SGLang; consult their multi-GPU and quantization guides |
| License | MAGI Model Community License Agreement v1.0; restricted open weights |

**Licensing:** the release is available for qualifying non-commercial purposes under its acceptable-use terms. Any commercial use, including internal evaluation by a for-profit company or hosted access, requires a separate written license. Training, fine-tuning or distilling other models with MAGI-2 or its results also requires permission. Check redistribution requirements and the license for each separately sourced component. It is not unrestricted open-source software or a consumer-GPU model.

**Example (non-commercial test):** using compatible infrastructure and accepted license terms, follow the upstream checkpoint setup and run the provided demo:

```bash
git clone https://github.com/SandAI-org/MAGI-2.git
cd MAGI-2
# Download the checkpoints and prepare the documented CUDA environment.
bash scripts/run_demo.sh
```

A test scene could depict a fictional character speaking one original sentence while rain falls outside. Evaluate lip synchronization, speech clarity and continuity; generation quality is not guaranteed. The above requirements refer to the author's configuration, not a local benchmark.

## Example prompts

- **MiniMax H3:** A peaceful forest during light rain, slow camera push-in, natural rain ambience, no music.
- **Wan 2.2:** A cinematic shot of a laptop on a clean desk, morning sunlight, slow lateral camera movement.
- **LTX 2.5:** Wide shot of a quiet station, then a close-up of arriving train wheels, synchronized station ambience, no music.
- **HunyuanVideo 1.5:** Animate my lake image with gently moving water and drifting clouds; preserve the composition.

## Hardware and licensing

- Start with ComfyUI to experiment visually. Prefer a small supported model and short, low-resolution clips until you know your hardware limits.
- macOS support in ComfyUI does not imply every checkpoint or custom node runs efficiently on Apple Silicon; verify model-specific backend support.
- Check GPU/VRAM, system RAM, disk space and required software versions in each upstream guide; large models may need a high-memory workstation or a remote GPU.
- Model downloads and commercial usage may require accepting license terms. Open weights do not necessarily mean unrestricted use; check each license separately.
- Local inference is not synonymous with zero cost: consider hardware and electricity. Some workflows use paid APIs.

**Source:** user-provided Threads screenshot from @edprogramming1. Links and product distinctions are based on the upstream documentation; examples in this catalog are illustrative and were not benchmarked locally.
