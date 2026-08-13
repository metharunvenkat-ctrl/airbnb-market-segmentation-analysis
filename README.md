# Airbnb Market Segmentation & Clustering Analysis

This repository contains an end-to-end data analysis and machine learning project focused on market segmentation of Airbnb listings using K-Means clustering. The analysis explores key spatial and numerical features across property listings to identify distinct market segments, customer personas, and pricing dynamics.

## 📁 Repository Structure

```
airbnb-market-segmentation-analysis/
├── data/
│   └── airbnb.csv             # Primary dataset containing Airbnb listing details
├── notebook/
│   └── Kmeans_final.ipynb     # Interactive Jupyter notebook for EDA, clustering, & geospatial analysis
├── .gitattributes             # Git attributes file forcing Python classification for notebooks
├── .gitignore                # Standard Python/Jupyter gitignore rules
├── README.md                  # Project documentation
└── requirements.txt           # Python dependencies needed for execution
```

## 🛠️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/metharunvenkat-ctrl/airbnb-market-segmentation-analysis.git
   cd airbnb-market-segmentation-analysis
   ```

2. **Create and activate a virtual environment (optional but recommended):**
   ```bash
   # On macOS/Linux
   python3 -m venv venv
   source venv/bin/activate

   # On Windows
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## 🚀 Execution & Usage

1. Launch Jupyter Notebook server:
   ```bash
   jupyter notebook
   ```
2. Navigate to `notebook/Kmeans_final.ipynb` and execute the notebook cells to reproduce the exploratory data analysis, K-Means clustering model evaluation, and cluster visual maps.

## 📊 Key Highlights & Analysis Pipeline

- **Data Preprocessing & Cleaning**: Handling missing values, feature selection, and data standardisation.
- **Feature Engineering & Selection**: Identifying key attributes (price, location, availability, minimum nights, etc.) for segmentation.
- **Clustering Analysis**: Applying K-Means algorithm, evaluating optimal clusters (Elbow Method & Silhouette Scores).
- **Geospatial & Feature Visualization**: Mapping listing distributions and cluster profiles using Folium, Matplotlib, and Seaborn.
