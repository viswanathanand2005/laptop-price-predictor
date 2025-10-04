# Laptop Price Predictor 💻

## Overview

This project aims to predict the price of laptops based on their various hardware and software specifications. The process involves comprehensive data cleaning, exploratory data analysis (EDA), and extensive feature engineering to prepare the dataset for machine learning modeling.

The primary dataset used is `laptop_data.csv`, which contains details on over 1300 laptops from various manufacturers.

---

## 🚀 Features

-   **Data Cleaning:** Handles inconsistent data types and cleans columns like `Ram` and `Weight`.
-   **Exploratory Data Analysis (EDA):** Visualizes the relationships between laptop features and price to gain insights.
-   **Feature Engineering:** Creates new, meaningful features from existing data, such as:
    -   `Touchscreen` and `IPS` panel flags from the `ScreenResolution` column.
    -   Pixels Per Inch (`PPI`) for screen quality assessment.
    -   Categorization of `CPU`, `GPU`, and `Operating System`.
    -   Parsing the complex `Memory` column into distinct storage types (`SSD`, `HDD`, `Hybrid`, `Flash Storage`).
-   **Model Preparation:** The cleaned and engineered dataset is made ready for training regression models.

---

## 🛠️ How to Run

1.  **Clone the repository:**
    ```bash
    git clone [https://your-repository-url.com/](https://your-repository-url.com/)
    cd laptop-price-predictor
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Launch Jupyter Notebook:**
    ```bash
    jupyter notebook
    ```
    Now, you can open and run the `predictor.ipynb` notebook to see the complete analysis and prediction workflow.

---

## 📂 File Structure

```
.
├── laptop_data.csv        # The raw dataset
├── predictor.ipynb        # Jupyter Notebook with all the analysis and code
├── requirements.txt       # Project dependencies
└── README.md              # Project documentation
```