---
name: agent-photo-text-reading
description: "Read fine print off big phone photos by tiling crops."
version: 1.0.0
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [vision, photo, ocr, labels, nameplate, crops, pil]
    category: tools
---

# Agent Photo Text Reading

When a user sends a photo of a nameplate, type label, serial number, or dense printed text and the vision tool's view is too blurry to read it, tile the original into crops instead of asking the user to re-shoot or crop.

## When to use this skill

- User sends a photo and asks "can you read the labels / what model is this?"
- Your vision tool returns an image that was downscaled (the note "Image downscaled from WxH to ..." tells you the factor)
- Text in the full photo is legible on the user's screen but mush in your view
- Anything with small printed labels: device nameplates, electrical cabinets, circuit breakers, PCB silkscreens, medicine boxes, invoices

## The rule

**Never ask the user to crop, zoom, or re-photograph, and never "improve" the photo.** The original resolution is on disk; tile it yourself.

## Workflow

1. Find the original file. On messaging surfaces it sits untouched in the attachments cache (e.g. `~/.hermes/cache/documents/native-inputs/<hash>/img_*`). Do not work from a resized copy.
2. Read the image once at overview scale with the vision tool to locate the text bands (rows, columns, label strips).
3. Crop with PIL into tiles of roughly 1500-3000 px on the long side, one tile per row or per half-row. Vision tools typically cap around 1500 px / 1-1.5 MP after their own downscale; a crop that is already near that size survives at full detail.
4. Use overlapping tiles (e.g. x 0.00-0.55 and 0.45-1.00) so no device or word is cut in half.
5. Save tiles to the scratch dir and call the vision tool per tile with a targeted question ("read the type designation, rated current, characteristic").
6. If one label is still unclear, crop tighter around that single label only - a label strip 600 px tall reads perfectly.

```python
from PIL import Image
im = Image.open(path); W, H = im.size
y0, y1 = int(0.215 * H), int(0.325 * H)          # label band found in the overview
for j in range(3):
    xa, xb = max(0, j/3 - 0.03), min(1, (j+1)/3 + 0.03)
    im.crop((int(xa*W), y0, int(xb*W), y1)).save(f"{out}/row_{j+1}.png")
```

## Why it works

A 6120×8160 phone photo gets downscaled ~8x by a vision tool (to ~765×1020) - every label becomes 3 px tall. A 2200×900 crop is downscaled only ~2x and stays readable. Tiling is cheap (seconds per tile) compared to the cost of a wrong reading.

## Do not

- Do not install OCR stacks (tesseract, paddleocr, easyocr) for one-off reading - dependency installs take minutes and often fail on missing system libs. Vision on crops is faster and handles layout.
- Do not load the full photo repeatedly - every call re-sends the image and bloats the context.
