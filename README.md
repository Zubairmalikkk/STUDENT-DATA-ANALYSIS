# Student Dataset Analysis (Pandas & Matplotlib)

A Jupyter Notebook project that explores and analyses an academic dataset of B.Tech second-semester students from two courses (**CSE** and **AI & DS**). It covers data exploration, descriptive statistics, filtering, group-wise comparison, visualisation, and a custom **Academic Index** ranking.

**Author:** Zubair Parvaiz Malik
**Course:** B.Tech CSE (Second Semester)

---

## Features

- **Part A – Data exploration:** load the Excel dataset, preview first/last records, check shape, column names, data types, summary info, and missing values.
- **Part B – Descriptive statistics:** mean, median, max, min, and standard deviation for Age, 10th %, 12th %, 12th Maths, 12th Physics, and JEE score.
- **Part C – Filtering and querying:** 10 queries such as students with 10th % above 90, 12th % above 85, Maths above 90, Physics below 60, JEE appeared / not appeared, course-wise lists, and top 5 by 12th % and JEE score.
- **Part D – Group-wise analysis:** average of every metric per course, with an automatic "which course has the higher average" comparison.
- **Part E – Visualisation:** 8 plots (bar charts, histograms, scatter plots, pie chart, box plot).
- **Part F – Insights:** written observations drawn from the analysis.
- **Additional task – Academic Index:** min-max normalises the JEE score (0–100), then ranks students using a weighted index.

## Academic Index formula

```
Academic Index = 0.3 × 10th Percentage
               + 0.3 × 12th Percentage
               + 0.4 × Normalized JEE Score
```

Students are ranked using dense ranking (highest index = Rank 1).

## Key findings

- CSE students have a slightly higher average 12th percentage than AI & DS students (about 79.76% vs 77.87%).
- The average student age is about 19.66 years.
- About 66.67% of students appeared for JEE.
- Both Physics (r ≈ 0.41) and Maths (r ≈ 0.36) show a moderate positive correlation with JEE score.

## Dataset

The notebook expects an Excel file named `Student Dataset.xlsx` with these columns:

| Column | Description |
| --- | --- |
| `Age` | Student age |
| `10th Percentage` | Class 10 percentage |
| `12th Percentage` | Class 12 percentage |
| `12th Maths Marks` | Class 12 Maths marks |
| `12th Physics Marks` | Class 12 Physics marks |
| `JEE Score (0 if not appeared)` | JEE score, 0 if the exam was not taken |
| `Course` | `CSE Second Sem` or `AI & DS Second Sem` |

> **Note:** The dataset is not included in this repository.

## Requirements

- Python 3.10+
- pandas
- matplotlib
- openpyxl (to read `.xlsx` files)
- Jupyter Notebook or JupyterLab (or VS Code with the Jupyter extension)

## Installation

```bash
git clone https://github.com/Zubairmalikkk/STUDENT-DATA-ANALYSIS.git
cd YOUR-REPO
python -m venv .venv
.venv\Scripts\activate        # Mac/Linux: source .venv/bin/activate
pip install pandas matplotlib openpyxl jupyter
```

## Usage

1. Place `Student Dataset.xlsx` in the project folder.
2. In the notebook, update the file path in the first cell to match:
   ```python
   df = pd.read_excel('Student Dataset.xlsx')
   ```
3. Launch the notebook and run all cells in order:
   ```bash
   jupyter notebook PYTHON_PROJECT.ipynb
   ```

## Project structure

```
.
├── PYTHON_PROJECT.ipynb   # main analysis notebook
├── Student Dataset.xlsx   # input data (add your own)
└── README.md
```

## Tech stack

Python · Pandas · Matplotlib · Jupyter Notebook

