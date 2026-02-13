# Tesseract OCR Reference Guide

Comprehensive guide for pytesseract with focus on terminal screenshots and complex layouts.

## PSM (Page Segmentation Mode) Reference

All available PSM modes with use cases:

| PSM | Mode | Best For | Avoid For |
|-----|------|----------|-----------|
| 0 | Orientation and script detection only | Auto-detect rotation | Text extraction |
| 1 | Auto page segmentation with OSD | Full pages with orientation issues | Simple screenshots |
| 2 | Auto page segmentation, no OSD/OCR | Not commonly used | Most cases |
| 3 | Fully automatic (default) | Documents, mixed content | Uniform blocks |
| 4 | Single column of text | Dense text blocks | Multi-column layouts |
| 5 | Single vertical block | Vertical text (Asian languages) | Horizontal text |
| 6 | Uniform text block | Terminal output, code blocks | Scattered UI text |
| 7 | Single text line | Command prompts, headers, titles | Multi-line text |
| 8 | Single word | Logo detection, single-word fields | Sentences |
| 9 | Single word in a circle | Round badges, circular text | Standard text |
| 10 | Single character | Character-by-character analysis | Normal reading |
| 11 | Sparse text | UI elements, scattered text, buttons | Dense paragraphs |
| 12 | Sparse text with OSD | Rotated UI elements | Standard layouts |
| 13 | Raw line (bypasses Tesseract) | Special preprocessing | Normal OCR |

## Preprocessing Pipeline

### 1. Grayscale Conversion
```python
from PIL import Image
img = Image.open('image.png').convert('L')
```
When to use: Colored backgrounds, reduce processing complexity

### 2. Color Inversion
```python
from PIL import ImageOps
img_rgb = img.convert('RGB')
img_inverted = ImageOps.invert(img_rgb)
```
Critical for: Dark terminal themes, IDE screenshots, dark mode UIs

### 3. Thresholding
```python
img = img.point(lambda x: 0 if x < 128 else 255)
```
When to use: Low contrast, faded text, poor image quality

### 4. Scaling
```python
width, height = img.size
img = img.resize((width * 2, height * 2), Image.LANCZOS)
```
When to use: Small text (< 12px), low-resolution screenshots

## Output Formats Comparison

### image_to_string()
- **Returns**: Plain text string
- **Use for**: Quick extraction, simple text reading
- **Drawback**: No position info, no confidence scores

### image_to_data()
- **Returns**: Dictionary with word-level details
- **Fields**: left, top, width, height, conf (confidence), text
- **Use for**: Position-aware extraction, confidence filtering
- **Example**:
```python
data = pytesseract.image_to_data(img, output_type='dict')
for i, word in enumerate(data['text']):
    if word.strip() and data['conf'][i] > 50:
        x, y = data['left'][i], data['top'][i]
        w, h = data['width'][i], data['height'][i]
```

### image_to_boxes()
- **Returns**: Character-level bounding boxes
- **Format**: char x1 y1 x2 y2 page
- **Use for**: Fine-grained analysis, character-level verification
- **Note**: Coordinates are from bottom-left (needs flipping)

## Confidence Score Interpretation

| Range | Quality | Action |
|-------|---------|--------|
| 90-100 | Excellent | Accept directly |
| 70-89 | Good | Accept with minor review |
| 50-69 | Moderate | Verify against context |
| 30-49 | Poor | Manual verification required |
| < 30 | Very poor | Likely incorrect, ignore or flag |

Filter low-confidence results:
```python
words = [data['text'][i] for i, conf in enumerate(data['conf']) if conf > 50]
```

## Language Support

### Install Additional Languages
```bash
# View available languages
brew search tesseract-lang

# Common languages
brew install tesseract-lang  # All languages

# Individual languages
tesseract --list-langs  # Check installed languages
```

### Using Languages in Code
```python
# Single language
text = pytesseract.image_to_string(img, lang='eng')

# Multiple languages
text = pytesseract.image_to_string(img, lang='eng+chi_tra')
```

