# Text extraction from images (OCR)

Image preprocessing, text detection and recognition, with a web application that extracts the name and number from a card.

Master's project by Adel Sidi M'Hamed, Mohamed Sidi Brahim, Mohamed Soueidatt and Mohamed Abderrahmane Ebnou (Faculty of Sciences of Bizerte, University of Carthage, 2021/2022).

## Steps

1. **Preprocessing (OpenCV)**: normalization, resizing, grayscale conversion, noise reduction, binarization, deskewing.
2. **Text detection**: EAST model.
3. **Recognition**: Tesseract.
4. **Field extraction**: regular expressions (name and number).

## Run the application

1. Install [Tesseract](https://github.com/tesseract-ocr/tesseract). The default Windows path is set in `flask-app/app/views.py`: change it if needed.
2. With Python 3.6 to 3.8 (original project versions):

```bash
cd flask-app
pip install -r requirements.txt
python app.py
```

3. Open http://127.0.0.1:5000 and upload `sample_data/carte-specimen.png` (a fictitious card).

## Contents

- `text-extraction-from-image.ipynb`: detailed steps and experiments
- `flask-app/`: web application
- `Rapport.pdf`: project report (in French)

## Limitations

- The image must contain the labels "Name:" and "No:", otherwise the application returns an error.
- Uploaded images are saved in `app/static/uploads`: do not use real identity documents.

## Credits

The Flask application is based on the structure of a Pianalytix tutorial.
