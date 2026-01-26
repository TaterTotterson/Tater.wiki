# Tater ComfyUI Plugin Guide

All of Tater’s ComfyUI plugins require a working ComfyUI workflow template.  
Once your template is working inside ComfyUI, export it for API use by clicking:

**Workflow → Export (API)**

Then upload this exported file into the corresponding plugin settings in Tater.

---

## 📸 ComfyUI Image Plugin

This plugin generates images using your ComfyUI server.

**✅ Tested with:**  
Flux Schnell and Flux Dev templates.

It should work with other templates, but behavior may vary as template designs differ.

---

## 🎥 ComfyUI Image Video Plugin

This plugin animates an image into a looping video using ComfyUI.

**✅ Recommended workflow:**  
**Wan 2.2 Image to Video** — this has proven to be the most reliable and visually consistent in testing.

Other templates may work, but behavior can vary depending on node structure and output method.

---

## 🎞️ ComfyUI Video Plugin

This plugin generates an animated video from a single prompt using two stages:

1. Image generation (via the plugin’s built-in ComfyUI image workflow)
2. Animation (via the plugin’s built-in ComfyUI image-to-video workflow)

**⚙️ Plugin Requirements:**  
None. The plugin is now **self-contained** and no longer depends on other Tater plugins.  
Just make sure the **ComfyUI Image** and **ComfyUI Animate Image** settings contain valid templates.

---

## 🎵 ComfyUI Audio Ace Plugin

This plugin generates audio tracks using ComfyUI.

**⚠️ Note:**  
This plugin is **hardcoded for ACE Step v1 Text to Song workflow** due to specific node dependencies.  
No custom template upload is required for this plugin.

---

## 🎬 ComfyUI Music Video Plugin

This plugin generates a full music video:

- 🎵 Audio (via built-in AceStep workflow)
- 🖼️ Image generation (via built-in ComfyUI image workflow)
- 🎞️ Animation (via built-in ComfyUI image-to-video workflow)
- 🔎 Scene interpretation (via Vision settings)

**⚙️ Plugin Requirements:**  
None. The plugin is now **self-contained** and no longer depends on other Tater plugins.  
Make sure the following **settings are configured**:

- **ComfyUI Audio Ace** (server URL)
- **ComfyUI Image** (workflow template)
- **ComfyUI Animate Image** (workflow template)
- **Vision** (API base + model)

---

**🥔 Tater recommends:**  
Use the **Wan 2.2 I2V** (Image to Video) template for the best animation quality and compatibility with looping video plugins.
