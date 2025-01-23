# udem
# Model Training_Banking dataset with Labels
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Google Colab](https://img.shields.io/badge/Google%20Colab-%23F9A825.svg?style=for-the-badge&logo=googlecolab&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)

1- Import important libraries
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

2- Check for null values
```python
dataset.info()
dataset.isnull().sum()
```
![Image](https://github.com/user-attachments/assets/b985ce71-3ce0-417e-ae47-97d1010b85d5)

3- Split the dataset into x (features) and y (dependent variable)
```python
dataset=pd.read_csv('train.csv')
x=dataset.iloc[:, :-1].values # : range select all rows
y=dataset.iloc[:,-1].values   # -1 means the last row
```

4- Encode Dependent Variable
```python
from sklearn.preprocessing import LabelEncoder
le=LabelEncoder()
Y=le.fit_transform(y)
print(Y)
```
