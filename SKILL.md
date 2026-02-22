---
name: ocr
description: >-
  This skill should be used when the user asks to "extract text from image",
  "OCR this screenshot", "find text in picture", "read text from image",
  "locate text position", "文字辨識", "圖片文字擷取", "OCR 辨識",
  "找圖片中的文字", mentions OCR or text extraction from images,
  or discusses finding/locating specific text within screenshots or photos.
version: 0.2.0
tools: Bash, Read, Write, sandbox_execute
---

# OCR — Image Text Extraction & Location

Extract text from images with high accuracy using Tesseract OCR. Supports text extraction, position detection (bounding boxes), and targeted search for specific strings.

## Agent Delegation

All image OCR processing delegates to the `media` agent (Haiku, maxTurns=10).
Main context handles user interaction and parameter clarification only.

```
Main context (parse request, clarify params)
  └─ Task(subagent_type: media, prompt: "[specific operation]...")
```

> **Execution routing**: Single/few images → delegate to `media` agent. Batch (3+ images) → **main context** uses `Bash` with a loop (Tesseract requires shell execution, sandbox blocks subprocess). `sandbox_execute` can only assist with file inventory and result aggregation of already-extracted text.

## Prerequisites

Check and install dependencies:
```bash
# Check tesseract
which tesseract || brew install tesseract

# Check Python packages (Note: prefer `uv pip install` if using uv-managed Python)
python3 -c "from PIL import Image; import pytesseract" 2>/dev/null || \
  pip3 install Pillow pytesseract --break-system-packages

# For Chinese/Japanese/Korean support
brew install tesseract-lang
```

## Core Workflow

> **Sandbox limitation**: Tesseract OCR requires shell execution (subprocess), which sandbox blocks. For batch OCR, use `Bash` with a loop. Sandbox can only assist with post-OCR tasks: reading already-extracted text files from `~/Claude/` and aggregating results.

### Quick Text Extraction
For simple "read all text" requests:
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

## Parallel Processing with /team-tasks

For batch OCR of multiple images or large images with many regions:
```
/team-tasks
Mode: DAG
- Agent 1: OCR top half of image
- Agent 2: OCR bottom half of image
- Agent 3: Merge results and deduplicate
```

## Sandbox Optimization

Batch operations benefit from `sandbox_execute`:

- **Batch result aggregation**: After running Tesseract via Bash, use sandbox to read and aggregate text results from `~/Claude/` — NOT for running Tesseract itself (subprocess blocked)
- Saves context tokens when handling 3+ images simultaneously

Principle: **Deterministic batch work → sandbox; reasoning/presentation → LLM.**

## Continuous Improvement

This skill evolves with each use. After every invocation:

1. **Reflect** — Identify what worked, what caused friction, and any unexpected issues
2. **Record** — Append a concise lesson to `lessons.md` in this skill's directory
3. **Refine** — When a pattern recurs (2+ times), update SKILL.md directly

### lessons.md Entry Format

```
### YYYY-MM-DD — Brief title
- **Friction**: What went wrong or was suboptimal
- **Fix**: How it was resolved
- **Rule**: Generalizable takeaway for future invocations
```

Accumulated lessons signal when to run `/skill-optimizer` for a deeper structural review.

## Additional Resources

### Reference Files
- **`references/tesseract-guide.md`** — PSM modes, preprocessing, language support, confidence filtering
