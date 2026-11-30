# 🎬 Think Like BookMyShow: Box Office Estimator

A hands-on, beginner-friendly Jupyter notebook that teaches how a machine learning model can estimate a movie's worldwide earnings **before it is released**, using only details a cinema chain would know in advance: budget, release month and whether the film is a sequel.

> **About the data.** BookMyShow and PVR do not publish their numbers, so this notebook uses a public dataset of Hollywood films (budget, release date, worldwide earnings) as a stand-in. The ideas carry over directly.

---

## 🎯 The question

A cinema chain has to decide how many screens and shows to give a film *before* anyone knows how it will perform. Can we estimate a film's earnings from pre-release information, and just as importantly, **how far should we trust that estimate?**

## 📚 What you will learn

- What it means for a model to "learn" a number, worked out by hand on six real films
- Why every model needs a **baseline** to beat
- **MAE** (mean absolute error) and **R²**, explained in plain words
- Cleaning real-world data: missing values, unreported earnings, tiny budgets
- Building simple features from dates and titles (`summer`, `holiday`, `sequel`)
- Splitting data into train and test sets so the model is judged on films it has never seen
- Fitting and comparing **linear regression** models with scikit-learn
- Reading coefficients in plain English, and why "goes with" is not "causes"
- Packaging the model into an estimator function that gives a prediction **with an honest range**
- Spotting the limits of a model (runaway hits that no budget figure could predict)

## 🗂️ Notebook structure

| Part | Topic |
|------|-------|
| 1 | The question: what is known before release? |
| 2 | How a model learns a number, by hand (average vs. 3× budget vs. best-fit line) |
| 3 | Prepare the films: clean data and build features |
| 4 | Split into train/test and set the baseline |
| 5 | Fit the model and predict |
| 6 | Read the coefficients |
| 7 | Test on unseen films and find where the model misses most |
| 8 | Build the estimator with a prediction range per budget band |
| Final | Write one limit a planning team must know, backed by your own output |

The notebook follows an **I do / We do / You do** format. Cells marked *You do* contain blanks (`____`) for learners to fill in.

## 📊 Dataset

`movies.csv` — one row per film, with these columns:

| Column | Description |
|--------|-------------|
| `Title` | Film title |
| `Release_Date` | Release date as text, e.g. `Jun 12 1998` |
| `Production_Budget` | Production budget in US dollars |
| `Worldwide_Gross` | Worldwide box office earnings in US dollars |

The raw file has 3,201 films. Place `movies.csv` in the same folder as the notebook.

https://drive.google.com/file/d/1GFGK_d7Z5LSVEPF8P7Bwdmsn20lkypz3/view?usp=sharing

## 🧰 Features used by the model

| Feature | Meaning |
|---------|---------|
| `budget_m` | Production budget in $ million |
| `summer` | 1 if released in May, June or July |
| `holiday` | 1 if released in November or December |
| `sequel` | 1 if the title ends in a number (2–6) or Roman numeral (II–VI); a simple rule, so not perfect |

Target: `gross_m`, worldwide earnings in $ million.

## 🚀 Getting started

### Run locally

```bash
git clone https://github.com/<@mirgank-01>/<Box_office_estimator>.git
cd <Box_office_estimator>
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook box_office_estimator.ipynb
```

### Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/) and upload `box_office_estimator.ipynb`.
2. Upload `movies.csv` to the Colab session's file panel.
3. Run the cells from top to bottom.

### Requirements

- Python 3
- numpy, pandas, matplotlib, scikit-learn

A fixed random seed (`SEED = 42`) is used so every learner gets the same numbers.

## ⚠️ Limitations

This is a teaching model, not a production forecasting tool:

- It uses only budget, release season and a title-based sequel flag. It knows nothing about cast, genre, reviews, marketing or word of mouth.
- Errors are much larger for big-budget films, and the biggest misses are runaway hits that no budget figure could predict.
- Coefficients describe patterns in past films; they do not mean that spending more *causes* higher earnings.
- The data is Hollywood films, used as a stand-in for Indian box office data.

## 🤝 Contributing

Suggestions, issues and pull requests are welcome, especially ideas for new pre-release features or exercises.

## 📄 License

MIT
