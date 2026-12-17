# Extraction de texte depuis une image (OCR)

Prétraitement d'images, détection et reconnaissance de texte, avec une application web qui extrait le nom et le numéro d'une carte.

Projet de master réalisé par Adel Sidi M'Hamed, Mohamed Sidi Brahim, Mohamed Soueidatt et Mohamed Abderrahmane Ebnou (Faculté des Sciences de Bizerte, Université de Carthage, 2021/2022).

## Étapes

1. **Prétraitement (OpenCV)** : normalisation, redimensionnement, niveaux de gris, réduction du bruit, binarisation, redressement.
2. **Détection du texte** : modèle EAST.
3. **Reconnaissance** : Tesseract.
4. **Extraction des champs** : expressions régulières (nom et numéro).

## Lancer l'application

1. Installer [Tesseract](https://github.com/tesseract-ocr/tesseract). Le chemin Windows par défaut est écrit dans `flask-app/app/views.py` : à adapter si besoin.
2. Avec Python 3.6 à 3.8 (versions d'origine du projet) :

```bash
cd flask-app
pip install -r requirements.txt
python app.py
```

3. Ouvrir http://127.0.0.1:5000 et envoyer `sample_data/carte-specimen.png` (carte fictive).

## Contenu

- `text-extraction-from-image.ipynb` : étapes détaillées et essais
- `flask-app/` : application web
- `Rapport.pdf` : rapport du projet

## Limites

- L'image doit contenir les mentions « Name: » et « No: », sinon l'application renvoie une erreur.
- Les images envoyées sont enregistrées dans `app/static/uploads` : ne pas utiliser de vrais documents d'identité.

## Crédits

L'application Flask reprend la structure d'un tutoriel Pianalytix.
