# PDF Auto-Fill Pipeline Details

## How It Works

Florida Supreme Court forms are fillable PDFs with named AcroForm fields.
pymupdf (Python MuPDF bindings) can read field names, types, and values,
set them programmatically, and save filled copies.

## Field Extraction

```python
import pymupdf
doc = pymupdf.open("form.pdf")
for page in doc:
    for widget in page.widgets():
        print(widget.field_name, widget.field_type)  # 2=checkbox, 3=radio, 7=text
```

## Filling Forms

```python
field_values = {"full legal name": "Jane Doe", "check jurisdiction if petitioner": True}
for page in doc:
    for w in page.widgets():
        if w.field_name.strip() in field_values:
            val = field_values[w.field_name.strip()]
            if w.field_type == 2: w.field_value = bool(val)
            else: w.field_value = str(val)
            w.update()
doc.save("filled.pdf")
```

## Tested Forms (with field counts)

| Form ID | Name | Fields | Status |
|---------|------|--------|--------|
| 12.901(b)(1) | Divorce with children petition | 146 | ✅ Tested (8 fields filled) |
| 12.902(b) | Short financial affidavit | 300 | ✅ Downloaded |
| 12.902(c) | Long financial affidavit | 999 | ✅ Downloaded |
| 12.902(d) | UCCJEA affidavit | 175 | ✅ Tested |
| 12.902(e) | Child support worksheet | 137 | ✅ Tested |
| 12.995(a) | Parenting plan | 317 | ✅ Tested |

Total: 68 forms analyzed, 2,074+ fields extracted across all.

## Setup on Debian/Ubuntu

```bash
sudo apt install -y python3.12-venv
python3 -m venv /home/hermes/wiki/venv
/home/hermes/wiki/venv/bin/pip install pymupdf pdfplumber
```

Note: The system Python is externally managed (PEP 668). Must use a venv.
Do NOT use `--break-system-packages`.

## Download Pattern

Forms hosted at: `https://flcourts-media.flcourts.gov/content/download/{ID}/file_pdf/{name}.pdf`

Known download IDs are embedded in the scripts. The IDs are roughly sequential
for related forms (e.g., 685796–686040 covers most 12.900-series forms).
If a download returns 404, try neighboring IDs.

## Field Mapping Strategy

Form fields have descriptive names like "full legal name", "Date of marriage",
"check jurisdiction if petitioner". The auto-fill engine maps interview answers
to these fields using keyword matching on field names.

The mapping is in `auto_fill.py::map_fields()` — extend as more forms are added.
