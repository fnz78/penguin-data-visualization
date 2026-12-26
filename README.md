# Palmer Penguins: Data Visualization with Matplotlib & Seaborn

Telling the story of 344 penguins from three species through bar charts, scatter plots,
histograms, box plots and correlation heatmaps with a custom colour palette.

**Author:** K N Farhan Nazim

## Project structure
    penguin-data-visualization/
    ├── data/                          # penguins_size.csv, penguins_lter.csv
    ├── images/                        # charts saved by the notebook
    ├── penguin_visualization.ipynb    # code and outputs
    ├── requirements.txt
    └── README.md

## Run
    pip install -r requirements.txt
    jupyter notebook penguin_visualization.ipynb

## Data cleaning
- `NA` and `.` are read as missing values.
- 2 rows with no body measurements are dropped, leaving 342.
- Rows missing only `sex` are kept and labelled `UNKNOWN`.

## Key findings
- Gentoo penguins average about 5,076 g, against about 3,700 g for Adelie and Chinstrap.
- Flipper length and body mass have the strongest correlation (0.87).
- Bill length and depth correlate negatively overall (-0.24) but positively within each species (0.39 to 0.65): Simpson's paradox.
- Adelie is the only species found on all three islands.
- Chinstrap penguins have the highest average carbon and nitrogen isotope values.

## Charts
![Species by island](images/02_species_by_island.png)
![Flipper length vs body mass](images/03_flipper_vs_mass.png)
![Bill length vs depth](images/04_culmen_length_vs_depth.png)
![Correlation heatmap](images/07_correlation_heatmap.png)
![Isotope signatures](images/10_isotope_signatures.png)

## Data source
Palmer Archipelago (Antarctica) penguin data, collected by Dr. Kristen Gorman and the
Palmer Station Long Term Ecological Research (LTER) program.
