# OCR Processing Pipeline with Tesseract & Python

This project demonstrates an end-to-end Optical Character Recognition (OCR) pipeline using **PyTesseract** and **Pillow**. It covers three specialized extraction scenarios: technical diagram reconstruction, multilingual word cloud processing, and handwritten numerical data.

## 🚀 Features

- **Pipeline Reconstruction:** Extracts text from flowcharts and sorts them logically (Left-to-Right, Top-to-Bottom) to reconstruct the original process flow.
- **Multilingual Support:** Implements French language packs (`fra.traineddata`) and custom Page Segmentation Modes (PSM 12) to handle non-linear word clouds.
- **Handwriting Extraction:** Uses advanced image preprocessing (Contrast and Sharpness enhancement) to isolate handwritten numbers from noisy grid-paper backgrounds.
- **Automated Resource Management:** Includes scripts to automatically download missing Tesseract language data directly from the official repository.

## 🛠️ Installation

### 1. Install Tesseract OCR Engine
You must install the Tesseract engine on your machine:
* **macOS:** `brew install tesseract`
* **Linux:** `sudo apt-get install tesseract-ocr`
* **Windows:** Download the installer from [UB Mannheim](https://github.com/UB-Mannheim/tesseract/wiki).

### 2. Install Python Dependencies
```bash
pip install -r requirements.txt

```

## 📂 Project Structure

- **Exercise 1:** Focuses on spatial data extraction using `image_to_data` to maintain the logical order of a technical pipeline image.
- **Exercise 2:** Processes a complex French word cloud. It utilizes image inversion and resizing to improve the accuracy of thin French accents.
- **Exercise 3:** Specifically tuned for handwritten digits. It applies a character whitelist (`0123456789.:`) and uses PSM 11 for sparse text extraction.

## 📊 Usage

1. Ensure your input images (`text.JPG`, `pexels-hermaion-241832.jpg`, and `numbers_gs150.jpg`) are in the project root.
2. Run the Jupyter Notebook `number.ipynb`.
3. The numerical extraction results will be saved automatically to `extracted_numbers.txt`.

## ⚙️ Configuration

The scripts are configured to automatically find the Tesseract path on macOS Homebrew locations. If you are on Windows, you may need to update the `tesseract_cmd` path in the first cell:

```python
# Windows Example
pytesseract.pytesseract.tesseract_cmd = r'C:\Program Files\Tesseract-OCR\tesseract.exe'

```
## 🧠 Key OCR Concepts Used

- **PSM 11 (Sparse text):** This Page Segmentation Mode is designed to find as much text as possible in no particular order. It is ideal for the handwritten numbers table where data is scattered.
- **PSM 12 (Sparse text with OSD):** This mode includes Orientation and Script Detection (OSD). It is better for the word cloud because it can handle text printed at various angles and orientations.
- **Whitelist:** By using `tessedit_char_whitelist=0123456789.:`, the engine is forced to only "see" numbers and specific symbols. This significantly reduces errors by preventing the AI from misinterpreting handwriting as letters.

