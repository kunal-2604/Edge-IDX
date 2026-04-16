# EdgeIDX

EdgeIDX is a Windows-only Python library that uses a bundled Tesseract engine to perform OCR and extract fields from identity documents. The current public API focuses on extracting Aadhaar card details (Name, DOB, Gender, Aadhaar Number).

## Features

- Extracts Aadhaar fields from images using a packaged Tesseract binary
- Includes basic image preprocessing (contrast, denoising, thresholding)
- Works out-of-the-box on Windows (bundled Tesseract + tessdata)

## Requirements

- Windows (the package bundles a Windows `tesseract.exe`)
- Python 3.6+
- See runtime dependencies in [setup.py](setup.py) and [requirements.txt](requirements.txt)

Key Python packages:
- `pytesseract`
- `opencv-python` (cv2)
- `numpy`
- `Pillow`

## Installation

Install the runtime dependencies and the package from source:

```bash
python -m pip install -r requirements.txt
python -m pip install .
```

For development (editable install):

```bash
python -m pip install -r requirements.txt
python -m pip install -e .
```

## Usage

Basic usage example (Python):

```python
from edgeidx import extract_aadhaar_details

result_json = extract_aadhaar_details("/path/to/aadhaar_image.jpg")
print(result_json)
```

The function `extract_aadhaar_details(image_path)` returns a JSON-formatted string with these keys: `Name`, `DOB`, `Gender`, `Aadhaar Number` (or an `error` key on failure).

## Internals

- Primary code lives in [edgeidx/ocr.py](edgeidx/ocr.py#L1-L200) and preprocessing in [edgeidx/utils.py](edgeidx/utils.py#L1-L200).
- The package configures and points `pytesseract` to the bundled binary at `edgeidx/tesseract/Tesseract-OCR/tesseract.exe` and sets `TESSDATA_PREFIX` to the included `tessdata`.

If OCR fails with an executable error, confirm the binary exists at [edgeidx/tesseract/Tesseract-OCR/tesseract.exe](edgeidx/tesseract/Tesseract-OCR/tesseract.exe) and that any required Windows runtime (e.g. Visual C++ redistributable) is installed.

## Development

- Edit code in `edgeidx/`.
- Install dev dependencies with `pip install -r requirements.txt`.
- There are no automated tests included in this repository; to test manually, call the example above with representative images.

## Files of interest

- [setup.py](setup.py)
- [requirements.txt](requirements.txt)
- [edgeidx/ocr.py](edgeidx/ocr.py#L1-L200)
- [edgeidx/utils.py](edgeidx/utils.py#L1-L200)

## License

No license file was found in the repository. Check with the project owner/maintainers for licensing details.

## Authors / Contact

Maintainers listed in `setup.py`:
- Kunal Chandak
- Mayuresh Muluk

Contact: kmcwankhed2021@gmail.com
