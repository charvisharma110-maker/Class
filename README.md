# CO₂ Emissions Analysis 🌍

This project analyzes global CO₂ emissions using Python and Jupyter Notebook. It demonstrates basic data analysis, visualization, and GitHub version control.


📊 Sample Code for co2_analysis.ipynb
# Import libraries
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Load data
df = pd.read_csv('../data/emissions.csv')

# Preview
df.head()
