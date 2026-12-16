
# SE309-19: Obesity Level Classification Using Lifestyle Data

**Course:** SE309 AI and Data Science for Innovation in Health Science · Fall 2026–27  
**Topic code:** SE309-19  
**Working as:** Individual  
**University:** Üsküdar University

## Members

| Name | Student no. | GitHub username |
|---|---|---|
| Cemre İclal Paçacı | 220201043 | @cemrepacaci |

## What the project does

This project investigates obesity level classification using eating habits, physical activity, demographic characteristics, and lifestyle data.

Logistic Regression and Random Forest are compared against a ZeroR baseline using seven obesity level categories.

The project includes exploratory data analysis, data quality checks, preprocessing, model evaluation, feature importance analysis, and gender-based subgroup evaluation.

An additional experiment investigates classification performance after excluding Height and Weight.

The project is intended for educational and research purposes, not clinical diagnosis.

## How to install and run

### Python / Google Colab

[Open the project in Google Colab](https://colab.research.google.com/github/cemrepacaci/SE309-19-Obesity-Level/blob/main/notebooks/project.ipynb)

1. Open `notebooks/project.ipynb` in Google Colab.
2. Connect to the Python runtime.
3. Select Runtime → Run all.
4. The notebook installs the required dependency and downloads the dataset automatically.
5. Review the generated tables, figures, and evaluation results.

No manual dataset download or Weka installation is required.

## Example output

### Model Performance Comparison

| Model | Accuracy | Macro Precision | Macro Recall | Macro F1-Score |
|---|---:|---:|---:|---:|
| ZeroR | 0.1675 | 0.0239 | 0.1429 | 0.0410 |
| Logistic Regression | 0.8971 | 0.8924 | 0.8946 | 0.8928 |
| Random Forest | 0.9450 | 0.9469 | 0.9431 | 0.9440 |

Random Forest achieved the highest test accuracy of 94.50% and macro F1-score of 94.40%.

### Additional Experiment Without Height and Weight

| Model | All 16 Features | Remaining 14 Features | Accuracy Drop |
|---|---:|---:|---:|
| Logistic Regression | 0.8971 | 0.6268 | 0.2703 |
| Random Forest | 0.9450 | 0.8469 | 0.0981 |

Random Forest maintained 84.69% accuracy after removing Height and Weight.

### Feature Importance

The four highest-ranked features were:

- Weight: 28.19%
- Age: 9.22%
- FCVC (Vegetable Consumption): 8.25%
- Height: 7.92%

Feature importance scores do not establish causal relationships.

### Subgroup Evaluation

| Model | Female Accuracy | Male Accuracy |
|---|---:|---:|
| Logistic Regression | 90.40% | 89.09% |
| Random Forest | 95.45% | 93.64% |

The subgroup analysis is exploratory and does not establish algorithmic fairness.

## Data

| Dataset | Source | Size | License |
|---|---|---|---|
| Estimation of Obesity Levels Based on Eating Habits and Physical Condition | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/544/estimation+of+obesity+levels+based+on+eating+habits+and+physical+condition) | 2,111 records × 17 columns | CC BY 4.0 |

**Dataset DOI:** https://doi.org/10.24432/C5H31Z

- Original records: 2,111
- Duplicate records removed: 24
- Cleaned records: 2,087
- Input features: 16
- Numerical features: 8
- Categorical features: 8
- Target classes: 7
- Missing values: 0
- Invalid numerical values detected: 0
- Training samples: 1,669 (80%)
- Testing samples: 418 (20%)
- Random state: 42

Approximately 77% of the dataset was generated synthetically using SMOTE, while 23% originated from survey responses.

Potential outliers were identified using the IQR method and retained because they may represent meaningful observations.

Only publicly released data is used. No identifiable patient records are uploaded to online tools.

The eight-question Data Note is provided in Section 2 of the project notebook.

## Folder structure

Current repository structure:

    SE309-19-Obesity-Level/
    ├── README.md
    ├── notebooks/
    │   └── project.ipynb
    └── SE309_19_Obesity_Level_Classification.ipynb

The official final notebook is `notebooks/project.ipynb`.

The notebook in the repository root is an earlier development version.

The final Word report is available in the repository root.

## Who did what

| Member | Main responsibilities | Main files |
|---|---|---|
| @cemrepacaci | Dataset examination, data analysis, preprocessing, model implementation, execution, evaluation, feature importance, additional experiments, documentation and repository management | notebooks/project.ipynb, README.md, final report |

This is an individual project. AI assistance is disclosed below.

## External code, libraries and AI tools

| Tool or library | Used for | Where |
|---|---|---|
| Python | Project implementation | Notebook |
| Google Colab | Code execution | Notebook |
| Pandas | Data manipulation and analysis | Notebook |
| NumPy | Numerical operations | Notebook |
| Matplotlib | Data visualization | Notebook |
| Seaborn | Statistical visualization | Notebook |
| scikit-learn | Preprocessing, classification and evaluation | Notebook |
| ucimlrepo | Dataset acquisition | Notebook |
| ChatGPT | Code development assistance, debugging, methodology explanations and documentation support | Notebook, README and report |
| GitHub | Version control and project sharing | Repository |

The student executed the code and reviewed the experimental results.

## Limitations

- The dataset contains a substantial proportion of synthetic observations.
- Height and Weight are directly related to BMI-based target categories.
- Synthetic observations may affect the independence of training and testing samples.
- Evaluation is based on a single stratified train-test split.
- Extensive hyperparameter optimization was not performed.
- Gender subgroups have unequal class representation.
- Results have not been externally validated on a fully real-world population.

The models must not be used as clinical diagnostic or treatment tools.

## Reports and video

- Final notebook: [notebooks/project.ipynb](notebooks/project.ipynb)
- Final report: [Word Report](SE309-19_Final_Project_Report_Updated.docx)
- Presentation language: English.
- Presentation video: Google Drive link to be added before submission.
- Submission deadline: 25 December 2026, 23:59.

## References

1. UCI Machine Learning Repository. Estimation of Obesity Levels Based on Eating Habits and Physical Condition. https://doi.org/10.24432/C5H31Z
2. Mendoza-Palechor, F. and de la Hoz-Manotas, A. (2019). Dataset for estimation of obesity levels based on eating habits and physical condition in individuals from Colombia, Peru and Mexico. Data in Brief. https://doi.org/10.1016/j.dib.2019.104344
3. Pedregosa et al. (2011). Scikit-learn: Machine Learning in Python. Journal of Machine Learning Research, 12, 2825–2830.
4. Scikit-learn Documentation. https://scikit-learn.org/

## Project Status

Technical implementation and experimental analysis completed. Final reproducibility checks, report upload, and presentation video pending.
