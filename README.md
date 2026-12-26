<div align="center">

# RemBG Desktop

**Comprehensive image background removal tool with shadow and editing at scale**

[**Download for Windows**](https://github.com/Remove-Background-ai/free-rembg-desktop/releases/download/v2.0.3/RemBG.Desktop.Setup.2.0.3.exe) · [macOS](#download) · [Linux](#download) · [rembg.com](https://www.rembg.com/en)

<img src="images/hero.webp" alt="RemBG Desktop: whole folders in, studio shots out" width="900">

</div>

## Same photo, new background

<img src="images/results.webp" alt="Six photos, each half original and half with its background removed and replaced by a color" width="900">

## Studio shadows, from any side

Drag the sun around your product and its shadow follows.

<img src="images/shadows.webp" alt="A sneaker, headphones, a handbag, an armchair, a car and a tennis ball, each with a shadow from a different light" width="900">

## What it does

- **Whole folders at once.** Drop in tens of thousands of images. Subfolders keep their structure.
- **Shadows that look real.** For cars only or for everything, with your own light: direction, height, softness, opacity.
- **Edits every image the same way.** Background color, resize, rotation, or just the matte.
- **Shows it first.** Try your settings live on 67 sample products before you start.
- **Careful with your files.** Originals are never overwritten. Stop a batch and resume it without redoing finished images.
- **Your formats.** JPG, PNG, GIF, WebP, BMP, TIFF and SVG in. WebP, PNG, JPEG or BMP out.

## A look inside

**Options, with a live preview**

<img src="images/screen-options.webp" alt="Options: background, shadow, light, size, output format and file names around a live preview" width="900">

| Drop your images | Watch the batch run |
|---|---|
| <img src="images/screen-home.webp" alt="Start screen"> | <img src="images/screen-batch.webp" alt="A batch running, 6 of 10 images done"> |
| **Pick a sample to preview** | **Add your API key** |
| <img src="images/screen-samples.webp" alt="Sample picker with 67 products"> | <img src="images/screen-api-key.webp" alt="API key window"> |

## Get started

1. Install the app from the [downloads](#download) below.
2. Get your free API key at [rembg.com](https://www.rembg.com/en/api-usage) and paste it in behind the lock icon.
3. Drop in a folder, choose your look under **Options**, and press **Batch Remove BG**.

Images are sent to the rembg.com API for processing, so you need an internet connection.

## Download

**Version 2.0.3** · [all releases](https://github.com/Remove-Background-ai/free-rembg-desktop/releases)

| System | File | Size |
|---|---|---|
| Windows | [RemBG.Desktop.Setup.2.0.3.exe](https://github.com/Remove-Background-ai/free-rembg-desktop/releases/download/v2.0.3/RemBG.Desktop.Setup.2.0.3.exe) | 131 MB |
| macOS, Apple silicon | [RemBG.Desktop-2.0.3-arm64.dmg](https://github.com/Remove-Background-ai/free-rembg-desktop/releases/download/v2.0.3/RemBG.Desktop-2.0.3-arm64.dmg) | 137 MB |
| macOS, Intel | [RemBG.Desktop-2.0.3.dmg](https://github.com/Remove-Background-ai/free-rembg-desktop/releases/download/v2.0.3/RemBG.Desktop-2.0.3.dmg) | 145 MB |
| Linux, x86_64 | [RemBG.Desktop-2.0.3.AppImage](https://github.com/Remove-Background-ai/free-rembg-desktop/releases/download/v2.0.3/RemBG.Desktop-2.0.3.AppImage) | 151 MB |
| Linux, ARM64 | [RemBG.Desktop-2.0.3-arm64.AppImage](https://github.com/Remove-Background-ai/free-rembg-desktop/releases/download/v2.0.3/RemBG.Desktop-2.0.3-arm64.AppImage) | 152 MB |

On Linux, make the file executable first: `chmod +x RemBG.Desktop-2.0.3.AppImage`

<details>
<summary><b>SHA-256 checksums</b></summary>

```text
3980d1c743d559d981dc33f31044316b45475a11b69b77bf7a8033fb61178a52  RemBG.Desktop.Setup.2.0.3.exe
2afe7e86fd70872775380125f24a083fa8b58995a9520399101740aa64a4165c  RemBG.Desktop-2.0.3-arm64.dmg
928ea88eb3315e2e02bcb998e5de3f50ecd5dc4fda68602f617e3a5cf91f4149  RemBG.Desktop-2.0.3.dmg
6eaebaf0b25b5a6e7aa27f9936df8aef57c3276d0ad9283a6eff89e4b2753631  RemBG.Desktop-2.0.3.AppImage
c9e907a0519c45f818aa2def1c0c8405cc6c0b487b7639a1f12580fe5fb3d2e7  RemBG.Desktop-2.0.3-arm64.AppImage
```

Compare them with your download:

```powershell
Get-FileHash .\RemBG.Desktop.Setup.2.0.3.exe      # Windows
```

```bash
shasum -a 256 RemBG.Desktop-2.0.3.dmg             # macOS
sha256sum RemBG.Desktop-2.0.3.AppImage            # Linux
```

</details>
