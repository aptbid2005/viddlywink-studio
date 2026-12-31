# Viddlywink Studio

**Capture. Edit. Share.** A free Windows app that turns 360 or regular video into 3D scenes (Gaussian splats), and joins and edits videos.

![The Home page of Viddlywink Studio](home.png)

## [Download for Windows](https://github.com/aptbid2005/viddlywink-studio/releases/download/v0.18.0/ViddlywinkStudio-Setup-0.18.0.exe)

Version 0.18.0, 229 MB. **This is an early test version.** It has only been used on one PC so far, so expect some rough edges. Keep your own copies of videos that matter to you.

> **Windows will warn you about this app.** That is because it is not signed: a signing certificate costs money, and this is a free test version. To install it, click **More info**, then **Run anyway**. Your browser may also ask whether to keep the download. Only download it from this page.

## What it does

- **Make a splat:** walk around something with your camera, and get a 3D scene you can look around in.
- **Fly-through videos:** move a camera through your splat and save the result as a video.
- **Edit videos:** trim, change the light and speed, add fades and background music, and blur something. Works with 360 and regular video.
- **Join videos:** put several videos together into one.
- **View in VR:** look at your splat in a headset.
- **Share:** save splats for other programs, and make a thumbnail and chapters for YouTube.

Your videos are worked on by your own PC. The app does not upload them.

## What you need

- 64-bit Windows. It has been used on Windows 11.
- A good graphics card for making splats. It has only been tried on an NVIDIA RTX 5080 with 16 GB. Others may be slower or may not work, and it helps to hear about either.
- About 1 GB of free space for the app, and a lot more for your videos and splats.
- Internet during setup. If they are missing, it downloads Python (15 MB) and the packages it needs (about 90 MB).

## Install

1. Download the installer with the link above, and open it.
2. When Windows says **Windows protected your PC**, click **More info**, then **Run anyway**. It says this because the app is not signed.
3. Follow the steps, then open **Viddlywink Studio**.
4. Start with **How To**, which shows how to film for a good splat.

To check that your download is complete, run this in PowerShell from the folder it is in:

```powershell
(Get-FileHash .\ViddlywinkStudio-Setup-0.18.0.exe).Hash
```

It should say `04DF71877941E7CA2D184324A549F8068435F54B43CEAAC1C8940546D573031D`.

## Something went wrong?

[Tell us about it](https://github.com/aptbid2005/viddlywink-studio/issues/new/choose). Reports are public, so leave out anything private.

## Credits

Viddlywink Studio uses the work of others, including [Brush](https://github.com/ArthurBrussee/brush), [COLMAP](https://colmap.github.io/), [Spark](https://sparkjs.dev/) and [FFmpeg](https://ffmpeg.org/). The full list and the license texts are in the app, under **Licenses**.
