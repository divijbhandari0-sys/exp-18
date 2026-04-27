Divij Bhandari 25070123160

Aim: To study and implement Statistical and Specialized Data Visualization Techniques using Python.

THEORY

Introduction to Statistical and Specialized Visualizations
While basic charts such as line plots, bar charts, histograms, and scatter plots are used for general data exploration, statistical and specialized visualizations provide deeper analytical insights. They help reveal distribution spread, outliers, correlations between multiple variables, and proportional breakdowns that simpler charts cannot express. Python's Matplotlib and Seaborn libraries together provide a comprehensive suite for these advanced chart types.

Libraries imported for this experiment: import matplotlib.pyplot as plt import numpy as np import pandas as pd import seaborn as sns

Dataset Creation

np.random.seed(0) df = pd.DataFrame({ 'Category': ['A', 'B', 'C', 'D', 'E'], 'Values': [0, 70, 30, 90, 60], 'Sales': np.random.randint(100, 500, 5), 'Profit': np.random.randint(10, 100, 5) })

np.random.seed(0): Sets the random seed to 0, ensuring that every run of the notebook produces the same random values. This makes the experiment reproducible — a requirement for academic and scientific work.
np.random.randint(100, 500, 5): Generates 5 random integers in the range [100, 500), used as the Sales column.
np.random.randint(10, 100, 5): Generates 5 random integers in the range [10, 100), used as the Profit column.
The Category column acts as a categorical x-axis label, and Values is a manually assigned numerical column used primarily for area fill charts and proportional (pie/donut) charts.
Area Chart — plt.fill_between()
An area chart is a variation of a line chart where the region between the line and the x-axis is filled with color. It is used to emphasize the magnitude of a value over a range of categories or time. Unlike a line chart that only shows trend direction, the filled area gives a visual impression of volume.

Function and parameter breakdown:

plt.fill_between(x, y): The core command for area charts. x is the sequence of category labels or time values; y is the corresponding numerical values. Matplotlib draws a line connecting the y values and fills the area between this line and y=0.
color='green': Sets the fill color of the area.
alpha=0.25: Controls transparency (0.0 = fully transparent, 1.0 = fully opaque). At 0.25, the area is mostly transparent, which is standard practice to allow gridlines and overlapping areas to remain visible.
plt.title(), plt.xlabel(), plt.ylabel(), plt.show(): Standard Matplotlib utility functions for labeling and rendering the figure.
Double Area Chart — Overlapping fill_between() with sns.set_style()
Multiple area series can be overlaid on the same axes by calling plt.fill_between() multiple times before plt.show(). This is useful for comparing two continuous data series side by side.

Function and parameter breakdown:

sns.set_style("whitegrid"): Applies Seaborn's "whitegrid" aesthetic theme globally to all subsequent Matplotlib and Seaborn plots. This replaces the default grey background with a clean white background and adds subtle horizontal gridlines. Other Seaborn styles include "darkgrid", "white", "dark", and "ticks".
plt.figure(figsize=(7, 4)): Creates a new figure with width=7 inches and height=4 inches.
color='skyblue' and color='orange': Different colors are assigned to each area series to visually distinguish them.
alpha=0.5: At 50% transparency, both overlapping areas remain partially visible, allowing the overlap region to be distinguished from the individual regions.
label='Sales' and label='Profit': Text labels assigned to each fill for use in the legend.
plt.legend(): Renders the legend box using the label= strings from each fill_between() call.
Pie Chart — plt.pie()
A pie chart represents the proportional composition of a whole, dividing a circle into slices where each slice's arc angle is proportional to its corresponding data value. Pie charts are appropriate when displaying part-to-whole relationships across a small number of categories (typically fewer than seven).

Function and parameter breakdown:

plt.pie(values, labels, autopct): The core command.
values (df['Values']): The numerical data determining the size of each slice.
labels=df['Category']: A list of strings labeling each slice.
autopct='%1.2f%%': Automatically computes and displays the percentage for each slice, formatted to 2 decimal places. The format string follows Python's % string formatting convention: %1.2f formats a float with at least 1 digit before the decimal point and exactly 2 digits after; the trailing %% produces a literal percent sign.
Donut Chart — plt.Circle() and fig.gca().add_artist()
A donut chart is structurally identical to a pie chart but with a circular hole cut from the center. This hole reduces visual distortion caused by the circular wedge shape and focuses attention on the arc lengths (which are more perceptually accurate than wedge areas). It also provides space for a central label if needed.

Implementation details:

plt.pie(...): Creates the base pie chart identically to the standard pie chart.
centre_circle = plt.Circle((0, 0), 0.70, fc='white'): Creates a white-filled circle of radius 0.70 centered at the origin (0, 0). The radius of 0.70 means it covers 70% of the pie's radius, creating the donut hole. fc='white' sets the face color to white.
fig = plt.gcf(): plt.gcf() stands for "get current figure" — it retrieves a reference to the currently active Figure object so that artists can be added to it.
fig.gca(): gca() stands for "get current axes" — it retrieves the currently active Axes object within the figure.
fig.gca().add_artist(centre_circle): Adds the white circle as an artist (a drawable object) directly onto the axes, overlaying it on top of the pie to create the donut effect.
autopct='%1.1f%%': Same as the pie chart but formatted to 1 decimal place for a less cluttered display in the donut variant.
Box Plot — sns.boxplot()
A box plot (also called a box-and-whisker plot) is a standardized visualization of the five-number summary of a dataset: minimum, first quartile (Q1), median, third quartile (Q3), and maximum. It is the primary chart type for detecting outliers and understanding distributional spread.

