# Feature Specification: Automated Document & Check Page Rotation (OSD)

**Status:** Backlog / Planned Feature  
**Target Module:** `qb_automation/services/orientation.py` & `qb_automation/services/ocr.py`

---

## 1. Context & Problem Statement
When scanning check stubs, vendor receipts, bank payment confirmations, and property documentation (e.g. Bank of America 2265 checks, SCV Water payment stubs, Southern California Edison bills), pages frequently arrive rotated upside down (180°) or sideways (90° / 270°) in multi-page PDF packages.

While our in-memory OCR routines can detect and parse text across arbitrary rotations, the final staged PDFs in Dropbox / Google Drive remain physically disoriented when opened by human operators in Adobe Acrobat, Apple Preview, or QuickBooks attachment viewers.

---

## 2. Architecture & Design

### Phase 1: Orientation Detection Pass
Before renaming and staging, inspect each page of the PDF using Tesseract's **Orientation and Script Detection (OSD)** engine or PyMuPDF / PIL heuristics.

```python
import pytesseract
import fitz  # PyMuPDF
from PIL import Image
import io

def detect_page_orientation(page: fitz.Page, dpi: int = 150) -> int:
    """
    Renders a page pixmap and runs Tesseract OSD (Page Segmentation Mode 0).
    Returns required clockwise rotation angle: 0, 90, 180, or 270.
    """
    pix = page.get_pixmap(dpi=dpi)
    img = Image.open(io.BytesIO(pix.tobytes("png")))
    try:
        osd = pytesseract.image_to_osd(img)
        # Parse 'Rotate: 180', 'Orientation confidence: 12.5'
        rotate_match = re.search(r'Rotate:\s*(\d+)', osd)
        conf_match = re.search(r'Orientation confidence:\s*([\d\.]+)', osd)
        
        rotate_angle = int(rotate_match.group(1)) if rotate_match else 0
        confidence = float(conf_match.group(1)) if conf_match else 0.0
        
        # Only accept high-confidence orientation shifts
        if confidence >= 5.0 and rotate_angle in (90, 180, 270):
            return rotate_angle
    except Exception:
        pass
    return 0
```

### Phase 2: Lossless PDF Rotation
Instead of re-rasterizing the page (which introduces image compression artifacts and bloats file size), update the PDF page's native `/Rotate` dictionary entry:

```python
def normalize_pdf_page_orientations(input_path: str, output_path: str = None) -> bool:
    """
    Inspects all pages, detects inverted/sideways orientations, and modifies
    page.rotation losslessly.
    """
    if output_path is None:
        output_path = input_path
        
    doc = fitz.open(input_path)
    modified = False
    
    for page in doc:
        angle = detect_page_orientation(page)
        if angle != 0:
            page.set_rotation((page.rotation + angle) % 360)
            modified = True
            
    if modified:
        doc.save(output_path, incremental=True, encryption=fitz.PDF_ENCRYPT_KEEP)
    doc.close()
    return modified
```

---

## 3. Integration Hook
Integrate this function directly into the staging pipeline in `qb_automation/services/naming.py`:
1. Ingest document $\rightarrow$ Extract metadata (Pydantic / Regex).
2. Format canonical filename.
3. **Execute `normalize_pdf_page_orientations(file_path)`**.
4. Stage/move to destination company directory.

---

## 4. Acceptance Criteria
- [ ] Any upside-down (180°) or sideways (90°/270°) scanned check stub or receipt is automatically corrected right-side up.
- [ ] Page orientation adjustments are completely lossless (no JPEG re-compression or resolution degradation).
- [ ] Processing latency overhead is minimal (< 80ms per page).
- [ ] Pages already right-side up remain untouched (0° adjustment).
