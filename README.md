# 🌸 ComfyUI-Pollinations-BYOP

[![ComfyUI](https://img.shields.io/badge/ComfyUI-Custom_Node-blue)](https://github.com/comfyanonymous/ComfyUI)
[![Pollinations.ai](https://img.shields.io/badge/API-Pollinations.ai-pink)](https://pollinations.ai/)
[![Pollinations GitHub](https://img.shields.io/badge/Source-Pollinations_Repo-black)](https://github.com/pollinations/pollinations)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

The latest ComfyUI custom node suite for **[Pollinations.ai](https://pollinations.ai/)** with full **BYOP (Bring Your Own Pollen)** support. 

Generate high-quality images, text, videos and audio using state-of-the-art models (like **Flux**, **DeepSeek**, and **Wan 2.6**) directly inside ComfyUI—**without using any of your local GPU VRAM.** 

Whether you are running on an 8GB laptop or a cloud server, this node suite offloads the heavy compute lifting to the Pollinations API.

---

## ✨ Features
* **Zero Local VRAM Required:** Generation happens entirely in the cloud.
* **Multimodal Generation:** Create Images, Videos, Audio and Text all from within your node tree.
* **BYOP Support:** Seamlessly integrate your Pollinations API Key to use your own "Pollen" quota, bypassing anonymous rate limits and supporting the ecosystem.
* **Lightning Fast:** Outputs load directly as standard ComfyUI `IMAGE` and `STRING` formats, ready for immediate downstream processing (Upscaling, I2V, Compositing).

---

## 🧩 Nodes Included & Supported Models

### 1. 🌸🖼️ Pollinations Image Gen (BYOP)
Generates high-fidelity images directly to a ComfyUI `IMAGE` tensor.
* **Supported Models:** 
  * `Saauf/flux-2-klein-4b 💎`
  * `Saauf/flux-2-klein-9b 💎`
  * `Saauf/grok-imagine-image 💎`
  * `Saauf/recraft-v4.1-flash 💎`
  * `Saauf/seedream-5.0-lite 💎`
  * `alibaba/wan-2.7-image 💎`
  * `alibaba/wan-2.7-image-pro 💎`
  * `black-forest-labs/flux-3-1-image 💎`
  * `black-forest-labs/flux-3-image 💎`
  * `black-forest-labs/flux-3-image-klein 💎`
  * `black-forest-labs/flux.1-kontext-pro`
  * `black-forest-labs/flux.1-schnell`
  * `black-forest-labs/flux.1.1-pro`
  * `black-forest-labs/flux.2-flex`
  * `black-forest-labs/flux.2-klein-4b`
  * `black-forest-labs/flux.2-max 💎`
  * `black-forest-labs/flux.2-pro 💎`
  * `bytedance-seed/seedream-5-5 💎`
  * `bytedance/seedream-4.0 💎`
  * `bytedance/seedream-4.5 💎`
  * `bytedance/seedream-5.0-flash 💎`
  * `bytedance/seedream-5.0-lite 💎`
  * `bytedance/seedream-5.0-pro 💎`
  * `bytedance/seedream-5.5 💎`
  * `chigwell/gemini-3.0-pro-image 💎`
  * `chigwell/gemini-3.1-flash-image 💎`
  * `chigwell/gemini-nano-banana-2.1 💎`
  * `chigwell/gpt-image-2 💎`
  * `chigwell/gpt-image-2.5 💎`
  * `chigwell/gpt-image-2.6 💎`
  * `chigwell/qwen-image-3 💎`
  * `community/Saauf/flux-2-klein-4b 💎`
  * `community/Saauf/flux-2-klein-9b 💎`
  * `community/Saauf/grok-imagine-image 💎`
  * `community/Saauf/recraft-v4.1-flash 💎`
  * `community/Saauf/seedream-5.0-lite 💎`
  * `community/chigwell/gemini-3.0-pro-image 💎`
  * `community/chigwell/gemini-3.1-flash-image 💎`
  * `community/chigwell/gemini-nano-banana-2.1 💎`
  * `community/chigwell/gpt-image-2 💎`
  * `community/chigwell/gpt-image-2.5 💎`
  * `community/chigwell/gpt-image-2.6 💎`
  * `community/chigwell/qwen-image-3 💎`
  * `community/meow18838/image-1`
  * `community/rekty/rekty-dev-3 💎`
  * `community/rekty/rekty-dev-4 💎`
  * `community/rekty/rekty-dev-v2 💎`
  * `community/rekty/rekty-schnell 💎`
  * `community/sharktide/FLUX.2-flex:azure 💎`
  * `community/sharktide/FLUX.2-pro:azure 💎`
  * `community/sharktide/MAI-Image-2.6:azure 💎`
  * `community/sharktide/MAI-Image-2.7-Flash:azure 💎`
  * `community/sharktide/MAI-Image-2.7:azure 💎`
  * `community/sharktide/gpt-image-2.5-flare-input-cheap 💎`
  * `community/sharktide/gpt-image-2.5-sunburst-input-cheap 💎`
  * `community/sharktide/inferenceport-ai-gpt-image-2.5-flare 💎`
  * `community/sharktide/inferenceport-ai-gpt-image-2.5-sunburst 💎`
  * `community/sharktide/inferenceport-ai-gpt-image-router 💎`
  * `community/sharktide/inferenceport-ai-image-ultra 💎`
  * `community/sharktide/inferenceport-ai-lightning-image-plus`
  * `community/sharktide/inferenceport-ai-lightning-image-turbo`
  * `community/tomdacatto/gpt-image-2.5-sunburst`
  * `community/tomdacatto/grok-imagine`
  * `community/tomdacatto/grok-imagine-2 💎`
  * `community/tomdacatto/grok-imagine-2-quest`
  * `community/tomdacatto/grok-imagine-quality`
  * `community/tomdacatto/kling-image-3`
  * `community/vendouple/anima 💎`
  * `community/vendouple/luma-photon-1`
  * `flux`
  * `flux-2-flex`
  * `flux-2-pro 💎`
  * `flux-klein`
  * `google/gemini-2.5-flash-image 💎`
  * `google/gemini-3-pro-image 💎`
  * `google/gemini-3.1-flash-image 💎`
  * `google/gemini-3.1-flash-lite-image 💎`
  * `google/gemini-nano-banana-2.1 💎`
  * `google/gemini-nano-banana-3 💎`
  * `gpt-image 💎`
  * `gpt-image-1-mini 💎`
  * `gpt-image-1.5 💎`
  * `gpt-image-2 💎`
  * `gpt-image-large 💎`
  * `gptimage 💎`
  * `gptimage-large 💎`
  * `grok-imagine 💎`
  * `grok-imagine-image 💎`
  * `grok-imagine-image-2.0 💎`
  * `hotshotco/hotshot-xl 💎`
  * `ideogram-ai/ideogram-v4-balanced 💎`
  * `ideogram-ai/ideogram-v4-quality 💎`
  * `ideogram-ai/ideogram-v4-turbo 💎`
  * `ideogram-ai/ideogram-vector-1 💎`
  * `ideogram-v4-balanced 💎`
  * `ideogram-v4-quality 💎`
  * `ideogram-v4-turbo 💎`
  * `inferenceport-ai/lightning-image-turbo 💎`
  * `klein`
  * `kontext`
  * `krea 💎`
  * `krea-2 💎`
  * `krea/krea-2-medium 💎`
  * `meow18838/image-1`
  * `microsoft/mai-image-2.5-flash`
  * `microsoft/mai-image-2.6`
  * `microsoft/mai-image-2.6-flash`
  * `microsoft/mai-image-2.7`
  * `microsoft/mai-image-2.7-flash`
  * `minimax-h3-image 💎`
  * `minimax-h3-image-highspeed 💎`
  * `minimax/minimax-h3-image 💎`
  * `minimax/minimax-h3-image-highspeed 💎`
  * `nanobanana 💎`
  * `nanobanana-2 💎`
  * `nanobanana-2-lite 💎`
  * `nanobanana-lite 💎`
  * `nanobanana-pro 💎`
  * `nanobanana2 💎`
  * `nanobanana2lite 💎`
  * `openai/gpt-image-1-mini 💎`
  * `openai/gpt-image-1.5 💎`
  * `openai/gpt-image-2 💎`
  * `openai/gpt-image-2.5-flare 💎`
  * `openai/gpt-image-2.5-sunburst 💎`
  * `openai/gpt-image-2.6-flare 💎`
  * `openai/gpt-image-2.6-sunburst 💎`
  * `openmoss/moss-image`
  * `p-image 💎`
  * `p-image-edit 💎`
  * `pruna 💎`
  * `pruna-edit 💎`
  * `pruna-image 💎`
  * `pruna-image-edit 💎`
  * `prunaai/p-image 💎`
  * `prunaai/p-image-edit 💎`
  * `quiverai/arrow-2 💎`
  * `qwen-image 💎`
  * `qwen-image-2512 💎`
  * `qwen-image-3 💎`
  * `qwen-image-edit 💎`
  * `qwen-image-edit-plus 💎`
  * `qwen-image-plus 💎`
  * `qwen/qwen-image 💎`
  * `qwen/qwen-image-2.1 💎`
  * `qwen/qwen-image-2.1-pro 💎`
  * `qwen/qwen-image-2.1-turbo 💎`
  * `qwen/qwen-image-3 💎`
  * `recraft-svg 💎`
  * `recraft-v4.1-pro-vector 💎`
  * `recraft-v4.1-svg 💎`
  * `recraft-v4.1-vector 💎`
  * `recraft-vector 💎`
  * `recraft/recraft-v4.1-flash 💎`
  * `recraft/recraft-v4.1-pro-vector 💎`
  * `recraft/recraft-v4.1-vector 💎`
  * `rekty/rekty-dev-3 💎`
  * `rekty/rekty-dev-4 💎`
  * `rekty/rekty-dev-v2 💎`
  * `rekty/rekty-schnell 💎`
  * `sd3.5-large 💎`
  * `seedream 💎`
  * `seedream-5-pro 💎`
  * `seedream-5.5 💎`
  * `seedream-pro 💎`
  * `seedream-pro-5 💎`
  * `seedream5 💎`
  * `seedream5-pro 💎`
  * `sharktide/FLUX.2-flex:azure 💎`
  * `sharktide/FLUX.2-pro:azure 💎`
  * `sharktide/MAI-Image-2.6:azure 💎`
  * `sharktide/MAI-Image-2.7-Flash:azure 💎`
  * `sharktide/MAI-Image-2.7:azure 💎`
  * `sharktide/gpt-image-2.5-flare-input-cheap 💎`
  * `sharktide/gpt-image-2.5-sunburst-input-cheap 💎`
  * `sharktide/inferenceport-ai-gpt-image-2.5-flare 💎`
  * `sharktide/inferenceport-ai-gpt-image-2.5-sunburst 💎`
  * `sharktide/inferenceport-ai-gpt-image-router 💎`
  * `sharktide/inferenceport-ai-image-ultra 💎`
  * `sharktide/inferenceport-ai-lightning-image-plus`
  * `sharktide/inferenceport-ai-lightning-image-turbo`
  * `stability-ai/stable-diffusion-3.5-large 💎`
  * `stability-ai/stable-image-core 💎`
  * `stable-image-core 💎`
  * `tomdacatto/gpt-image-2.5-sunburst`
  * `tomdacatto/grok-imagine`
  * `tomdacatto/grok-imagine-2 💎`
  * `tomdacatto/grok-imagine-2-quest`
  * `tomdacatto/grok-imagine-quality`
  * `tomdacatto/kling-image-3`
  * `tongyi-mai/z-image-turbo`
  * `vendouple/anima 💎`
  * `vendouple/luma-photon-1`
  * `wan-image 💎`
  * `wan-image-pro 💎`
  * `wan-img 💎`
  * `wan-img-pro 💎`
  * `wan2.7-image 💎`
  * `wan2.7-image-pro 💎`
  * `x-ai/grok-imagine-image 💎`
  * `x-ai/grok-imagine-image-2.0 💎`
  * `z-image`
  * `z-image-turbo`
  * `zimage`
* **Parameters:** `prompt`, `model`, `width`, `height`, `seed`, `api_key`, `negative_prompt`

### 2. 🌸🎞️ Pollinations Video Gen (BYOP)
Generates high-quality AI video.
* **Supported Models:**
  * `alibaba/happyhorse-1.1 💎`
  * `alibaba/happywan 💎`
  * `alibaba/happywan-prime 💎`
  * `alibaba/wan-2.2-fast 💎`
  * `alibaba/wan-2.6 💎`
  * `alibaba/wan-2.7 💎`
  * `alibaba/wan-3.0 💎`
  * `black-forest-labs/flux-3-max 💎`
  * `black-forest-labs/flux-3.1-video 💎`
  * `bytedance/seedance-1-pro-fast 💎`
  * `bytedance/seedance-2.0 💎`
  * `bytedance/seedance-2.0-fast 💎`
  * `bytedance/seedance-2.0-mini 💎`
  * `bytedance/seedance-2.5 💎`
  * `bytedance/seedance-2.5-flash 💎`
  * `google/gemini-omni-1.2-flash 💎`
  * `google/veo-3.1-fast 💎`
  * `grok-imagine-video 💎`
  * `grok-imagine-video-1.5 💎`
  * `grok-video-pro 💎`
  * `happy-horse-1.1 💎`
  * `happyhorse 💎`
  * `happyhorse-1.1 💎`
  * `heygen/heygen-avatar-6 💎`
  * `heygen/heygen-avatar-6-turbo 💎`
  * `heygen/heygen-video-1 💎`
  * `kandinskylab/kandinsky-6.0-lite 💎`
  * `kwaivgi/kling-v3.0-pro 💎`
  * `kwaivgi/kling-v3.0-std 💎`
  * `kwaivgi/kling-v4.0-flash 💎`
  * `lightricks/ltx-2.5-fast 💎`
  * `lightricks/ltx-2.5-pro 💎`
  * `minimax-h3 💎`
  * `minimax/minimax-h3 💎`
  * `minimax/minimax-h3-max 💎`
  * `minimax/minimax-h3-max-turbo 💎`
  * `mirelo/sfx-2.0 💎`
  * `p-video 💎`
  * `p-video-1080p 💎`
  * `p-video-720p 💎`
  * `pruna-video 💎`
  * `pruna-video-1080p 💎`
  * `prunaai/p-video 💎`
  * `prunaai/p-video-2-pro-lipsync 💎`
  * `prunaai/p-video-2-pro-replace 💎`
  * `prunaai/p-video-upscale 💎`
  * `seedance-2 💎`
  * `seedance-2.0 💎`
  * `seedance-2.0-fast 💎`
  * `seedance-2.0-mini 💎`
  * `seedance-2.5 💎`
  * `seedance-2.5-flash 💎`
  * `seedance-pro 💎`
  * `veo 💎`
  * `veo-1080 💎`
  * `veo-1080p 💎`
  * `veo-3.1-fast 💎`
  * `veo-3.1-fast-1080p 💎`
  * `veo-720p 💎`
  * `video 💎`
  * `wan 💎`
  * `wan-2.2 💎`
  * `wan-2.7 💎`
  * `wan-3.0 💎`
  * `wan-fast 💎`
  * `wan-i2v 💎`
  * `wan-pro 💎`
  * `wan-pro-1080 💎`
  * `wan-pro-1080p 💎`
  * `wan2.2 💎`
  * `wan2.6 💎`
  * `wan2.7 💎`
  * `wan2.7-1080p 💎`
  * `x-ai/grok-imagine-video 💎`
  * `x-ai/grok-imagine-video-1.5 💎`
  * `x-ai/grok-imagine-video-1.5-lite 💎`
* **Parameters:** `prompt`, `model`, `seed`, `api_key`

### 3. 🌸🤖 Pollinations Text Gen (BYOP)
Leverage top-tier LLMs for prompt expansion, dynamic tagging, or scriptwriting inside your workflow.
* **Supported Models:**
  * `AkshayCoder48/Nemo`
  * `AkshayCoder48/Qwen3.5-9B-Q4_K_M.gguf`
  * `AkshayCoder48/chat-model-reasoning`
  * `AkshayCoder48/chat-model-reasoning-with-search`
  * `AkshayCoder48/chatgpt`
  * `AkshayCoder48/chatgpt-search`
  * `AkshayCoder48/claude`
  * `AkshayCoder48/claude-fable-5`
  * `AkshayCoder48/claude-opus-4-8`
  * `AkshayCoder48/claude-opus-5`
  * `AkshayCoder48/claude-search`
  * `AkshayCoder48/claude-sonnet-5`
  * `AkshayCoder48/code-pair 💎`
  * `AkshayCoder48/codestral-latest`
  * `AkshayCoder48/deepseek`
  * `AkshayCoder48/deepseek-search`
  * `AkshayCoder48/deepseek-v4-pro`
  * `AkshayCoder48/free-clips 💎`
  * `AkshayCoder48/free-voice 💎`
  * `AkshayCoder48/gemini`
  * `AkshayCoder48/gemini-search`
  * `AkshayCoder48/glm-5-2`
  * `AkshayCoder48/gpt-5-4`
  * `AkshayCoder48/gpt-5-5`
  * `AkshayCoder48/gpt-5-6-luna`
  * `AkshayCoder48/gpt-5.4-mini-no-login`
  * `AkshayCoder48/gpt-5.6-sol`
  * `AkshayCoder48/gpt-o4-mini-no-login`
  * `AkshayCoder48/grok-4-3`
  * `AkshayCoder48/grok-4-6`
  * `AkshayCoder48/grok-search`
  * `AkshayCoder48/jollygen`
  * `AkshayCoder48/kilo-auto-small`
  * `AkshayCoder48/kimi-k3`
  * `AkshayCoder48/lfm-7b`
  * `AkshayCoder48/llama3-8b`
  * `AkshayCoder48/meta`
  * `AkshayCoder48/meta-search`
  * `AkshayCoder48/minimax-m2.7`
  * `AkshayCoder48/perplexity`
  * `AkshayCoder48/perplexity-search`
  * `AkshayCoder48/prompt-to-art 💎`
  * `AkshayCoder48/qwen`
  * `AkshayCoder48/qwen3-coder-480b`
  * `AkshayCoder48/researcher 💎`
  * `AkshayCoder48/v3`
  * `AkshayCoder48/vexa`
  * `Bakhshi7889/gemma-4-31b-it`
  * `Bakhshi7889/step-5-preview`
  * `Brybod123/bryllm-deepseek-coder-v2`
  * `Brybod123/bryllm-qwen35-08b`
  * `Catniti/agnes-3.0-flash`
  * `Catniti/catniti-ai-agent`
  * `Catniti/gemini-4-carbon 💎`
  * `Catniti/gemma-4-31b-it:turbo 💎`
  * `Catniti/hy4-flash 💎`
  * `Catniti/inkling-2-mini 💎`
  * `Catniti/nemotron-3.5-lightning`
  * `Circuit-Overtime/OreoLook`
  * `CloudCompile/Deepseek-v4.1-flash-1017`
  * `CloudCompile/fusion-exp`
  * `CloudCompile/fusion-exp-free`
  * `Creatneworld/catgpt-comic 💎`
  * `Creatneworld/lamplighter 💎`
  * `Creatneworld/pen`
  * `Creatneworld/sirius-elevator-descent 💎`
  * `Davizigjojo/FreeLLMAPI`
  * `Davizigjojo/FreeLLMAPI-Fusion`
  * `Davizigjojo/blazerrouter`
  * `Davizigjojo/orchestration-agent`
  * `Derlifed/retail-fastfood-interview-coach`
  * `Guest453/idea-judge`
  * `Guest453/show-your-work`
  * `Lorodn4x/deepseek-v4-pro 💎`
  * `MarcosFRG/deepseek-v3.2`
  * `MarcosFRG/deepseek-v4.1-flash-1017:paid 💎`
  * `MarcosFRG/gemini-3-flash-preview:paid 💎`
  * `MarcosFRG/glm-5.3-flash`
  * `MarcosFRG/glm-5.3-flash:paid 💎`
  * `MarcosFRG/metraxai`
  * `MarcosFRG/minimax-m3:paid 💎`
  * `MarcosFRG/qwen3.8-27b:paid 💎`
  * `MarcosFRG/qwen3.8-flash:paid 💎`
  * `Marcus-Mok-GH/pt-copperline`
  * `Marcus-Mok-GH/pt-emberforge`
  * `Marcus-Mok-GH/pt-fieldnote`
  * `Marcus-Mok-GH/pt-harbor`
  * `Marcus-Mok-GH/pt-lantern`
  * `Marcus-Mok-GH/pt-leasing`
  * `Marcus-Mok-GH/pt-lobby`
  * `Marcus-Mok-GH/pt-northwind`
  * `Marcus-Mok-GH/pt-orbit`
  * `Marcus-Mok-GH/pt-quietloop`
  * `Marcus-Mok-GH/pt-tidepool`
  * `Saauf/glm-5.3-flash`
  * `Saauf/grok-4.20-fast`
  * `Saauf/laguna-xs-2.1`
  * `Saauf/llama3.1-8B:ultrafast`
  * `Saauf/minimax-m3.1-flash`
  * `Saauf/mistral-large-4`
  * `Saauf/nemotron-3-nano-omni`
  * `Saauf/nemotron-3-ultra`
  * `Saauf/nemotron-3.5-bolt`
  * `Saauf/nemotron-3.5-lightning`
  * `Saauf/nemotron-3.5-super-vl`
  * `Saauf/step-5-preview`
  * `Spit-fires/bonsai-image-512x512-4`
  * `YoannDev90/nvidia-mistral-large-4-1t-a52b:free`
  * `YoannDev90/qwen3.7-flash`
  * `YoannDev90/vercel-nemotron-3.5-lightning:free`
  * `ZapGaming/gpt-oss-120b-ultrafast 💎`
  * `ZapGaming/zandy-tempest`
  * `afanasevmylife/gazette`
  * `afanasevmylife/polyrouter`
  * `aikhusus2025-ctrl/ember-perch`
  * `aikhusus2025-ctrl/sirius-elevator`
  * `aikhusus2025-ctrl/sirius-scorekeeper`
  * `amazon-nova-2-lite 💎`
  * `amazon-nova-micro 💎`
  * `amazon/ergo-1.0 💎`
  * `amazon/nova-2-lite-v1 💎`
  * `amazon/nova-micro-v1 💎`
  * `anthropic/claude-fable-5 💎`
  * `anthropic/claude-fable-5.1 💎`
  * `anthropic/claude-fable-5.2 💎`
  * `anthropic/claude-haiku-4.5 💎`
  * `anthropic/claude-haiku-5.5 💎`
  * `anthropic/claude-opus-4.6 💎`
  * `anthropic/claude-opus-4.7 💎`
  * `anthropic/claude-opus-5 💎`
  * `anthropic/claude-opus-5.5 💎`
  * `anthropic/claude-opus-5.5:fast 💎`
  * `anthropic/claude-sonnet-4.6 💎`
  * `anthropic/claude-sonnet-5 💎`
  * `anthropic/claude-sonnet-5.5 💎`
  * `baseten/bison-1 💎`
  * `baseten/groundhog-1 💎`
  * `chatgpt-5.6-luna`
  * `chatgpt-5.6-sol`
  * `chatgpt-5.6-terra`
  * `chatgpt-luna`
  * `chatgpt-sol`
  * `chatgpt-terra`
  * `chigwell/claude-fable-5-2 💎`
  * `chigwell/claude-haiku-5-5 💎`
  * `chigwell/claude-opus-5-5 💎`
  * `chigwell/gemini-4-carbon 💎`
  * `chigwell/gemini-4-hydrogen 💎`
  * `chigwell/gemini-4-neon 💎`
  * `chigwell/gpt-6-astra 💎`
  * `chigwell/gpt-6.1-sol 💎`
  * `chigwell/gpt-6.1-terra 💎`
  * `chigwell/kimi-k3.1-pro 💎`
  * `chigwell/minimax-m3 💎`
  * `claude 💎`
  * `claude-fable-5 💎`
  * `claude-fast 💎`
  * `claude-haiku 💎`
  * `claude-haiku-4.5 💎`
  * `claude-large 💎`
  * `claude-opus 💎`
  * `claude-opus-4.5 💎`
  * `claude-opus-4.6 💎`
  * `claude-opus-4.7 💎`
  * `claude-opus-4.8 💎`
  * `claude-opus-5 💎`
  * `claude-sonnet 💎`
  * `claude-sonnet-4.6 💎`
  * `claude-sonnet-5 💎`
  * `cohere-command-a-plus 💎`
  * `cohere-command-a-plus-05-2026 💎`
  * `cohere/command-a-plus 💎`
  * `command-a-plus 💎`
  * `command-a-plus-05-2026 💎`
  * `community/AkshayCoder48/Nemo`
  * `community/AkshayCoder48/Qwen3.5-9B-Q4_K_M.gguf`
  * `community/AkshayCoder48/chat-model-reasoning`
  * `community/AkshayCoder48/chat-model-reasoning-with-search`
  * `community/AkshayCoder48/chatgpt`
  * `community/AkshayCoder48/chatgpt-search`
  * `community/AkshayCoder48/claude`
  * `community/AkshayCoder48/claude-fable-5`
  * `community/AkshayCoder48/claude-opus-4-8`
  * `community/AkshayCoder48/claude-opus-5`
  * `community/AkshayCoder48/claude-search`
  * `community/AkshayCoder48/claude-sonnet-5`
  * `community/AkshayCoder48/code-pair 💎`
  * `community/AkshayCoder48/codestral-latest`
  * `community/AkshayCoder48/deepseek`
  * `community/AkshayCoder48/deepseek-search`
  * `community/AkshayCoder48/deepseek-v4-pro`
  * `community/AkshayCoder48/free-clips 💎`
  * `community/AkshayCoder48/free-voice 💎`
  * `community/AkshayCoder48/gemini`
  * `community/AkshayCoder48/gemini-search`
  * `community/AkshayCoder48/glm-5-2`
  * `community/AkshayCoder48/gpt-5-4`
  * `community/AkshayCoder48/gpt-5-5`
  * `community/AkshayCoder48/gpt-5-6-luna`
  * `community/AkshayCoder48/gpt-5.4-mini-no-login`
  * `community/AkshayCoder48/gpt-5.6-sol`
  * `community/AkshayCoder48/gpt-o4-mini-no-login`
  * `community/AkshayCoder48/grok-4-3`
  * `community/AkshayCoder48/grok-4-6`
  * `community/AkshayCoder48/grok-search`
  * `community/AkshayCoder48/jollygen`
  * `community/AkshayCoder48/kilo-auto-small`
  * `community/AkshayCoder48/kimi-k3`
  * `community/AkshayCoder48/lfm-7b`
  * `community/AkshayCoder48/llama3-8b`
  * `community/AkshayCoder48/meta`
  * `community/AkshayCoder48/meta-search`
  * `community/AkshayCoder48/minimax-m2.7`
  * `community/AkshayCoder48/perplexity`
  * `community/AkshayCoder48/perplexity-search`
  * `community/AkshayCoder48/prompt-to-art 💎`
  * `community/AkshayCoder48/qwen`
  * `community/AkshayCoder48/qwen3-coder-480b`
  * `community/AkshayCoder48/researcher 💎`
  * `community/AkshayCoder48/v3`
  * `community/AkshayCoder48/vexa`
  * `community/Bakhshi7889/gemma-4-31b-it`
  * `community/Bakhshi7889/step-5-preview`
  * `community/Brybod123/bryllm-deepseek-coder-v2`
  * `community/Brybod123/bryllm-qwen35-08b`
  * `community/Catniti/agnes-3.0-flash`
  * `community/Catniti/catniti-ai-agent`
  * `community/Catniti/gemini-4-carbon 💎`
  * `community/Catniti/gemma-4-31b-it:turbo 💎`
  * `community/Catniti/hy4-flash 💎`
  * `community/Catniti/inkling-2-mini 💎`
  * `community/Catniti/nemotron-3.5-lightning`
  * `community/Circuit-Overtime/OreoLook`
  * `community/CloudCompile/Deepseek-v4.1-flash-1017`
  * `community/CloudCompile/fusion-exp`
  * `community/CloudCompile/fusion-exp-free`
  * `community/Creatneworld/catgpt-comic 💎`
  * `community/Creatneworld/lamplighter 💎`
  * `community/Creatneworld/pen`
  * `community/Creatneworld/sirius-elevator-descent 💎`
  * `community/Davizigjojo/FreeLLMAPI`
  * `community/Davizigjojo/FreeLLMAPI-Fusion`
  * `community/Davizigjojo/blazerrouter`
  * `community/Davizigjojo/orchestration-agent`
  * `community/Derlifed/retail-fastfood-interview-coach`
  * `community/Guest453/idea-judge`
  * `community/Guest453/show-your-work`
  * `community/Lorodn4x/deepseek-v4-pro 💎`
  * `community/MarcosFRG/deepseek-v3.2`
  * `community/MarcosFRG/deepseek-v4.1-flash-1017:paid 💎`
  * `community/MarcosFRG/gemini-3-flash-preview:paid 💎`
  * `community/MarcosFRG/glm-5.3-flash`
  * `community/MarcosFRG/glm-5.3-flash:paid 💎`
  * `community/MarcosFRG/metraxai`
  * `community/MarcosFRG/minimax-m3:paid 💎`
  * `community/MarcosFRG/qwen3.8-27b:paid 💎`
  * `community/MarcosFRG/qwen3.8-flash:paid 💎`
  * `community/Marcus-Mok-GH/pt-copperline`
  * `community/Marcus-Mok-GH/pt-emberforge`
  * `community/Marcus-Mok-GH/pt-fieldnote`
  * `community/Marcus-Mok-GH/pt-harbor`
  * `community/Marcus-Mok-GH/pt-lantern`
  * `community/Marcus-Mok-GH/pt-leasing`
  * `community/Marcus-Mok-GH/pt-lobby`
  * `community/Marcus-Mok-GH/pt-northwind`
  * `community/Marcus-Mok-GH/pt-orbit`
  * `community/Marcus-Mok-GH/pt-quietloop`
  * `community/Marcus-Mok-GH/pt-tidepool`
  * `community/Saauf/glm-5.3-flash`
  * `community/Saauf/grok-4.20-fast`
  * `community/Saauf/laguna-xs-2.1`
  * `community/Saauf/llama3.1-8B:ultrafast`
  * `community/Saauf/minimax-m3.1-flash`
  * `community/Saauf/mistral-large-4`
  * `community/Saauf/nemotron-3-nano-omni`
  * `community/Saauf/nemotron-3-ultra`
  * `community/Saauf/nemotron-3.5-bolt`
  * `community/Saauf/nemotron-3.5-lightning`
  * `community/Saauf/nemotron-3.5-super-vl`
  * `community/Saauf/step-5-preview`
  * `community/Spit-fires/bonsai-image-512x512-4`
  * `community/YoannDev90/nvidia-mistral-large-4-1t-a52b:free`
  * `community/YoannDev90/qwen3.7-flash`
  * `community/YoannDev90/vercel-nemotron-3.5-lightning:free`
  * `community/ZapGaming/gpt-oss-120b-ultrafast 💎`
  * `community/ZapGaming/zandy-tempest`
  * `community/afanasevmylife/gazette`
  * `community/afanasevmylife/polyrouter`
  * `community/aikhusus2025-ctrl/ember-perch`
  * `community/aikhusus2025-ctrl/sirius-elevator`
  * `community/aikhusus2025-ctrl/sirius-scorekeeper`
  * `community/chigwell/claude-fable-5-2 💎`
  * `community/chigwell/claude-haiku-5-5 💎`
  * `community/chigwell/claude-opus-5-5 💎`
  * `community/chigwell/gemini-4-carbon 💎`
  * `community/chigwell/gemini-4-hydrogen 💎`
  * `community/chigwell/gemini-4-neon 💎`
  * `community/chigwell/gpt-6-astra 💎`
  * `community/chigwell/gpt-6.1-sol 💎`
  * `community/chigwell/gpt-6.1-terra 💎`
  * `community/chigwell/kimi-k3.1-pro 💎`
  * `community/chigwell/minimax-m3 💎`
  * `community/danhquach/bug-report-writer`
  * `community/danhquach/prompt-enhancer`
  * `community/fabricetayou/fabel`
  * `community/fabricetayou/pica`
  * `community/fadyabohamza-netizen/frugal`
  * `community/gggff123/gpt-5-nano`
  * `community/iotserver24/deepseek-fast`
  * `community/iotserver24/glm-5.3 💎`
  * `community/iotserver24/gpt-5-6-sol`
  * `community/iotserver24/kimi-k3 💎`
  * `community/iotserver24/route-r3ap3r`
  * `community/iotserver24/supercharge`
  * `community/mhmdrizki803-boop/towers-aurora-copy`
  * `community/mhmdrizki803-boop/towers-byte-foundry`
  * `community/mhmdrizki803-boop/towers-echo-support`
  * `community/mhmdrizki803-boop/towers-hexa-research`
  * `community/mhmdrizki803-boop/towers-ledger-owls`
  * `community/mhmdrizki803-boop/towers-nova-outreach`
  * `community/mhmdrizki803-boop/towers-pixel-bloom`
  * `community/mhmdrizki803-boop/towers-signal-reports`
  * `community/mikl-shortcuts/ministral-3`
  * `community/patbing/tower-researcher`
  * `community/patbing/tower-reviewer`
  * `community/patbing/tower-writer`
  * `community/pollinations-ai/catgpt`
  * `community/pollinations-ai/floret`
  * `community/pollinations-ai/midijourney 💎`
  * `community/pollinations-ai/opposite-prompt`
  * `community/pollinations-ai/polli`
  * `community/rekty/towers-atlas-freight`
  * `community/rekty/towers-foundry-legal`
  * `community/rekty/towers-helios-grid`
  * `community/rekty/towers-kite-fulfilment`
  * `community/rekty/towers-lumen-health`
  * `community/rekty/towers-orbit-education`
  * `community/rekty/towers-prism-media`
  * `community/rekty/towers-quill-co`
  * `community/rekty/towers-sky-brew-labs`
  * `community/rekty/towers-verdant-analytics`
  * `community/scriptsnsenses-sys/converse-1.3:free`
  * `community/scriptsnsenses-sys/converse-1.4:free`
  * `community/scriptsnsenses-sys/deepseek-v4.1-flash-1017`
  * `community/scriptsnsenses-sys/gpt-6-luna:free`
  * `community/sharktide/3D-agent`
  * `community/sharktide/azure-gpt-5.4-nano`
  * `community/sharktide/azure-mistral-large-4:azure:data-zone 💎`
  * `community/sharktide/azure-nemotron-3-ultra:data-zone`
  * `community/sharktide/inferenceport-ai-deepseek-v3.2:azure:data-zone 💎`
  * `community/sharktide/inferenceport-ai-gemini-2.5-flash 💎`
  * `community/sharktide/inferenceport-ai-gpt-6-luna 💎`
  * `community/sharktide/inferenceport-ai-kimi-k2.7-code 💎`
  * `community/sharktide/inferenceport-ai-kimi-k2.7-code-deep-logician 💎`
  * `community/sharktide/inferenceport-ai-lightning-text-v2`
  * `community/sharktide/inferenceport-ai-lightning-text-v2-expanded-knowledge`
  * `community/sharktide/inferenceport-ai-lightning-text-v2.1 💎`
  * `community/sharktide/inferenceport-ai-minimax-m3 💎`
  * `community/sharktide/inferenceport-ai-qwen-3.8-27b 💎`
  * `community/sharktide/inferenceport.ai-gpt-oss-20b`
  * `community/smplstuff/falcon-h1-tiny`
  * `community/smplstuff/qwen3-0.6b`
  * `community/smplstuff/title-generator`
  * `community/solarnode-developement/M3`
  * `community/timemachine-studio/mercury2`
  * `community/tomdacatto/Humanish-Roleplay-Llama-3.1-8B 💎`
  * `community/tomdacatto/Qwen3.8-27B-Uncensored 💎`
  * `community/tomdacatto/gemini-3-8-flash 💎`
  * `community/tomdacatto/gemma-4-31B-it-uncensored 💎`
  * `community/tomdacatto/gemma-4-31b-fast`
  * `community/tomdacatto/gotcha-scout`
  * `community/tomdacatto/kimi-k3.1-pro 💎`
  * `community/tomdacatto/llama-3.1-8B`
  * `community/tomdacatto/tiered-health-router`
  * `community/tomdacatto/tower-fieldnotes`
  * `community/tomdacatto/tower-kitchen-table`
  * `community/tomdacatto/tower-noticeboard`
  * `community/tomdacatto/tower-patchwork`
  * `community/tomdacatto/tower-stillwater`
  * `community/tomdacatto/tower-tidewatch`
  * `community/vendouple/claude-opus-5.5:stable 💎`
  * `community/vendouple/claude-sonnet-5.5:stable 💎`
  * `community/vendouple/deepseek-v4.1-flash-1017`
  * `community/vendouple/glm-5.3`
  * `community/vendouple/gpt-6-luna`
  * `community/vendouple/gpt-6-luna:stable 💎`
  * `community/vendouple/gpt-6.1-sol`
  * `community/vendouple/gpt-6.1-sol:stable 💎`
  * `community/vendouple/gpt-6.2-sol:stable 💎`
  * `community/vendouple/mimo-v2.6-pro 💎`
  * `community/voodoohop/airforce-doubao-pro`
  * `community/voodoohop/airforce-grok-4-fast`
  * `community/voodoohop/airforce-qwen3-max`
  * `community/voodoohop/catgpt-comic 💎`
  * `community/voodoohop/email-overview 💎`
  * `community/xiaotian1171/atrium-civic-atlas`
  * `community/xiaotian1171/atrium-clearclause`
  * `community/xiaotian1171/atrium-concierge`
  * `community/xiaotian1171/atrium-fieldnotes`
  * `community/xiaotian1171/atrium-loop-and-loom`
  * `community/xiaotian1171/atrium-mise-en-place`
  * `community/xiaotian1171/atrium-northstar-climate`
  * `community/xiaotian1171/atrium-papertrail-bio`
  * `community/xiaotian1171/atrium-shelflife`
  * `community/xiaotian1171/atrium-soundpost`
  * `community/xiaotian1171/atrium-tinyfactory`
  * `community/xiaotian1171/triage-router`
  * `community/zero2launch/gemini-3.6-flash 💎`
  * `d1.2 💎`
  * `danhquach/bug-report-writer`
  * `danhquach/prompt-enhancer`
  * `deepseek`
  * `deepseek-flash`
  * `deepseek-lite`
  * `deepseek-pro 💎`
  * `deepseek-v4`
  * `deepseek-v4-flash`
  * `deepseek-v4-lite`
  * `deepseek-v4-pro 💎`
  * `deepseek/deepseek-v4-flash`
  * `deepseek/deepseek-v4-flash-vision-exp 💎`
  * `deepseek/deepseek-v4-pro 💎`
  * `deepseek/deepseek-v4.1-flash`
  * `deepseek/deepseek-v4.1-flash-1017`
  * `fabricetayou/fabel`
  * `fabricetayou/pica`
  * `fadyabohamza-netizen/frugal`
  * `gemini 💎`
  * `gemini-2.5-flash-lite 💎`
  * `gemini-2.5-flash-lite-search 💎`
  * `gemini-2.5-flash-search 💎`
  * `gemini-2.5-pro 💎`
  * `gemini-3-flash 💎`
  * `gemini-3-flash-preview 💎`
  * `gemini-3.1-flash-lite 💎`
  * `gemini-3.1-flash-lite-preview 💎`
  * `gemini-3.1-flash-lite-search 💎`
  * `gemini-3.1-pro 💎`
  * `gemini-3.5-flash 💎`
  * `gemini-3.5-flash-lite 💎`
  * `gemini-3.5-flash-lite-search 💎`
  * `gemini-3.5-flash-search 💎`
  * `gemini-3.6-flash 💎`
  * `gemini-3.6-flash-search 💎`
  * `gemini-fast 💎`
  * `gemini-flash-lite 💎`
  * `gemini-flash-lite-3.1 💎`
  * `gemini-flash-lite-3.5 💎`
  * `gemini-large 💎`
  * `gemini-search 💎`
  * `gemini-search-fast 💎`
  * `gemini-search-large 💎`
  * `gemma 💎`
  * `gemma-4 💎`
  * `gemma-4-26b 💎`
  * `gemma-4-26b-a4b 💎`
  * `gemma-4-26b-a4b-it 💎`
  * `gemma-4-31b 💎`
  * `gemma-4-31b-it 💎`
  * `gemma-large 💎`
  * `gggff123/gpt-5-nano`
  * `glm 💎`
  * `glm-5.2 💎`
  * `glm-5.3`
  * `glm-5p2 💎`
  * `google/gemini-2.5-flash-lite 💎`
  * `google/gemini-2.5-flash-lite:search 💎`
  * `google/gemini-3-flash-preview 💎`
  * `google/gemini-3.1-pro-preview 💎`
  * `google/gemini-3.5-flash-lite 💎`
  * `google/gemini-3.7-flash 💎`
  * `google/gemini-3.8-flash 💎`
  * `google/gemini-4-argon 💎`
  * `google/gemini-4-carbon 💎`
  * `google/gemini-4-hydrogen 💎`
  * `google/gemini-4-neon 💎`
  * `google/gemini-decision-1 💎`
  * `google/gemma-4-26b-a4b-it 💎`
  * `google/gemma-4-31b-it 💎`
  * `google/gemma-4-31b-it:turbo 💎`
  * `gpt-4o-mini-audio-preview`
  * `gpt-4o-mini-audio-preview-2024-12-17`
  * `gpt-5-mini`
  * `gpt-5-nano`
  * `gpt-5-nano-2025-08-07`
  * `gpt-5.2`
  * `gpt-5.2-reasoning`
  * `gpt-5.4`
  * `gpt-5.4-mini`
  * `gpt-5.4-nano`
  * `gpt-5.4-reasoning`
  * `gpt-5.5`
  * `gpt-5.5-reasoning`
  * `gpt-5.6-luna`
  * `gpt-5.6-sol`
  * `gpt-5.6-terra`
  * `gpt-audio`
  * `gpt-audio-1.5`
  * `gpt-audio-2025-12-15`
  * `gpt-audio-mini`
  * `gpt-audio-mini-2025-12-15`
  * `gpt-oss 💎`
  * `gpt-oss-20b 💎`
  * `grok`
  * `grok-4`
  * `grok-4-1-fast`
  * `grok-4-1-fast-non-reasoning`
  * `grok-4-1-fast-reasoning`
  * `grok-4-20`
  * `grok-4-20-non-reasoning`
  * `grok-4-20-reasoning`
  * `grok-4-3`
  * `grok-4-5`
  * `grok-4-fast`
  * `grok-4.3`
  * `grok-4.5`
  * `grok-4.6`
  * `grok-fast`
  * `grok-large`
  * `grok-legacy`
  * `grok-non-reasoning`
  * `grok-reasoning`
  * `heygen/heygen-decision-1 💎`
  * `inception 💎`
  * `inception-mercury 💎`
  * `inception/mercury-2 💎`
  * `inception/mercury-3 💎`
  * `inclusionai/ling-3.0-flash-vl 💎`
  * `inclusionai/ling-3.1-flash 💎`
  * `inclusionai/ling-3.2-air 💎`
  * `inclusionai/ling-3.2-flash 💎`
  * `inclusionai/lingsante-3.1-air-vl 💎`
  * `inferenceport-ai/ipai-3-flash 💎`
  * `inferenceport-ai/ipai-3-max 💎`
  * `inferenceport-ai/ipai-3-pro 💎`
  * `inferenceport-ai/ipai-3-ultra 💎`
  * `inferenceport-ai/lightning-text-v2 💎`
  * `inferenceport-ai/lightning-text-v2.1 💎`
  * `inkling 💎`
  * `inkling-small 💎`
  * `inkling-small-20260730 💎`
  * `iotserver24/deepseek-fast`
  * `iotserver24/glm-5.3 💎`
  * `iotserver24/gpt-5-6-sol`
  * `iotserver24/kimi-k3 💎`
  * `iotserver24/route-r3ap3r`
  * `iotserver24/supercharge`
  * `jaredpalmer/kev-4b 💎`
  * `jev 💎`
  * `kimi`
  * `kimi-code 💎`
  * `kimi-k2.6`
  * `kimi-k2.7 💎`
  * `kimi-k2.7-code 💎`
  * `kimi-k2p6`
  * `kimi-k2p7 💎`
  * `kimi-k3`
  * `kimi-large`
  * `kimi-reasoning`
  * `kimi-thinking`
  * `liquid/d1 💎`
  * `liquid/d1.2 💎`
  * `liquid/d1.3-ultra 💎`
  * `llama`
  * `llama-3.3`
  * `llama-3.3-70b`
  * `llama-4`
  * `llama-4-maverick`
  * `llama-4-maverick-17b-128e-instruct-fp8`
  * `llama-4-scout 💎`
  * `llama-4-scout-17b-16e-instruct 💎`
  * `llama-maverick`
  * `llama-maverick-17b`
  * `llama-scout 💎`
  * `llama-scout-17b 💎`
  * `llama-v3p3-70b-instruct`
  * `mercury 💎`
  * `mercury-2 💎`
  * `meta/llama-3.3-70b-instruct`
  * `meta/llama-4-maverick`
  * `meta/llama-4-scout 💎`
  * `meta/muse-ember 💎`
  * `meta/muse-glimmer-30b 💎`
  * `meta/muse-spark-1.2 💎`
  * `meta/muse-spark-1.3 💎`
  * `meta/muse-spark-open`
  * `meta/muse-wonder-1.0 💎`
  * `mhmdrizki803-boop/towers-aurora-copy`
  * `mhmdrizki803-boop/towers-byte-foundry`
  * `mhmdrizki803-boop/towers-echo-support`
  * `mhmdrizki803-boop/towers-hexa-research`
  * `mhmdrizki803-boop/towers-ledger-owls`
  * `mhmdrizki803-boop/towers-nova-outreach`
  * `mhmdrizki803-boop/towers-pixel-bloom`
  * `mhmdrizki803-boop/towers-signal-reports`
  * `microsoft/microsoft-decision-1`
  * `microsoft/microsoft-decision-1.1`
  * `midijourney`
  * `midijourney-large`
  * `mikl-shortcuts/ministral-3`
  * `minimax`
  * `minimax-3`
  * `minimax-m2.5 💎`
  * `minimax-m2.7 💎`
  * `minimax-m2p5 💎`
  * `minimax-m2p7 💎`
  * `minimax-m3`
  * `minimax-m4 💎`
  * `minimax/minimax-m2.7 💎`
  * `minimax/minimax-m3`
  * `minimax/minimax-m3.1-flash 💎`
  * `minimax/minimax-m4 💎`
  * `minimax3`
  * `mistral 💎`
  * `mistral-4 💎`
  * `mistral-large`
  * `mistral-large-3`
  * `mistral-small 💎`
  * `mistral-small-2503 💎`
  * `mistral-small-2603 💎`
  * `mistral-small-3.1 💎`
  * `mistral-small-3.2 💎`
  * `mistral-small-3.2-24b-instruct-2506 💎`
  * `mistral-small-4 💎`
  * `mistralai/mistral-large-3`
  * `mistralai/mistral-large-4`
  * `mistralai/mistral-small-3.2 💎`
  * `mistralai/mistral-small-4 💎`
  * `moonshotai/kimi-k2.6`
  * `moonshotai/kimi-k2.7-code 💎`
  * `moonshotai/kimi-k3`
  * `moonshotai/kimi-k3.1-pro`
  * `moonshotai/kimi-k3.1-pro-highspeed 💎`
  * `muse-glimmer 💎`
  * `muse-spark 💎`
  * `muse-spark-1.1 💎`
  * `muse-spark-1.2 💎`
  * `nemotron`
  * `nemotron-3-ultra`
  * `nemotron-3-ultra-550b-a55b`
  * `nemotron-3.5-lightning`
  * `nova 💎`
  * `nova-2 💎`
  * `nova-2-lite 💎`
  * `nova-fast 💎`
  * `nova-micro 💎`
  * `nvidia-nemotron-3-ultra`
  * `nvidia/nemotron-3-ultra`
  * `nvidia/nemotron-3.5-lightning`
  * `nvidia/nemotron-3.5-super-vl 💎`
  * `openai`
  * `openai-audio`
  * `openai-audio-large`
  * `openai-fast`
  * `openai-large`
  * `openai-mini`
  * `openai-reasoning`
  * `openai/gpt-4o-mini 💎`
  * `openai/gpt-5-nano`
  * `openai/gpt-5.3-codex`
  * `openai/gpt-5.4`
  * `openai/gpt-5.4-mini`
  * `openai/gpt-5.4-nano`
  * `openai/gpt-5.5`
  * `openai/gpt-5.6-luna`
  * `openai/gpt-5.6-sol`
  * `openai/gpt-5.6-terra`
  * `openai/gpt-6-astra 💎`
  * `openai/gpt-6-luna`
  * `openai/gpt-6-luna-decisions 💎`
  * `openai/gpt-6-sol`
  * `openai/gpt-6.1-sol`
  * `openai/gpt-6.1-terra`
  * `openai/gpt-6.2-astra 💎`
  * `openai/gpt-6.2-sol`
  * `openai/gpt-audio-1.5`
  * `openai/gpt-audio-mini`
  * `openai/gpt-oss-20b 💎`
  * `ovh-reasoning 💎`
  * `patbing/tower-researcher`
  * `patbing/tower-reviewer`
  * `patbing/tower-writer`
  * `perplexity 💎`
  * `perplexity-deep 💎`
  * `perplexity-fast 💎`
  * `perplexity-high 💎`
  * `perplexity-pro 💎`
  * `perplexity-reasoning 💎`
  * `perplexity/pplx-decider-v1.1-27b 💎`
  * `perplexity/pplx-decider-v1.2 💎`
  * `perplexity/sonar 💎`
  * `perplexity/sonar-pro 💎`
  * `perplexity/sonar-reasoning-pro 💎`
  * `pollinations-ai/catgpt`
  * `pollinations-ai/floret`
  * `pollinations-ai/midijourney 💎`
  * `pollinations-ai/opposite-prompt`
  * `pollinations-ai/polli`
  * `pollinations/midijourney`
  * `pollinations/midijourney-large`
  * `qwen-coder 💎`
  * `qwen-coder-large 💎`
  * `qwen-large 💎`
  * `qwen-max 💎`
  * `qwen-safety`
  * `qwen-vision 💎`
  * `qwen-vl 💎`
  * `qwen/qwen3-coder-30b-a3b-instruct 💎`
  * `qwen/qwen3-coder-next 💎`
  * `qwen/qwen3-vl-30b-a3b-instruct 💎`
  * `qwen/qwen3.7-flash 💎`
  * `qwen/qwen3.7-max 💎`
  * `qwen/qwen3.7-plus 💎`
  * `qwen/qwen3.8-2.4t-a95b 💎`
  * `qwen/qwen3.8-27b 💎`
  * `qwen/qwen3.8-flash 💎`
  * `qwen/qwen3.8-max 💎`
  * `qwen/qwen3.8-max-0902 💎`
  * `qwen/qwen3guard-gen-8b`
  * `qwen/qwen4-35b-a3b 💎`
  * `qwen/qwen4-max 💎`
  * `qwen3-coder 💎`
  * `qwen3-coder-30b-a3b-instruct 💎`
  * `qwen3-coder-next 💎`
  * `qwen3-vl 💎`
  * `qwen3-vl-30b-a3b-instruct 💎`
  * `qwen3-vl-instruct 💎`
  * `qwen3-vl-plus 💎`
  * `qwen3.6 💎`
  * `qwen3.6-plus 💎`
  * `qwen3.7 💎`
  * `qwen3.7-flash 💎`
  * `qwen3.7-max 💎`
  * `qwen3.7-plus 💎`
  * `qwen3.8-2.4t-a95b 💎`
  * `qwen3.8-27b 💎`
  * `qwen3.8-max 💎`
  * `qwen3guard-gen-8b`
  * `qwen3p6-plus 💎`
  * `qwen3p7-max 💎`
  * `qwen3p7-plus 💎`
  * `reflection/beam-1.0 💎`
  * `rekty/towers-atlas-freight`
  * `rekty/towers-foundry-legal`
  * `rekty/towers-helios-grid`
  * `rekty/towers-kite-fulfilment`
  * `rekty/towers-lumen-health`
  * `rekty/towers-orbit-education`
  * `rekty/towers-prism-media`
  * `rekty/towers-quill-co`
  * `rekty/towers-sky-brew-labs`
  * `rekty/towers-verdant-analytics`
  * `respan/span-01-lite`
  * `scriptsnsenses-sys/converse-1.3:free`
  * `scriptsnsenses-sys/converse-1.4:free`
  * `scriptsnsenses-sys/deepseek-v4.1-flash-1017`
  * `scriptsnsenses-sys/gpt-6-luna:free`
  * `sharktide/3D-agent`
  * `sharktide/azure-gpt-5.4-nano`
  * `sharktide/azure-mistral-large-4:azure:data-zone 💎`
  * `sharktide/azure-nemotron-3-ultra:data-zone`
  * `sharktide/inferenceport-ai-deepseek-v3.2:azure:data-zone 💎`
  * `sharktide/inferenceport-ai-gemini-2.5-flash 💎`
  * `sharktide/inferenceport-ai-gpt-6-luna 💎`
  * `sharktide/inferenceport-ai-kimi-k2.7-code 💎`
  * `sharktide/inferenceport-ai-kimi-k2.7-code-deep-logician 💎`
  * `sharktide/inferenceport-ai-lightning-text-v2`
  * `sharktide/inferenceport-ai-lightning-text-v2-expanded-knowledge`
  * `sharktide/inferenceport-ai-lightning-text-v2.1 💎`
  * `sharktide/inferenceport-ai-minimax-m3 💎`
  * `sharktide/inferenceport-ai-qwen-3.8-27b 💎`
  * `sharktide/inferenceport.ai-gpt-oss-20b`
  * `smplstuff/falcon-h1-tiny`
  * `smplstuff/qwen3-0.6b`
  * `smplstuff/title-generator`
  * `solarnode-developement/M3`
  * `sonar 💎`
  * `sonar-deep 💎`
  * `sonar-pro 💎`
  * `sonar-reasoning 💎`
  * `sonar-reasoning-pro 💎`
  * `sonnet-5 💎`
  * `spark 💎`
  * `spark-1.1 💎`
  * `step-3.7-flash 💎`
  * `step-flash 💎`
  * `step-flash-3.7 💎`
  * `stepfun-flash 💎`
  * `stepfun/step-3.7-flash 💎`
  * `stepfun/step-5 💎`
  * `stepfun/step-5-preview 💎`
  * `subquadratic/subq-savant-1.4 💎`
  * `subquadratic/subq-snap-1.2 💎`
  * `tencent/hy3 💎`
  * `tencent/hy4-flash`
  * `tencent/hy4-preview 💎`
  * `thinkingmachines/inkling-2-mini 💎`
  * `thinkingmachines/inkling-2-small 💎`
  * `thinkingmachines/inkling-small 💎`
  * `timemachine-studio/mercury2`
  * `tomdacatto/Humanish-Roleplay-Llama-3.1-8B 💎`
  * `tomdacatto/Qwen3.8-27B-Uncensored 💎`
  * `tomdacatto/gemini-3-8-flash 💎`
  * `tomdacatto/gemma-4-31B-it-uncensored 💎`
  * `tomdacatto/gemma-4-31b-fast`
  * `tomdacatto/gotcha-scout`
  * `tomdacatto/kimi-k3.1-pro 💎`
  * `tomdacatto/llama-3.1-8B`
  * `tomdacatto/tiered-health-router`
  * `tomdacatto/tower-fieldnotes`
  * `tomdacatto/tower-kitchen-table`
  * `tomdacatto/tower-noticeboard`
  * `tomdacatto/tower-patchwork`
  * `tomdacatto/tower-stillwater`
  * `tomdacatto/tower-tidewatch`
  * `typesafe/jev 💎`
  * `typesafe/jev-1.13 💎`
  * `typesafe/jev-1.14 💎`
  * `upstage/solar-mini-4-5 💎`
  * `vendouple/claude-opus-5.5:stable 💎`
  * `vendouple/claude-sonnet-5.5:stable 💎`
  * `vendouple/deepseek-v4.1-flash-1017`
  * `vendouple/glm-5.3`
  * `vendouple/gpt-6-luna`
  * `vendouple/gpt-6-luna:stable 💎`
  * `vendouple/gpt-6.1-sol`
  * `vendouple/gpt-6.1-sol:stable 💎`
  * `vendouple/gpt-6.2-sol:stable 💎`
  * `vendouple/mimo-v2.6-pro 💎`
  * `vllm-sr/d3`
  * `voodoohop/airforce-doubao-pro`
  * `voodoohop/airforce-grok-4-fast`
  * `voodoohop/airforce-qwen3-max`
  * `voodoohop/catgpt-comic 💎`
  * `voodoohop/email-overview 💎`
  * `x-ai/grok-4.20`
  * `x-ai/grok-4.3`
  * `x-ai/grok-4.6`
  * `x-ai/grok-4.7`
  * `xiaomi/mimo-v2.6-flash 💎`
  * `xiaomi/mimo-v2.6-pro 💎`
  * `xiaotian1171/atrium-civic-atlas`
  * `xiaotian1171/atrium-clearclause`
  * `xiaotian1171/atrium-concierge`
  * `xiaotian1171/atrium-fieldnotes`
  * `xiaotian1171/atrium-loop-and-loom`
  * `xiaotian1171/atrium-mise-en-place`
  * `xiaotian1171/atrium-northstar-climate`
  * `xiaotian1171/atrium-papertrail-bio`
  * `xiaotian1171/atrium-shelflife`
  * `xiaotian1171/atrium-soundpost`
  * `xiaotian1171/atrium-tinyfactory`
  * `xiaotian1171/triage-router`
  * `z-ai/glm-5.2 💎`
  * `z-ai/glm-5.3`
  * `z-ai/glm-5.3-flash`
  * `z-ai/glm-5.3-flashx 💎`
  * `z-ai/glm-5.4 💎`
  * `zero2launch/gemini-3.6-flash 💎`
* **Parameters:** `prompt`, `system_instruction`, `model`, `temperature`, `seed`, `api_key`

### 4.🌸🔊 Pollinations Audio Gen (BYOP)
Text-to-speech, music generation, and audio transcription.
* **Supported Models:**
  * `Catniti/fish-audio-s2.1-pro 💎`
  * `Catniti/whisper-large-v3`
  * `Catniti/whisper-large-v3-turbo`
  * `Saauf/whisper-large-v3`
  * `Saauf/whisper-large-v3-turbo`
  * `assemblyai-pro 💎`
  * `assemblyai-u2 💎`
  * `assemblyai-u3-pro 💎`
  * `assemblyai-u3.5-pro 💎`
  * `assemblyai-universal-2 💎`
  * `assemblyai-universal-3-5-pro 💎`
  * `assemblyai-universal-3-pro 💎`
  * `assemblyai-universal-3.5-pro 💎`
  * `assemblyai/universal-2 💎`
  * `assemblyai/universal-3.5-pro 💎`
  * `audio-cleanup 💎`
  * `community/Catniti/fish-audio-s2.1-pro 💎`
  * `community/Catniti/whisper-large-v3`
  * `community/Catniti/whisper-large-v3-turbo`
  * `community/Saauf/whisper-large-v3`
  * `community/Saauf/whisper-large-v3-turbo`
  * `community/sharktide/tts-1-hd:azure 💎`
  * `community/sharktide/tts-1:azure 💎`
  * `csm 💎`
  * `csm-1b 💎`
  * `dialogue 💎`
  * `eleven 💎`
  * `eleven-dialogue 💎`
  * `eleven-flash 💎`
  * `eleven-multilingual-v2 💎`
  * `eleven-sfx 💎`
  * `eleven-sound-effects 💎`
  * `eleven-v2 💎`
  * `eleven-voice-changer 💎`
  * `eleven-voice-isolator 💎`
  * `elevenflash 💎`
  * `elevenlabs 💎`
  * `elevenlabs/eleven-flash-v2.5 💎`
  * `elevenlabs/eleven-multilingual-sts-v2 💎`
  * `elevenlabs/eleven-multilingual-v2 💎`
  * `elevenlabs/eleven-text-to-sound-v2 💎`
  * `elevenlabs/eleven-text-to-sound-v3 💎`
  * `elevenlabs/eleven-v3 💎`
  * `elevenlabs/eleven-v3:dialogue 💎`
  * `elevenlabs/eleven-v4 💎`
  * `elevenlabs/eleven-v4-turbo 💎`
  * `elevenlabs/music-v2 💎`
  * `elevenlabs/music-v2.5 💎`
  * `elevenlabs/scribe-v2 💎`
  * `elevenlabs/scribe-v3 💎`
  * `elevenlabs/stem-separation 💎`
  * `elevenlabs/voice-isolator 💎`
  * `elevenmusic 💎`
  * `fal-ai/stable-audio-3/medium 💎`
  * `fish-audio-s2.1-pro 💎`
  * `fish-audio/s2.1-pro 💎`
  * `flash 💎`
  * `google/gemini-3.5-transcribe 💎`
  * `google/gemini-3.8-flash-lite-tts 💎`
  * `google/gemini-3.8-flash-tts 💎`
  * `google/lyria-3-clip-preview 💎`
  * `google/lyria-3.5 💎`
  * `gpt-4o-transcribe`
  * `gpt-transcribe`
  * `grok-transcribe 💎`
  * `grok-tts 💎`
  * `hexgrad-kokoro-82m 💎`
  * `hexgrad/kokoro-82m 💎`
  * `kokoro 💎`
  * `kokoro-82m 💎`
  * `kokoro-tts 💎`
  * `lyria 💎`
  * `lyria-3 💎`
  * `lyria-3-clip 💎`
  * `microsoft/mai-transcribe-2`
  * `microsoft/mai-transcribe-2.5`
  * `microsoft/mai-voice-2.1`
  * `microsoft/mai-voice-2.1-flash`
  * `multilingual-v2 💎`
  * `music 💎`
  * `openai/gpt-transcribe`
  * `openai/tts-1`
  * `openai/tts-1-hd`
  * `openai/whisper-large-v3`
  * `openai/whisper-large-v3-turbo 💎`
  * `qwen-tts 💎`
  * `qwen-tts-instruct 💎`
  * `qwen/qwen-audio-3.0-tts-flash 💎`
  * `qwen/qwen3-tts-flash 💎`
  * `qwen/qwen3-tts-instruct-flash 💎`
  * `qwen3-tts 💎`
  * `qwen3-tts-flash 💎`
  * `qwen3-tts-instruct 💎`
  * `qwen3-tts-instruct-flash 💎`
  * `scribe 💎`
  * `scribe-v2 💎`
  * `scribe_v2 💎`
  * `sesame-csm 💎`
  * `sesame-csm-1b 💎`
  * `sesame/csm-1b 💎`
  * `sfx 💎`
  * `sharktide/tts-1-hd:azure 💎`
  * `sharktide/tts-1:azure 💎`
  * `sonilo/sonilo-1.1-sfx 💎`
  * `sound-effects 💎`
  * `speech-to-speech 💎`
  * `stability-ai/stable-audio-3 💎`
  * `stability-ai/stable-audio-3-medium 💎`
  * `stability-audio 💎`
  * `stable-audio 💎`
  * `stable-audio-2.5 💎`
  * `stable-audio-3 💎`
  * `stable-audio-3-large 💎`
  * `stable-audio-3-medium 💎`
  * `stable-audio-large 💎`
  * `text-to-dialogue 💎`
  * `text-to-speech 💎`
  * `tts`
  * `tts-1`
  * `tts-1-hd`
  * `tts-flash 💎`
  * `tts-multilingual 💎`
  * `universal-2 💎`
  * `universal-3-5-pro 💎`
  * `universal-3-pro 💎`
  * `universal-3.5-pro 💎`
  * `voice-changer 💎`
  * `voice-isolator 💎`
  * `whisper`
  * `whisper-1`
  * `whisper-large-v3`
  * `x-ai/grok-transcribe 💎`
  * `x-ai/grok-tts 💎`
  * `zyphra/zonos3-mini 💎`
---

## 📸 Screenshots

![🌸🖼️ Pollinations Image Gen](images/Pollinations_Image_Gen_(BYOP).png) 

![🌸🎞️ Pollinations Video Gen](images/Pollinations_Video_Gen_URL_(BYOP).png)

![🌸🤖 Pollinations Text Gen](images/Pollinations_Text_Gen_(BYOP).png) 
 
![🌸🔊 Pollinations Audio Gen](images/Pollinations_Audio_Gen_(BYOP).png)  

---

## ⚙️ Installation

### Method 1: ComfyUI Manager (Recommended)
1. Open the **ComfyUI Manager**.
2. Click **Install Custom Nodes**.
3. Search for `Pollinations BYOP`.
4. Click Install and restart ComfyUI.

### Method 2: Manual Git Clone
1. Navigate to your ComfyUI `custom_nodes` directory in your terminal:
   ```bash
   cd ComfyUI/custom_nodes
   ```
2. Clone this repository:
   ```bash
   git clone https://github.com/ChunkyPanda29/ComfyUI-Pollinations-BYOP.git
   ```
3. Restart ComfyUI.

---

## 🛠️ How to Use

1. Double-click your ComfyUI canvas and search for **`Pollinations`**.
2. Select your desired node (**Image**, **Video**, or **Text**).
3. **prompt:** Enter your creative description.
4. **model:** Select your desired engine from the dropdown list.
5. **api_key (Optional but Recommended):** Paste your Pollinations API key here (See instructions below).
6. Connect the output to a **Save Image**, **Video Combine**, or **Show Text** node.
7. Click **Queue Prompt**!

---

## 🔐 Official BYOP (Bring Your Own Pollen) Integration

This node suite implements the official [Pollinations BYOP specification](https://github.com/pollinations/pollinations/blob/main/BRING_YOUR_OWN_POLLEN.md) with support for:

- ✅ **Device Code Flow** - Browser-free authentication for headless/CLI environments
- ✅ **App Key Attribution** - Track your app's traffic for tier upgrades
- ✅ **User Info Retrieval** - Display username, email, and balance

---

## 🔑 How to get your API Key (BYOP)

Pollinations operates on a unique **"Pollen"** economy. While anonymous generation is free, it is heavily rate-limited. By using your own API key, you unlock your personal daily/weekly free Pollen grants, allowing for faster and more consistent generation.

### Method 1: BYOP Login Node (Recommended)
The easiest way - no copy/pasting keys!

1. Add the **🔐🌸 Pollinations BYOP Login** node to your workflow
2. Toggle **"Click to Login"** → the node will show you a URL and code
3. Go to the URL on any device and enter the code
4. Return to ComfyUI - your key is now saved automatically!

### Method 2: Manual Key Entry
1. Go to **[enter.pollinations.ai](https://enter.pollinations.ai/)**.
2. Sign in using your Discord or Google account.
3. Once logged in, your API key will be visible on your dashboard.
4. Copy the key and paste it into the `api_key` field of the ComfyUI node.
5. *That's it! Your ComfyUI workflow is now fueled by your own Pollen.*

---

## 🔐 API Key Configuration (Set Once)

You no longer need to paste your API Key into every node. You have three ways to set it:

### Method 1: ComfyUI Settings Menu (Easiest)
1. Open ComfyUI.
2. Click the **Settings** (gear icon) in the ComfyUI menu.
3. Scroll down to the **"Pollinations (BYOP)"** section.
4. Paste your API key into the textbox. 
5. The key is now saved locally and will be used automatically by all Pollinations nodes!

### Method 2: Environment Variable
Set an environment variable on your system (useful for cloud servers like RunPod):
`POLLINATIONS_API_KEY=sk_your_key_here`

### Method 3: Node-Level Override
If you want to use a different key for a specific node, just paste it into the `api_key` field on the node itself. This will always take priority over global settings.

---

## ❓ FAQ

**Q: Does this cost money?**  
**A:** No! Pollinations provides free anonymous generations, and every registered user receives a free allowance of "Pollen" every week. You only pay if you decide to use the Paid Models 💎 or scale up massively and buy extra Pollen.

**Q: Why does my generation fail or timeout?**  
**A:** If you are leaving the `api_key` field blank, you are using the anonymous public tier, which can experience high traffic or strict rate limits. **Adding your free API key solves this.**

**Q: Does this download large models to my hard drive?**  
**A:** No. This is a pure API node. Your local installation size will remain exactly the same, making it perfect for budget 8GB VRAM setups.

**Q: Can I chain these nodes together?**  
**A:** Yes! A popular workflow is to use the **Text Gen** node to expand a simple idea into a highly detailed visual prompt, then feed that string directly into the **Image Gen** node, and finally pass that image output into a Video generation node.

---

## 🤝 Contributing
Feel free to submit pull requests or open issues! Devs who contribute to Pollinations integrations can earn "Dev Points" to unlock Seed Status and greater API limits.
```