Reading a box plot:

The central box spans from Q1 to Q3, representing the Interquartile Range (IQR = Q3 - Q1), which contains the middle 50% of the data.
A line inside the box marks the median (Q2).
Whiskers extend from the box to the smallest and largest values within 1.5×IQR from Q1 and Q3 respectively. Data points beyond the whiskers are plotted individually as dots and are classified as outliers.
Function and parameter breakdown:

sns.boxplot(x=df['Values']): Seaborn's box plot function. Passing x= creates a horizontal box plot. Passing y= instead creates a vertical box plot. By referencing a single Series, it produces a single box representing the distribution of that variable.
Seaborn automatically computes Q1, Q3, IQR, and outlier boundaries — no manual calculation is required.
Correlation Heatmap — sns.heatmap() and DataFrame.corr()
A heatmap encodes a matrix of numerical values as a grid of colored cells, where cell color intensity represents the magnitude of the value. In the context of data analysis, heatmaps are most commonly applied to correlation matrices to visualize pairwise relationships between numerical variables.

Function and parameter breakdown:

df[['Sales', 'Profit']].corr(): Computes the Pearson correlation coefficient matrix for the selected columns. The result is a square DataFrame where each cell (i, j) contains the correlation between column i and column j. Diagonal values are always 1.0 (a variable is perfectly correlated with itself). Off-diagonal values range from -1.0 (perfect negative correlation) to +1.0 (perfect positive correlation).
sns.heatmap(corr, annot=True, cmap='coolwarm'):
corr: The correlation matrix DataFrame to visualize.
annot=True: Annotates each cell with its numerical correlation value, making the exact coefficient readable without relying solely on color.
cmap='coolwarm': Applies a diverging color palette — blue for negative correlations, white/neutral for near-zero correlations, and red for positive correlations. This is the standard colormap for correlation heatmaps as it intuitively maps direction and magnitude.
A second variant was also implemented without specifying cmap: sns.heatmap(corr, annot=True)

Omitting cmap uses Seaborn's default sequential colormap. The three-column version includes Values, Sales, and Profit, producing a 3×3 correlation matrix instead of 2×2.

Bubble Plot — plt.scatter() with Variable Marker Size
A bubble plot is an extension of a scatter plot where a third numerical variable is encoded as the size (area) of each data point marker. This allows three variables to be visualized simultaneously on a 2D plane: one on the x-axis, one on the y-axis, and one as the bubble size.

Matplotlib implementation:

plt.scatter(x, y, s): The s parameter controls marker size in points².
s=df['Values'] * 10: Each point's size is proportional to its Values entry, scaled by a factor of 10 to make the size differences visually prominent. Without scaling, small Values entries (like 0) would produce invisible dots.
Seaborn implementation:

sns.scatterplot(x='Sales', y='Profit', size='Values', hue='Values', data=df, sizes=(50, 300), palette='viridis'):
size='Values': Maps the Values column to marker size, producing the bubble effect.
hue='Values': Also maps the Values column to color, adding a second encoding of the same variable for emphasis.
sizes=(50, 300): Specifies the minimum and maximum marker sizes in points², linearly scaling the Values range to this visual range.
palette='viridis': Applies the viridis colormap, which transitions from purple (low) through green to yellow (high). Viridis is perceptually uniform and colorblind-friendly.
Seaborn automatically generates a legend showing both the size and color scales.
Comparison of Chart Types Covered
Chart Type	Function Used	Primary Use
Area Chart	plt.fill_between(x, y)	Magnitude and trend over categories
Double Area Chart	Multiple plt.fill_between() calls	Comparing two continuous series
Pie Chart	plt.pie(values, labels, autopct)	Part-to-whole proportional breakdown
Donut Chart	plt.pie() + plt.Circle() overlay	Part-to-whole with reduced distortion
Box Plot	sns.boxplot(x=data)	Distribution spread and outlier detection
Correlation Heatmap	sns.heatmap(df.corr(), annot, cmap)	Pairwise variable correlation matrix
Bubble Plot	plt.scatter(s=) / sns.scatterplot(size=)	Three-variable relationship
Summary of New Functions Introduced in Experiment 18
plt.fill_between(x, y, color, alpha): Fills the area between the line and the x-axis.
sns.set_style(style): Sets the global Seaborn/Matplotlib aesthetic theme.
plt.pie(values, labels, autopct): Creates a proportional pie chart with percentage labels.
plt.Circle((x, y), r, fc): Creates a circle patch at position (x,y) with radius r.
plt.gcf(): Returns the current active Figure object.
fig.gca(): Returns the current active Axes within the figure.
axes.add_artist(artist): Adds a drawable artist object directly to the axes.
sns.boxplot(x= or y=): Renders a box-and-whisker plot with automatic quartile computation and outlier detection.
df.corr(): Computes the Pearson correlation coefficient matrix.
sns.heatmap(data, annot, cmap): Renders a color-encoded matrix heatmap with optional cell annotations and colormap.
s= in plt.scatter(): Controls marker size per data point (bubble encoding).
size=, sizes=, hue= in sns.scatterplot(): Seaborn parameters for bubble size and color encoding.
CONCLUSION

Statistical and Specialized Data Visualization Techniques using Python's Matplotlib and Seaborn libraries were successfully studied and implemented. Area charts, pie and donut charts, box plots, correlation heatmaps, and bubble plots were demonstrated on a randomly generated DataFrame, and their underlying functions and parameters were analyzed in detail.
