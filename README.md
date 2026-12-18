# Лабораторная работа №3. Steam Games Dataset

**Задача:** бинарная классификация — предсказать успех игры (`Positive >= 500`).

**Данные:** [Steam Games Dataset](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset) (Kaggle, `games.csv`).

**Ноутбук:** `lab3_steam.ipynb`

**Результаты:**
- Лучшая модель: HistGradientBoosting + `class_weight='balanced'` + порог 0.853
- F1 = 0.6604, recall = 0.7021, precision = 0.6234, accuracy = 0.9571
- Кластеризация: KMeans (ARI 0.011), DBSCAN (ARI 0.180), MiniBatchKMeans (−0.052)

**Как запустить:**
1. Скачайте `games.csv` с Kaggle и положите рядом с ноутбуком.
2. Установите зависимости: `pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn`
3. Откройте `lab3_clean.ipynb` и выполните все ячейки.
