# Challenge Name  
**[REDACTED]**

---

## Approach  

A forensics challenge involving a PDF with improperly redacted content. The "redactions" were merely cosmetic black rectangles overlaid on the image, not actual data removal. Extracting the embedded image reveals the flag hidden in plain sight.

### Step 1: Initial Analysis  
- Provided file: `challenge.pdf` – Contains redacted content
- PDF structure examination revealed:
  - Single page with multiple black horizontal bars (appearing as redactions)
  - Title "Files" at the top
  - Some content in the middle beneath the bars
- Goal: Recover improperly redacted information

### Step 2: Core Technique  
- **Improper PDF Redaction Exploitation**
- Key insight: The "redactions" were NOT proper PDF redactions
- They were simply:
  1. Black rectangles drawn over content using PDF drawing commands
  2. Visual overlays that don't actually remove underlying data
- A proper redaction would completely remove the underlying content from the file
- These were merely cosmetic overlays

### Step 3: Implementation  
Extracted embedded images using PyMuPDF (fitz):
```python
import fitz

doc = fitz.open("challenge.pdf")
for page_num, page in enumerate(doc):
    for img_index, img in enumerate(page.get_images()):
        xref = img[0]
        base_image = doc.extract_image(xref)
        image_bytes = base_image["image"]
        # Save the image as page1_img1.jpeg
```

### Step 4: Extraction  
- Extracted image: `page1_img1.jpeg`
- Upon viewing, the flag was **immediately visible** in the center
- Written in stylized blocky/pixel-art font
- The black bars at top and bottom were NOT covering the flag – they were decorative or covering irrelevant content
- Flag was hidden in plain sight with just enough styling to blend with the "redacted" aesthetic

---

## Flag  

```
root{EASY_2_UNREDACT}
```

---

## Tools Used  

- Python 3 – Scripting and automation
- PyMuPDF (fitz) – PDF manipulation and image extraction
- Pillow (PIL) – Image processing and viewing
- NumPy – Pixel-level image analysis (optional)
