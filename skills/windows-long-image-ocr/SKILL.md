---
name: windows-long-image-ocr
description: >-
  Read ultra-tall scrolling screenshots (such as WeChat article captures,
  mobile tutorials, or long chat logs) accurately on Windows without image
  compression blur or Pillow/PIL dependencies. Use whenever a user uploads a
  heavily compressed vertical long screenshot that cannot be read clearly, or
  provides a local Windows path (e.g. under xwechat_files) to a tall image.
---

# Windows Long-Image Slicing & OCR Reader

Reliably extract complete, lossless text from extreme-aspect-ratio scrolling screenshots (e.g., `792 × 12928`) on Windows without guessing blurred characters.

## Core Rules

1. **Never Guess Blurred Long Screenshots:** If an uploaded vertical screenshot is compressed into unreadable text, explicitly tell the user it is too compressed to read reliably and ask for either (a) the local Windows file path, (b) the source URL / copied text, or (c) 4–6 normal-aspect-ratio screenshots.
2. **Use Built-In Windows `System.Drawing` First:** Do not assume Python `PIL` (`Pillow`) is installed. Slice directly with PowerShell `System.Drawing` (zero third-party dependencies).
3. **Always Overlap & Clean Up:** Slice into chunks of roughly `1800px` height (or `max(1800, width * 2)`) with a `120px` vertical overlap so text lines sitting on slice boundaries are never cut in half. Delete the temporary slice directory immediately after reading all slices.

---

## Standard Workflow (When Local Path Is Provided)

### Step 1: Slice the Original Image Locally via PowerShell

Run a single PowerShell command to verify the file exists, inspect dimensions, and write ordered JPEG slices into `scratch\longimg_slices`:

```powershell
Add-Type -AssemblyName System.Drawing
$src = '<LOCAL_IMAGE_PATH>'
if (-not (Test-Path $src)) { Write-Output 'NOT_FOUND'; exit 1 }
$img = [System.Drawing.Image]::FromFile($src)
$w = $img.Width
$h = $img.Height
Write-Output "SIZE: $w x $h"
$outDir = Join-Path (Get-Location) 'scratch\longimg_slices'
New-Item -ItemType Directory -Force -Path $outDir | Out-Null
Get-ChildItem $outDir -File | Remove-Item -Force
$chunkH = [Math]::Max(1800, [int]($w * 2))
$overlap = 120
$y = 0
$idx = 1
while ($y -lt $h) {
  $ch = [Math]::Min($chunkH, $h - $y)
  $bmp = New-Object System.Drawing.Bitmap($w, $ch)
  $g = [System.Drawing.Graphics]::FromImage($bmp)
  $rectSrc = New-Object System.Drawing.Rectangle(0, $y, $w, $ch)
  $rectDst = New-Object System.Drawing.Rectangle(0, 0, $w, $ch)
  $g.DrawImage($img, $rectDst, $rectSrc, [System.Drawing.GraphicsUnit]::Pixel)
  $g.Dispose()
  $outFile = Join-Path $outDir ('slice_{0:D2}.jpg' -f $idx)
  $bmp.Save($outFile, [System.Drawing.Imaging.ImageFormat]::Jpeg)
  $bmp.Dispose()
  Write-Output ("SLICE {0:D2}: y={1}..{2} ({3}x{4})" -f $idx, $y, ($y+$ch), $w, $ch)
  if ($y + $ch -ge $h) { break }
  $y = $y + $ch - $overlap
  $idx++
}
$img.Dispose()
```

### Step 2: Read All Slices in Order (Parallel Batched OCR)

- Call `files_read_image` on `scratch/longimg_slices/slice_01.jpg` ... `slice_NN.jpg` with `ocr=true` and matching `ocr_lang` (`zh-Hans-CN` for Chinese articles/WeChat screenshots, `en-US` for English).
- Batch calls concurrently (4–8 at a time) to minimize latency.
- Reconstruct the content sequentially by deduplicating the `120px` overlap between adjacent slices and correcting minor OCR typos using surrounding context (never invent missing numbers or URLs).

### Step 3: Clean Up Temporary Slices

- Delete `scratch/longimg_slices` (`files_delete(path="scratch/longimg_slices", recursive=true)`) immediately after extraction completes so the workspace stays clean.

## Gotchas

- **Dark-mode screenshots with low-contrast code blocks:** OCR may garble punctuation inside dark quote boxes; cross-check embedded images alongside `ocr_text` for exact prompts, URLs, or metrics.
- **Paths inside `xwechat_files/.../RWTemp`:** Temporary WeChat cache images may be cleaned up later by WeChat; finish reading and summarizing in the current session rather than assuming the path will persist across days.
