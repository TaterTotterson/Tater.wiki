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

> ✅ **Tested with:**  
> Wan 2.1 Image to Video workflow.

Other templates may work but are not guaranteed due to differences in node structures.

---

## 🎵 ComfyUI Audio Ace Plugin
This plugin generates audio tracks using ComfyUI.

> ⚠️ **Note:**  
> This plugin is **hardcoded for ACE Step v1 Text to Song workflow** due to specific node dependencies.  
> No custom template upload is required for this plugin.
