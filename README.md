# Airbnb Clustering Project

This project performs clustering analysis on Airbnb data using K-Means clustering. It explores patterns in listings to identify distinct groups or categories of Airbnb properties.

## Project Structure

- `Kmeans_final.ipynb`: The main Jupyter Notebook containing the data analysis, clustering logic, and visualizations.
- `requirements.txt`: List of Python dependencies required to run the notebook.

## Installation

1.  Clone this repository:
    ```bash
    git clone <repository-url>
    cd <repository-folder>
    ```

2.  (Optional) Create a virtual environment:
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

3.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  Start the Jupyter Notebook server:
    ```bash
    jupyter notebook
    ```

2.  Open `Kmeans_final.ipynb` in your browser and run the cells to reproduce the analysis.

## Analysis Overview

The notebook covers:
- Data Preprocessing: Cleaning and preparing the Airbnb dataset.
- Feature Engineering: Selecting and transforming relevant features.
- Clustering: Applying K-Means algorithm to group listings.
- Visualization: Visualizing clusters using maps (Folium) and charts (Matplotlib/Seaborn).
