# Reconnaissance de plaques d'immatriculation tunisiennes — YOLOv8 + Qwen2-VL

🇫🇷 [Français](#-français) · 🇬🇧 [English](#-english)

## 🇫🇷 Français

Pipeline en deux étapes pour lire automatiquement les plaques d'immatriculation tunisiennes :

1. **Détection** de la plaque dans l'image avec **YOLOv8** (Ultralytics), sur un jeu de données annoté avec Roboflow.
2. **Lecture** du texte de la plaque recadrée avec **Qwen2-VL-2B-Instruct**, un modèle vision-langage adapté par **LoRA** (r = 8, alpha = 16, couches d'attention et MLP).

### Résultats

Sur un jeu de test de 76 images de plaques recadrées, le modèle Qwen2-VL adapté lit **72 plaques exactement (94,7 %)**, avec un taux d'erreur par caractère (CER) de **1,5 %**.

### Contenu

| Notebook | Rôle |
|---|---|
| `notebooks/01_yolov8_plate_detection.ipynb` | Entraînement, évaluation, inférence et export du détecteur YOLOv8 |
| `notebooks/02_qwen2vl_plate_ocr_finetuning.ipynb` | Fine-tuning LoRA de Qwen2-VL-2B pour lire les plaques |
| `notebooks/03_qwen2vl_plate_ocr_evaluation.ipynb` | Inférence et évaluation (lecture exacte, CER) |

### Lancer le projet

- Prévu pour **Google Colab avec GPU** (T4 ou mieux).
- Notebook 01 : créez une clé API Roboflow et renseignez-la dans le notebook (ne la publiez jamais).
- Notebooks 02 et 03 : placez vos données dans `/content/data/` :
  - `train/crops/` et `test/crops/` : images de plaques recadrées ;
  - `train/annotations.xlsx` et `test/annotations.xlsx` : colonnes `Nom` (nom du fichier image) et `matricule` (texte de la plaque).
- Les poids LoRA et les résultats sont écrits dans `/content/outputs/`.

Les images et les annotations ne sont pas fournies : elles contiennent des plaques réelles.

### Technologies

Python · PyTorch · Ultralytics YOLOv8 · Roboflow · Hugging Face Transformers · PEFT (LoRA) · Qwen2-VL · Pandas · Gradio

---

## 🇬🇧 English

Two-stage pipeline to read Tunisian licence plates automatically:

1. **Detect** the plate with **YOLOv8** (Ultralytics), trained on a Roboflow-annotated dataset.
2. **Read** the cropped plate with **Qwen2-VL-2B-Instruct**, a vision-language model adapted with **LoRA** (r = 8, alpha = 16, attention and MLP layers).

**Results:** on a test set of 76 cropped plates, the fine-tuned Qwen2-VL reads **72 plates exactly (94.7%)**, with a character error rate (CER) of **1.5%**.

**Run it:** Google Colab with a GPU. Add your own Roboflow API key in notebook 01 (never commit it). For notebooks 02 and 03, put cropped plate images in `/content/data/{train,test}/crops/` and Excel annotations with columns `Nom` (image file name) and `matricule` (plate text). Images and annotations are not included because they show real plates.

---

**Auteur / Author:** Yessine AFFES — [LinkedIn](https://www.linkedin.com/in/yassine-affes/)
