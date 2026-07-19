# OCR — Image Text Extraction & Location

Extract text from images with high accuracy using Tesseract OCR. Supports text extraction, position detection (bounding boxes), and targeted search for specific strings.

## Quick Start

```bash
# Check and install dependencies
which tesseract || brew install tesseract
~/.local/bin/python3 -c "from PIL import Image; import pytesseract" 2>/dev/null || \
  pip3 install Pillow pytesseract --break-system-packages

# For CJK (Chinese/Japanese/Korean) support
brew install tesseract-lang
```

## Core Workflows

### Quick Text Extraction

```python
import pytesseract
from PIL import Image
text = pytesseract.image_to_string(Image.open('image.png'))
```

### Text Search with Bounding Boxes

Find where text appears (primary use case):
1. Load image
2. Run `image_to_data()` for word-level bounding boxes
3. Filter by target keyword
4. Return matches with coordinates and confidence

### Multi-Pass OCR (Complex Images)

For dark backgrounds, complex layouts, terminal/IDE screenshots:

**Pass 1: Standard OCR** — Default PSM 3
**Pass 2: Inverted OCR** — Invert colors for dark backgrounds
**Pass 3: Crop-and-OCR** — Divide into regions, OCR separately
**Pass 4: Sparse Text (PSM 11)** — Scattered UI elements

Deduplicate results by coordinate proximity.

## PSM Mode Selection

| Content | PSM | When to Use |
|---------|-----|------------|
| Full page/document | 3 (default) | Auto segmentation |
| Code block/terminal | 6 | Uniform text block |
| Single line | 7 | Prompt, header |
| Scattered UI text | 11 | Sparse finder |
| Table/columnar | 4 | Variable columns |

## Dark Background Optimization

Essential for terminal screenshots, IDE screenshots, dark-theme UIs:

```python
from PIL import ImageOps
img_rgb = img.convert('RGB')
img_inverted = ImageOps.invert(img_rgb)
# Run OCR on BOTH normal and inverted
```

## Resampling Filters

| Filter | Speed | Quality | Use Case |
|--------|-------|---------|----------|
| NEAREST | Fastest | Blocky | Mosaic, pixel art |
| BILINEAR | Fast | OK | Quick thumbnails |
| BICUBIC | Medium | Good | General resize |
| LANCZOS | Slow | Best | Final output, photos |

## Verification

After finding matches:
1. Run OCR on processed image
2. Confirm target text is no longer detected
3. Report pass/fail

## RGBA Color Space Handling

Avoid black backgrounds:

```python
if img.mode == 'RGBA':
    rgb = Image.new('RGB', img.size, (255, 255, 255))
    rgb.paste(img, mask=img.split()[3])
    img = rgb
```

## Batch Processing

For multiple images or large regions, use `/team-tasks`:

```
Mode: DAG
- Agent 1: OCR top half
- Agent 2: OCR bottom half
- Agent 3: Merge and deduplicate
```

## Use Cases

- Extract text from screenshots
- Locate specific text positions (bounding boxes)
- Find text in photos or scanned documents
- CJK (Chinese/Japanese/Korean) text recognition
- Verify privacy protection after mosaicking
- Batch process multiple images in parallel

## Integration

- Works with **image-edit** for privacy protection workflows
- Pairs with **team-tasks** for parallel batch processing
- Use with **meeting-insights** for transcript analysis

## License

Included in Claude Code as part of the Skills Collection.
