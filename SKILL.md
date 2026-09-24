---
name: ocr
description: "text, ocr, image, extract, screenshot, find, picture, 文字辨識, 圖片文字擷取, OCR 辨識, 找圖片中的文字"
version: 0.2.0
tools: Bash, Read, Write, sandbox_execute
---

# OCR — Image Text Extraction & Location

Extract text from images with high accuracy using Tesseract OCR. Supports text extraction, position detection (bounding boxes), and targeted search for specific strings.

## Agent Delegation

Plain reading of one or a few images: `Read` them directly. Tesseract work (positions, bulk extraction) on one or a few images → `media` agent (Haiku, maxTurns=10); 3+ images → main context via `sandbox_execute` (see Execution routing below).
Main context also handles user interaction and parameter clarification.

```
Main context (parse request, clarify params)
  └─ Task(subagent_type: media, prompt: "[specific operation]...")
```

> **Execution routing**: Single/few images needing Tesseract → delegate to `media` agent. Batch (3+ images) → **main context** uses `sandbox_execute` (Tesseract can be called via `subprocess` within sandbox). For very simple cases or when sandbox is unavailable, fall back to `Bash` with a loop.

## Prerequisites

Check and install dependencies:
```bash
# Check tesseract
which tesseract || brew install tesseract

# Check Python packages (Note: prefer `uv pip install` if using uv-managed Python)
~/.local/bin/python3 -c "from PIL import Image; import pytesseract" 2>/dev/null || \
  pip3 install Pillow pytesseract --break-system-packages

# For Chinese/Japanese/Korean support
brew install tesseract-lang
```

## Core Workflow

> **Sandbox acceleration**: Batch OCR operations run efficiently in `sandbox_execute` — Tesseract can be called via `subprocess` within sandbox. For 3+ images, sandbox batches all OCR calls in a single execution.

### Quick Text Extraction
To read the text in one or a few images, view them directly with `Read` — no OCR pass needed.
Use pytesseract when text must be extracted in bulk across many images, or when you need positions (next section):
```python
import pytesseract
from PIL import Image
text = pytesseract.image_to_string(Image.open('image.png'))
```

### Text Search with Bounding Boxes
For "find where X appears" requests — the primary use case:

1. Load image
2. Run `image_to_data()` for word-level bounding boxes
3. Filter results by target keyword
4. Return matches with coordinates and confidence

### Multi-Pass OCR Strategy (for complex images)
When single-pass OCR misses text (dark backgrounds, complex layouts):

**Pass 1: Standard OCR**
- Run on original image with default PSM 3

**Pass 2: Inverted OCR**
- Convert to RGB, invert colors (`ImageOps.invert`)
- Critical for dark terminal/IDE backgrounds

**Pass 3: Crop-and-OCR**
- Divide image into logical regions (quadrants, panels)
- OCR each crop separately — eliminates layout confusion
- Convert crop coordinates back to original image space

**Pass 4: Sparse Text (PSM 11)**
- For scattered text, UI elements, non-standard layouts

Deduplicate results across passes by coordinate proximity.

## PSM Mode Selection

| Content | PSM | Rationale |
|---------|-----|-----------|
| Full document/page | 3 (default) | Auto segmentation |
| Code block / terminal | 6 | Uniform text block |
| Single line (prompt, header) | 7 | Single line mode |
| Scattered UI text | 11 | Sparse text finder |
| Table / columnar data | 4 | Variable-size columns |

## Dark Background Optimization

Essential for terminal screenshots, IDE screenshots, dark-theme UIs:
```python
from PIL import ImageOps
img_rgb = img.convert('RGB')
img_inverted = ImageOps.invert(img_rgb)
```
Always run BOTH normal and inverted passes, merge results.

## Verification

After finding matches, verify by:
1. Run OCR on the processed/mosaicked image
2. Confirm target text is no longer detected
3. Report pass/fail

## Sandbox Optimization

Batch operations benefit from `sandbox_execute`:

- **Batch OCR execution**: Run Tesseract via `subprocess` inside sandbox to process 3+ images in a single call — saves context tokens and eliminates per-image tool calls
- **Result aggregation**: write per-image text to `~/workshop/outputs/ocr/` (`mkdir -p` first) and aggregate it in the same sandbox call

Principle: **Deterministic batch work → sandbox; reasoning/presentation → LLM.**

## Additional Resources

### Reference Files
- **`references/tesseract-guide.md`** — PSM modes, preprocessing, language support, confidence filtering
