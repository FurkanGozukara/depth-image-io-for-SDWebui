<!-- SECOURSES:START -->
<div align="center">

# Depth Image I/O for Stable Diffusion WebUI: Your Own Depth Maps

**An Automatic1111 extension that feeds your own depth image to the Stable Diffusion depth2img model. The SECourses tutorial uses it to make 3D text art without Photoshop.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=TBq1bhY8BOc"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **SECourses keeps this copy for its Patreon members.** Our own 1-click installers, apps and updates are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [AnonymousCervine/depth-image-io-for-SDWebui](https://github.com/AnonymousCervine/depth-image-io-for-SDWebui)

Depth Image I/O by AnonymousCervine lets you load a custom depth map for the Stable Diffusion 2 depth model in Automatic1111. The map can come from a 3D program, from another photo or from a simple picture that you draw.

SECourses added the tutorial link to this copy. In the video, white text on a black background becomes the depth map, and Stable Diffusion turns it into cinematic 3D lettering. It also explains the main rule: the template must be one eighth of the target size, for example 64 x 64 for a 512 x 512 image.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=TBq1bhY8BOc"><img src="https://img.youtube.com/vi/TBq1bhY8BOc/maxresdefault.jpg" width="100%" alt="Make Epic 3D Text With Free AI, No Photoshop or Design Skills: Stable Diffusion Depth (2023)"></a><br><a href="https://www.youtube.com/watch?v=TBq1bhY8BOc"><b>Make Epic 3D Text With Free AI, No Photoshop or Design Skills: Stable Diffusion Depth (2023)</b></a><br><a href="https://furkangozukara.com/videos/how-to-generate-stunning-epic-text-by-stable-diffusion-ai-no/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=C_mJI4U23nQ"><img src="https://img.youtube.com/vi/C_mJI4U23nQ/maxresdefault.jpg" width="100%" alt="Make Epic 3D Text Art From Plain Text With Stable Diffusion ControlNet (Free, 2023)"></a><br><a href="https://www.youtube.com/watch?v=C_mJI4U23nQ"><b>Make Epic 3D Text Art From Plain Text With Stable Diffusion ControlNet (Free, 2023)</b></a><br><a href="https://furkangozukara.com/videos/generate-text-arts-fantastic-logos-by-using-controlnet-stable/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.
- [Stable Diffusion Tutorials, Automatic1111 Web UI & Google Colab Guides, DreamBooth, Textual Inversion / Embedding, LoRA, AI Upscaling, Video to Anime](https://furkangozukara.com/playlists/stable-diffusion-tutorials-automatic1111-web-ui-google-colab-guides/): Stable Diffusion Tutorials - Automatic1111 and Google Colab Guides - DreamBooth Training - Textual Inversion - Text Embedding - LoRA Training - AI Upscaling -.

## 🧩 Related SECourses apps and posts

- **[Automatic1111 SD Web UI 1-Click Installer: SDXL, ControlNet, xFormers](https://www.patreon.com/posts/86307255)**: Automatic1111 SD Web UI 1-click installer V13 for Windows, RunPod and Massed Compute with ADetailer, ControlNet, Deforum and xFormers, tested on an RTX 5090. ([guide](https://furkangozukara.com/apps/automatic1111-sd-web-ui-1-click-installer-sdxl-controlnet-xformers/))
- **[Stable Diffusion WebUI Forge NEO: 1-Click Installer for Windows & Cloud](https://www.patreon.com/posts/138694680)**: Forge NEO is the up-to-date, maintained Forge Web UI; the installer sets it up with Torch 2.13.0, CUDA 13 and precompiled xFormers and Flash Attention. ([guide](https://furkangozukara.com/apps/stable-diffusion-webui-forge-neo-1-click-installer-for-windows-cloud/))

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# Depth Image I/O for stable-diffusion-webui
An extension to allow managing custom depth inputs to Stable Diffusion depth2img models for the stable-diffusion-webui repo.

For instance an artist may wish to use depth data rendered from a model made in a 3D rendering suite (Blender, Maya, etc.) and have Stable Diffusion "render" the scene, or one may wish to take the MiDaS-estimated depth (that the vanilla depth2img pipeline uses) of one image and combine it with the colour-information from another.

Here are some examples taking depth data from an old 3D model of mine:

![An image showing different txt2img and depth2img outputs](./examples/example1_0.jpg)

This code is somewhat fragile at present because the manner in which stable-diffusion-webui handles depth2img models is not currently exposed usefully; accordingly for now this extension monkeypatches some behaviour (although in a manner which should be totally-harmless when the extension's script is not active).

**Aside:** An 8-bit-depth greyscale image might seem like a potentially-insfuccient data format for linear depth data, but for reasons it seems to suffice here in practice. I say this because of the following:

Firstly, the model is used to estimated depth fields from MiDaS which tend to put most of their variation of values within a relatively small range that makes visual-but-not-physical sense, and/or be somewhat compositionally aware of what's "background" and often more-or-less ignore it, for instance:

![man looking out over a city from a room](./examples/example0_0.jpg) ![MiDaS depth estimation of the former image](./examples/example0_1.jpg)

Note that MiDaS **A)** decides the skyscrapers are small blocks just outside his window, and **B)** seemingly hand-waves all the furniture at the back of the room as 'unimportant'. This is the sort of data the Stable Diffusion 2.0 depth2img model was trained to reproduce images from.

Accordingly, one will find that attempting to give realistic linear depth values for the skyscrapers would produce bad results (de-facto, obliterating the model's sense of everything in the room as it is compressed to a relatively tiny range), and one should expect Stable Diffusion to "fill in"/"hallucinate" objects on vague background-ish swathes of depth like the back room wall here.

Additionaly, for the model this is designed for, the depth is downsampled to 1/8th the target dimensions (so 64x64 for 512x512) and normalized to a [-1.0, 1.0] range, and the model does not seem particularly sensitive to very fine differences in the depth values; the lack of precision from having only 255 possible depth values doesn't seem to have much any effect in a handful of casual tests (I had tried to support floating-point depth values in an OpenEXR format at first; it doesn't seem worth it).

(A strange upshot of all this is that it seems that whether a depth image "looks" correct at a glance can seemingly matter much more than whether it "is" physically correct! I've even thrown the linearity of the depth out the window in some few of my tests (e.g. used logarithmic depth) and it never seemed to hurt much so long as it looked "sort of like what MiDaS outputs" to my eyeballs.)

# Tutorial For How To Generate Epic Text By Using Depth Image I/O Extension
[How To Generate Stunning Epic Text By Stable Diffusion AI - No Photoshop - For Free - Depth-To-Image](https://www.youtube.com/watch?v=TBq1bhY8BOc)
[![image](https://user-images.githubusercontent.com/19240467/216416220-4de7bdd9-ed2f-4bae-ae6b-1f3d48b034a0.png)](https://www.youtube.com/watch?v=TBq1bhY8BOc)



