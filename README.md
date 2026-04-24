# Experiment 18: Exploring Statistical and Specialized Data Visualization Techniques

**Author:** Riya Latkar 
**PRN:** 25070123092

---

## AIM
To study and implement advanced data visualization techniques using Matplotlib and Seaborn, focusing on statistical distributions, categorical comparisons, and multivariate data relationships.

---

## Theory & Command Reference

### 1. Library Initialization
This experiment utilizes the standard Python data science stack for plotting and data generation.
* `import matplotlib.pyplot as plt`: Core plotting engine.
* `import seaborn as sns`: Statistical data visualization library built on top of Matplotlib.
* `import numpy as np`, `import pandas as pd`: For data generation and manipulation.
* `sns.set_theme(style="whitegrid")`: Sets the aesthetic parameters for the plots.

### 2. Statistical Distribution Plots
Used to visualize the frequency and density of data points.
* `sns.histplot(data, bins=n, kde=True)`: Creates a histogram to show the distribution of a single variable. The `kde=True` (Kernel Density Estimate) adds a smooth curve over the bars.
* `sns.kdeplot(data, fill=True)`: Visualizes the probability density of a continuous variable.
* `sns.rugplot(data)`: Draws small vertical lines along an axis to show every individual data point location.

### 3. Categorical & Comparative Plots
Used to compare distributions across different categories.
* `sns.boxplot(x='Category', y='Value', data=df)`: Displays the five-number summary (min, Q1, median, Q3, max) and identifies outliers.
* `sns.violinplot(x='Category', y='Value', data=df)`: Combines a box plot with a KDE, showing the density of the data at different values.
* `sns.barplot(x='Category', y='Value', data=df)`: Represents an estimate of central tendency (mean) with error bars showing confidence intervals.

### 4. Specialized Multivariate Plots
Used to view data from different perspectives and dimensions.
* `plt.pie(sizes, labels=labels, autopct='%1.1f%%')`: Visualizes proportions of a whole.
* **Radar (Spider) Chart:** Uses `plt.subplot(polar=True)` and `ax.fill()` to plot multiple variables on a circular axis, useful for performance comparisons.
* **Treemap:** Uses `squarify.plot(sizes=sizes, label=labels)` to display hierarchical data using nested rectangles.

### 5. Relational & Matrix Plots
Used to identify correlations and patterns between multiple variables.
* `sns.scatterplot(x='X', y='Y', hue='Category', data=df)`: Shows the relationship between two variables, using color (`hue`) to distinguish categories.
* `sns.pairplot(df)`: Creates a grid of scatter plots for every numerical pair in a dataset, providing a high-level overview of correlations.
* `sns.heatmap(data.corr(), annot=True, cmap='coolwarm')`: Visualizes a correlation matrix, where the color intensity and numerical labels (`annot`) indicate the strength of relationship between variables.

---

##  Conclusion
In this experiment, we successfully explored a wide variety of visualization techniques to interpret complex datasets. We implemented foundational statistical plots like histograms and KDEs to understand data distribution, and used comparative plots like box and violin plots to analyze category-wise variations. Furthermore, we utilized multivariate tools like heatmaps and pair plots to uncover hidden correlations between variables. By mastering these specialized charts, we can effectively communicate data insights and identify trends that are not immediately obvious in raw tabular data.
