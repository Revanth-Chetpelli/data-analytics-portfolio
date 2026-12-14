# Sonar binary classification

This notebook inspects sonar measurements, separates 60 input features from the class label, creates a stratified train/test split, and trains Logistic Regression. It reports accuracy and tries one sample prediction. The source repository name says “Regression,” but this notebook performs classification.

## Data needed

Provide `sonar_data.csv` with 60 numeric feature columns and a label in column 61. The dataset is not included.

## Run

Open `Missile_or_Rock_Prediction.ipynb` in GitHub and use its **Open in Colab** badge. Upload `sonar_data.csv` when prompted and run the cells from top to bottom. The notebook uses a stratified 90/10 split; its saved output shows 76.19% accuracy on 21 test rows.

The notebook labels `M` as “Missile” and `R` as “Rock.” Confirm the source dataset's label meanings before interpreting that text. This is a learning exercise, not a real-world defense or safety tool. This score is from one small split and is not a guarantee of future performance.
