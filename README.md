# Machine Learning coursework (semester 4)

My lab assignments and end-semester project for the Machine Learning course in the B.Tech AI programme at Amrita Vishwa Vidyapeetham. Everything was written in Google Colab.

## Assignments

| File | Topic |
|---|---|
| `ML_assignment3.ipynb` | Linear algebra on purchase data (pseudo-inverse), basic statistics and scaling |
| `ML_Assignment4.zip` to `ML_Assignment11.zip` | Weekly lab work on a dataset of Java code and its abstract syntax trees (`10-Java_AST_in_.xlsx`) |
| `ML_Assignment6.ipynb` | Linear regression metrics (MSE, R², MAPE) and k-means clustering with silhouette, Calinski-Harabasz and Davies-Bouldin scores |

## End-semester project: predicting marks for student code

The question was whether embeddings of a student's code are enough to predict the mark it gets. We turned submissions into embeddings in three ways (embeddings of the whole code split into chunks, embeddings of the errors, and embeddings of the chunked logic) and trained regressors to predict the grade.

| File | What it does |
|---|---|
| `Token_Comparison_3testcases.ipynb` | Tokenizes code with the CodeBERT tokenizer to compare the three test cases |
| `Rregressio_on_both.ipynb` | CatBoost, XGBoost and a stacking ensemble on the embedding features |
| `ML_END(Y_Pred(actual,1,2,3).ipynb` | Compares predicted and actual marks for the three embedding types |
| `Partial_Output (2).ipynb` | Tests how linear regression, random forest and SVR hold up when 85% and 90% of the data is removed |
| `3testcase_trial.ipynb` | Early CatBoost trial |

The notebooks read Excel and CSV files from `/content/`, Colab's working folder. The datasets aren't included here, so you'll need to upload your own to run them.

Main libraries: pandas, NumPy, scikit-learn, CatBoost, XGBoost, Hugging Face Transformers.

## License

All rights reserved. You're welcome to read the code here, but please ask me before you use, copy or change any of it. The details are in [LICENSE](LICENSE).