Common language codes:
- `eng` — English
- `chi_tra` — Traditional Chinese
- `chi_sim` — Simplified Chinese
- `jpn` — Japanese
- `kor` — Korean
- `fra` — French
- `deu` — German
- `spa` — Spanish

## Terminal Screenshot Pitfalls & Solutions

### Problem 1: Dark Background
**Symptom**: Text not detected or garbled
**Solution**: Invert colors before OCR
```python
img_inverted = ImageOps.invert(img.convert('RGB'))
text = pytesseract.image_to_string(img_inverted)
```

### Problem 2: Colored Syntax Highlighting
**Symptom**: Partial text extraction, missing colored text
**Solution**: Convert to grayscale first
```python
img_gray = img.convert('L')
```

### Problem 3: Small Font Size
**Symptom**: Low confidence, character errors
**Solution**: Upscale image 2-3x before OCR
```python
img = img.resize((width * 2, height * 2), Image.LANCZOS)
```

### Problem 4: Complex Layout
**Symptom**: Text order scrambled, lines mixed
**Solution**: Crop into regions, OCR separately
```python
# Crop regions
top_half = img.crop((0, 0, width, height // 2))
bottom_half = img.crop((0, height // 2, width, height))
```

## Complete Terminal Screenshot OCR Pipeline

```python
import pytesseract
from PIL import Image, ImageOps

def ocr_terminal_screenshot(image_path, target_text=None):
    """
    Multi-pass OCR optimized for terminal screenshots.
    Returns all matches with positions if target_text provided.
    """
    img = Image.open(image_path)
    width, height = img.size
    all_matches = []

    # Pass 1: Normal OCR
    data = pytesseract.image_to_data(img, config='--psm 6', output_type='dict')
    all_matches.extend(extract_matches(data, target_text))

    # Pass 2: Inverted OCR (critical for dark backgrounds)
    img_inverted = ImageOps.invert(img.convert('RGB'))
    data_inv = pytesseract.image_to_data(img_inverted, config='--psm 6', output_type='dict')
    all_matches.extend(extract_matches(data_inv, target_text))

    # Pass 3: Crop-and-OCR (for complex layouts)
    regions = [
        img.crop((0, 0, width // 2, height // 2)),  # Top-left
        img.crop((width // 2, 0, width, height // 2)),  # Top-right
        img.crop((0, height // 2, width // 2, height)),  # Bottom-left
        img.crop((width // 2, height // 2, width, height))  # Bottom-right
    ]
    offsets = [(0, 0), (width // 2, 0), (0, height // 2), (width // 2, height // 2)]

    for region, (offset_x, offset_y) in zip(regions, offsets):
        data_crop = pytesseract.image_to_data(region, config='--psm 6', output_type='dict')
        matches = extract_matches(data_crop, target_text, offset_x, offset_y)
        all_matches.extend(matches)

    # Deduplicate by proximity (within 10px)
    return deduplicate_matches(all_matches)

def extract_matches(data, target, offset_x=0, offset_y=0):
    matches = []
    for i, word in enumerate(data['text']):
        if target and target.lower() in word.lower() and data['conf'][i] > 50:
            matches.append({
                'text': word,
                'x': data['left'][i] + offset_x,
                'y': data['top'][i] + offset_y,
                'w': data['width'][i],
                'h': data['height'][i],
                'confidence': data['conf'][i]
            })
    return matches

def deduplicate_matches(matches):
    """Remove duplicate detections within 10px proximity"""
    unique = []
    for m in matches:
        if not any(abs(m['x'] - u['x']) < 10 and abs(m['y'] - u['y']) < 10 for u in unique):
            unique.append(m)
    return unique
```

## Custom Configuration Options

```python
# Combine PSM with other options
config = '--psm 6 --oem 3'
# OEM (OCR Engine Mode):
# 0 = Legacy only
# 1 = Neural nets LSTM only
# 2 = Legacy + LSTM
# 3 = Default (based on what's available)

# Whitelist characters
config = '-c tessedit_char_whitelist=0123456789abcdef'

# Blacklist characters
config = '-c tessedit_char_blacklist=|'
```
