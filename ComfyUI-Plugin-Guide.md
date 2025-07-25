# Tater ComfyUI Plugin Guide

All of Tater’s ComfyUI plugins require a working ComfyUI workflow template.  
Once your template is working inside ComfyUI, export it for API use by clicking:
```
Workflow → Export (API)
```
Then upload this exported file into the corresponding plugin settings in Tater.

---

## 📸 ComfyUI Image Plugin
This plugin generates images using your ComfyUI server.

> ✅ **Tested with:**  
> Flux Schnell and Flux Dev templates.

It should work with other templates, but behavior may vary as template designs differ.

---

## 🎥 ComfyUI Image Video Plugin
This plugin animates an image into a looping video using ComfyUI.

> ✅ **Recommended workflow:**  
> **Wan 2.1 Image to Video** — this has proven to be the most reliable and visually consistent in testing.

Other templates may work, but behavior can vary depending on node structure and output method.

---

## 🎞️ ComfyUI Video Plugin
This plugin generates an animated video from a single prompt using two stages:
1. Image generation via `comfyui_image_plugin`
2. Animation via `comfyui_image_video_plugin`

> ⚙️ **Plugin Requirements:**  
> - `comfyui_image_plugin`  
> - `comfyui_image_video_plugin`

These dependencies must be configured with working templates first.  
✅ You may **disable the image and video plugins afterward** — the video plugin will still function as long as their settings remain valid.

---

## 🎵 ComfyUI Audio Ace Plugin
This plugin generates audio tracks using ComfyUI.

> ⚠️ **Note:**  
> This plugin is **hardcoded for ACE Step v1 Text to Song workflow** due to specific node dependencies.  
> No custom template upload is required for this plugin.

---

## 🎬 ComfyUI Music Video Plugin
This powerful plugin generates a full music video using multiple components:
- 🎵 **Audio** from `comfyui_audio_ace`
- 🖼️ **Image generation** from `comfyui_image_plugin`
- 🎞️ **Animation** from `comfyui_image_video_plugin`
- 🔎 **Scene interpretation** from `vision_describer`

> ⚙️ **Plugin Requirements:**  
> - `comfyui_audio_ace`  
> - `comfyui_image_plugin`  
> - `comfyui_image_video_plugin`  
> - `vision_describer`

These must be installed and configured at least once.  
✅ After setup, you can **disable any unused plugins** in the WebUI — the music video plugin will still work by importing them internally.

---

Tater recommends sticking to the tested workflows for the smoothest results — especially **Wan 2.1 I2V** for image-to-video animation.

🥔✨
