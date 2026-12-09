# University attendance prediction

How accurately does logistic regression predict the SPU challenge’s university-attendance label across folds?

Super AI Engineer · [Explore the notebook](notebooks/main.ipynb)

## What the cross-validation score captures

Best mean five-fold CV accuracy was **0.8357** (cell 20). Some parameter combinations failed to fit. Preprocessing occurs before cross-validation, which limits how strongly the score supports generalization.

## How it works

I used the SPU AI Prompt Mini Hackathon Challenge 2 tables to predict the attendance target. The training CSV supplies labeled examples and the test CSV supplies the rows to classify.

The notebook one-hot encodes categorical columns and scales numeric features. GridSearchCV compares logistic-regression settings on the training subset. With no custom scoring argument, it uses the estimator’s classification accuracy.

```mermaid
flowchart TD
    n0["SPU challenge rows"]
    n1["Encode and scale"]
    n2["Logistic regression"]
    n3["Five-fold grid search"]
    n4["Attendance class"]
    n0 --> n1
    n1 --> n2
    n2 --> n3
    n3 --> n4
```

## Challenge brief

SPU Challenge 2 provides 700 training rows, 300 evaluation rows and data_description.xlsx to explain the features. Kaggle scores test predictions by accuracy. The score below comes from cross-validation on the training data.

The SPU brief allows teams to use prompt engineering in solving the tabular task. In this notebook the target is go_to_university, and the model returns one yes/no decision per test record. Kaggle evaluates the fraction of correct decisions on its hidden labels.

- [Kaggle challenge brief](https://www.kaggle.com/competitions/challenge-2-spu-ai-prompt-mini-hackathon-2024) · [Kaggle data files](https://www.kaggle.com/competitions/challenge-2-spu-ai-prompt-mini-hackathon-2024/data)

## Run the project

Set KAGGLE_USERNAME and KAGGLE_KEY as environment variables or Colab secrets. Download the Challenge 2 training and test files, then run preparation, the grid search and saved-estimator prediction in order.

[Main notebook](notebooks/main.ipynb)

Archived source: `Untitled2.ipynb`. Cell numbers refer to the saved notebook order.
