# 🔤 Font Recognition

A machine-learning notebook that recognizes **typefaces (fonts) from images** of text, using image preprocessing and classification.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

## About

Different fonts have distinctive visual characteristics — stroke shapes, serifs, spacing. This project trains a classifier to identify which font a piece of text is rendered in, based on images from a font dataset (including fonts such as Arial).

Developed as part of my Artificial Intelligence coursework at UIN Ar-Raniry Banda Aceh.

## Approach

1. **Dataset** — font image dataset downloaded from Kaggle (`dhruvmak/font-recognition-data`) via `kagglehub`
2. **Exploration** — inspecting the dataset structure and font classes
3. **Preprocessing** — loading and preparing images with OpenCV and NumPy
4. **Modeling** — train/test split and classification with scikit-learn

## Tech Stack

- Python
- OpenCV
- scikit-learn
- NumPy · Matplotlib · Seaborn
- KaggleHub

## How to Run

```bash
git clone https://github.com/musyarraf/font-recognition.git
cd font-recognition
jupyter notebook kecerdasan_buatan_2.ipynb
```

> The notebook downloads the font dataset from Kaggle automatically using `kagglehub`.

## Author

**M. Fais Musyarraf** — Information Technology, UIN Ar-Raniry Banda Aceh
