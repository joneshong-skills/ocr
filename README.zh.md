[English](README.md) | [繁體中文](README.zh.md)

# ocr

使用 Tesseract OCR 從圖像中提取文字，精確度高，支援文字提取、位置偵測（邊界框）和目標字串搜尋。

## 快速開始

```bash
# 檢查並安裝依賴
which tesseract || brew install tesseract
~/.local/bin/python3 -c "from PIL import Image; import pytesseract" 2>/dev/null ||   pip3 install Pillow pytesseract --break-system-packages

# CJK（中文/日文/韓文）支援
brew install tesseract-lang
```

## 核心工作流程

### 快速文字提取

```python
import pytesseract
from PIL import Image
text = pytesseract.image_to_string(Image.open('image.png'))
```

### 帶邊界框的文字搜尋

找到文字出現的位置（主要使用案例）：
1. 載入圖像
2. 執行 `image_to_data()` 獲取詞級邊界框
3. 按目標關鍵字過濾
4. 返回帶座標和置信度的匹配

### 多通道 OCR（複雜圖像）

適用於深色背景、複雜佈局、終端機/IDE 截圖：

**通道 1：標準 OCR** — 預設 PSM 3
**通道 2：反轉 OCR** — 反轉顏色處理深色背景
**通道 3：裁剪 OCR** — 分割成區域，分別進行 OCR
**通道 4：稀疏文字（PSM 11）** — 散落的 UI 元素

## PSM 模式選擇

| 內容 | PSM | 使用時機 |
|---------|-----|------------|
| 完整頁面/文件 | 3（預設） | 自動分割 |
| 程式碼區塊/終端機 | 6 | 統一文字區塊 |
| 單行 | 7 | 提示、標題 |
| 散落 UI 文字 | 11 | 稀疏查找 |
| 表格/欄位 | 4 | 可變欄位 |

## 整合

- 與 **image-edit** 配合用於隱私保護工作流程
- 與 **team-tasks** 配對，用於平行批次處理
- 與 **meeting-insights** 配合用於轉錄分析

## 授權

作為 Skills Collection 的一部分包含在 Claude Code 中。
