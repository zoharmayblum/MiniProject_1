# Mini-Project 1: From Data Generation to Scientific Analysis

Course: Neuroscience Data Analysis with Python

## Project overview

This project consists of two Jupyter notebooks combining data analysis, visualization, validation, and scientific interpretation.

### Q1: Modeling and Analyzing Neural Spike Patterns

Three neural firing patterns (regular, irregular, and bursting) are simulated over five seconds. The analysis compares raster plots, firing rates, inter-spike intervals (ISIs), and the coefficient of variation (CV). Model assumptions are tested through temporal, statistical, and edge-case checks. Additional realizations are used to evaluate the variability and stability of the firing patterns.

### Q2: Exploratory Data Analysis

The course-provided laptop dataset is inspected and cleaned. The analysis examines the relationships between laptop price and RAM, storage type, and manufacturer. Price differences between SSD and HDD laptops are also examined within selected RAM groups. Potential outliers are identified using the IQR method, and sensitivity analysis evaluates the effect of excluding price and RAM outliers.

## Repository structure

```text
MiniProject_1/
├── README.md
├── requirements.txt
├── Q1_neural_spikes.ipynb
├── Q2_laptop_analysis.ipynb
├── AI_USAGE.md
├── laptop-price-dataset.csv
├── figures/
└── ai_usage_evidence/
```

## How to run

1. Download or clone the repository.
2. Ensure that Python is installed (verified with Python 3.13.5).
3. Open a terminal in the project directory and install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Make sure `laptop-price-dataset.csv` is located in the same directory as the notebooks. Use the original course-provided dataset if it is not included in the repository.
5. From the project directory, start Jupyter Notebook with `python -m notebook`. Open each notebook and run all cells in order, starting with a fresh kernel. Alternatively, use Google Colab: upload the CSV to the runtime working directory before running Q2.
6. The notebooks generate and save their figures in the `figures/` directory. The submitted figures are also included. The folder `ai_usage_evidence/` contains screenshots referenced by the Hebrew AI usage documentation.

## Reproducibility and interpretation

Q1 uses specified random seeds to make stochastic simulations reproducible. Q2 preserves the original dataset and uses separate filtered datasets for sensitivity analysis. The findings are interpreted in light of the modeling assumptions and the limitations of the dataset. Associations in Q2 do not establish causality.

## AI assistance

The use of AI tools, verification procedures, and decisions concerning AI-generated suggestions are documented in [AI_USAGE.md](AI_USAGE.md).
