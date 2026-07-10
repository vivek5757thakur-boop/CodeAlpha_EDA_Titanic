CodeAlpha Task 2 - Exploratory Data Analysis (EDA)

📌 Project Overview

This project is completed as part of the CodeAlpha Data Analytics Internship. The objective is to perform Exploratory Data Analysis (EDA) on the Titanic dataset to understand the data, clean missing values, identify patterns, and generate meaningful insights using Python.

📂 Dataset

Titanic Dataset

Dataset Link:
https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

📊 Tasks Performed

- Loaded the dataset
- Explored data structure
- Checked missing values
- Cleaned the data
- Performed statistical analysis
- Created visualizations
- Identified trends and patterns
- Summarized key insights

📈 Visualizations

- Survival Count
- Survival by Gender
- Passenger Class vs Survival
- Age Distribution
- Correlation Heatmap

🔍 Key Insights

- Female passengers had a higher survival rate than male passengers.
- First-class passengers had better survival chances.
- Most passengers were between 20 and 40 years old.
- Missing values were handled before analysis.

🎯 Conclusion

Exploratory Data Analysis helped understand the dataset, detect data quality issues, and uncover meaningful patterns. This project demonstrates the importance of EDA before building machine learning models.

## Output_Charts Images
<img width="800" height="600" alt="Figure_5" src="https://github.com/user-attachments/assets/a6e8bd0c-42ed-40fc-9abf-41da74867fa5" />
<img width="600" height="400" alt="Figure_4" src="https://github.com/user-attachments/assets/7b399284-1d21-4555-920b-b8b2d942e358" />
<img width="600" height="400" alt="Figure_3" src="https://github.com/user-attachments/assets/1a7cf76b-76f6-48ff-a097-e8d612de2e44" />
<img width="600" height="400" alt="Figure_2" src="https://github.com/user-attachments/assets/3758ac3b-ab50-49ce-bdfc-7107e3ab4f5d" />
<img width="600" height="400" alt="Figure_1" src="https://github.com/user-attachments/assets/577c1ec2-2d58-4448-b900-eb1026b3e36c" />

## Output
`titanic.csv` not found — loading seaborn's sample titanic dataset
   Survived  Pclass     Sex   Age  ...  Cabin  embark_town  alive  alone
0         0       3    male  22.0  ...    NaN  Southampton     no  False
1         1       1  female  38.0  ...      C    Cherbourg    yes  False
2         1       3  female  26.0  ...    NaN  Southampton    yes   True
3         1       1  female  35.0  ...      C  Southampton    yes  False
4         0       3    male  35.0  ...    NaN  Southampton     no   True

[5 rows x 15 columns]
<class 'pandas.DataFrame'>
RangeIndex: 891 entries, 0 to 890
Data columns (total 15 columns):
 #   Column       Non-Null Count  Dtype   
---  ------       --------------  -----   
 0   Survived     891 non-null    int64   
 1   Pclass       891 non-null    int64   
 2   Sex          891 non-null    str     
 3   Age          714 non-null    float64 
 4   sibsp        891 non-null    int64   
 5   parch        891 non-null    int64   
 6   fare         891 non-null    float64 
 7   Embarked     889 non-null    str     
 8   class        891 non-null    category
 9   who          891 non-null    str     
 10  adult_male   891 non-null    bool    
 11  Cabin        203 non-null    category
 12  embark_town  889 non-null    str     
 13  alive        891 non-null    str     
 14  alone        891 non-null    bool    
dtypes: bool(2), category(2), float64(2), int64(4), str(5)
memory usage: 80.7 KB
None
Survived         0
Pclass           0
Sex              0
Age            177
sibsp            0
parch            0
fare             0
Embarked         2
class            0
who              0
adult_male       0
Cabin          688
embark_town      2
alive            0
alone            0
dtype: int64
         Survived      Pclass         Age       sibsp       parch        fare
count  891.000000  891.000000  714.000000  891.000000  891.000000  891.000000
mean     0.383838    2.308642   29.699118    0.523008    0.381594   32.204208
std      0.486592    0.836071   14.526497    1.102743    0.806057   49.693429
min      0.000000    1.000000    0.420000    0.000000    0.000000    0.000000
25%      0.000000    2.000000   20.125000    0.000000    0.000000    7.910400
50%      0.000000    3.000000   28.000000    0.000000    0.000000   14.454200
75%      1.000000    3.000000   38.000000    1.000000    0.000000   31.000000
max      1.000000    3.000000   80.000000    8.000000    6.000000  512.329200

👨‍💻 Author

Vivek Thakur

CodeAlpha Data Analytics Internship

