<h1 align="center">AutoEDA-Tool</h1>

<p align="center">
  <strong>Interactive R Shiny application for focused exploratory data analysis</strong><br>
  Upload any CSV dataset, select EDA tasks, inspect summary statistics, visualize distributions and feature relationships, flag IQR-based outliers, review column data types, and compute pairwise Pearson correlations.
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-working%20prototype-blue">
  <img alt="Language" src="https://img.shields.io/badge/language-R-276DC3">
  <img alt="Framework" src="https://img.shields.io/badge/framework-Shiny-informational">
  <img alt="Visualization" src="https://img.shields.io/badge/visualization-ggplot2-orange">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#what-this-repo-contains">Contents</a> ·
  <a href="#implemented-modules">Modules</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#trust-boundaries--known-limitations">Limitations</a> ·
  <a href="#local-run">Local Run</a>
</p>

---

## Overview

**AutoEDA-Tool** is a self-contained, single-file R Shiny prototype (`script.R`) built for transparent, interactive exploratory data analysis.

A user uploads a `.csv` file, selects one or more EDA tasks from the sidebar, and launches the analysis session. The server dynamically renders only the requested panels and runs every computation in-memory inside the Shiny session — with no external database, API, or hidden backend service.

```text
Upload CSV file (.csv)
  ↓
Select EDA tasks (sidebar checkboxes)
  ↓
Click "START ANALYSIS" → read.csv()
  ↓
Dynamically render selected analysis sections
  ↓
Choose columns & trigger plots / summary / outlier / correlation actions
  ↓
Click "RELOAD ANALYSIS" to reset session
```

---

## What This Repo Contains

| File | Purpose |
|---|---|
| `script.R` | Complete Shiny application (570 lines): 6 EDA helper functions, embedded responsive CSS UI, dynamic server logic, and `shinyApp(ui, server)` entrypoint. |
| `data.csv` | Included sample weather dataset (4,001 rows, 5 columns: `Temperature`, `Humidity`, `Air_Pressure`, `Wind_Speed`, `Weather_Condition`) for immediate testing. |
| `distribution.jpg` | Example distribution visualization image asset. |
| `LICENSE` | MIT License (Copyright 2025 Ajay Soni). |
| `README.md` | Project documentation. |

---

## Implemented Modules

| Sidebar Task Option | Helper / Renderer | Output |
|---|---|---|
| `Plotting (Necessary)` *(selected by default)* | Base-R `hist(..., breaks=20)` & `plot(..., pch=19)` | Side-by-side histogram and 2-variable scatter plot. |
| `Summarizing Data` | `summary_fn(data, selected_features)` | Table with `Feature`, `Min`, `Median`, `Mean`, `Max`, `StdDev`, `Variance`, and `MissingValues`. |
| `Identifying Outliers` | `total_outlier(data, feature)` & `outlier_fn(data, feature)` | 1.5 × IQR outlier count plus a `ggplot2` boxplot with red highlighted outliers. |
| `Data Types` | `data_fn(data)` | Table mapping every column name to its R `class()`. |
| `Correlation Analysis` | `correlation_fn(data, feature1, feature2)` | Pairwise Pearson correlation table via `cor(..., use="complete.obs")`. |
| `Data Distributions` | `dist_fn(data, feature)` | `ggplot2` density plot (`geom_density(alpha=0.5, fill="blue")`). |

---

## Features

| Area | Current Implementation |
|---|---|
| CSV ingestion | Shiny `fileInput` restricted to `.csv` files, loaded via `read.csv(input$CSV$datapath)`. |
| Dynamic task UI | Checkbox group controls which analysis cards are rendered after clicking `START ANALYSIS`. |
| Summary statistics | Computes `Min`, `Median`, `Mean`, `Max`, `StdDev`, `Variance` (for numeric columns, `NA` otherwise) and `MissingValues` (for all columns). |
| Base-R visualizations | Histogram (`breaks=20`, skyblue) and scatter plot (`pch=19`, darkgreen) for user-selected columns. |
| Outlier detection | Standard Tukey fence (`Q1 - 1.5*IQR` / `Q3 + 1.5*IQR`, `na.rm=TRUE`) paired with a styled `ggplot2` boxplot. |
| Data-type inspection | Automatically lists every column name and its R class immediately after analysis starts. |
| Pairwise correlation | Computes Pearson correlation across complete observation pairs (`use="complete.obs"`). |
| Density estimation | Smooth kernel density plot rendered with `ggplot2::geom_density`. |
| Session reset | `RELOAD ANALYSIS` triggers `session$reload()` for a clean state. |
| Embedded styling | Custom gradient theme, card-based layout, hover transitions, and styled action buttons defined inline via `tags$style`. |

---

## User Flow

```text
Open Shiny app (shiny::runApp("script.R"))
  ↓
Upload CSV (e.g., included data.csv)
  ↓
Check desired EDA tasks in sidebar
  ↓
Click "START ANALYSIS"
  ↓
Inspect Data Types / pick columns for Histogram, Scatter, Summary, Outliers, Correlation, Distribution
  ↓
Review tables & plots
  ↓
Click "RELOAD ANALYSIS" to start over with another file or task selection
```

---

## Sample Dataset (`data.csv`)

The included `data.csv` file contains **4,001 observations** across 5 weather-related columns for quick testing:

| Column | Type | Example Values |
|---|---|---|
| `Temperature` | Numeric | `25.07`, `29.62`, `7.83`, `15.87` |
| `Humidity` | Numeric | `10.01`, `76.66`, `69.0`, `79.7` |
| `Air_Pressure` | Numeric | `998.89`, `988.91`, `952.23`, `972.47` |
| `Wind_Speed` | Numeric | `0.44`, `1.22`, `36.7`, `18.17` |
| `Weather_Condition` | Categorical | `Sunny`, `Rainy`, `Stormy`, `Cloudy`, `Partly Cloudy` |

---

## Architecture

```mermaid
flowchart TD
  CSV["User CSV Upload (fileInput)"] --> LOAD["read.csv(input$CSV$datapath)"]
  TASKS["Checkbox Task Selection"] --> START["START ANALYSIS Event"]
  LOAD --> START

  START --> UI_DYN["Dynamic Task Cards (renderUI)"]
  UI_DYN --> PLOT["Base R: hist() & plot()"]
  UI_DYN --> SUM["summary_fn()"]
  UI_DYN --> OUT["total_outlier() & outlier_fn() (ggplot2)"]
  UI_DYN --> TYPES["data_fn()"]
  UI_DYN --> CORR["correlation_fn()"]
  UI_DYN --> DIST["dist_fn() (ggplot2)"]

  RELOAD["RELOAD ANALYSIS"] --> RESET["session$reload()"]
```

---

## Trust Boundaries & Known Limitations

1. **Numeric column assumptions** — `summary_fn()` safely returns `NA` for non-numeric columns, while `hist()`, `plot()`, `total_outlier()`, `outlier_fn()`, `correlation_fn()`, and `dist_fn()` expect numeric inputs; selecting a categorical column such as `Weather_Condition` will raise an R runtime error.
2. **Repeated `observeEvent` registration** — nested `observeEvent` handlers are registered inside `observeEvent(input$start, ...)`; clicking `START ANALYSIS` multiple times without clicking `RELOAD ANALYSIS` can attach duplicate observers.
3. **IQR heuristic boundary** — `Q1 - 1.5*IQR` / `Q3 + 1.5*IQR` flags extreme values statistically; it does not prove that a reading is corrupted or erroneous.
4. **Correlation scope** — `cor()` computes linear Pearson correlation only; it does not capture non-linear relationships or imply causation.
5. **No export or tests** — there is no downloadable HTML/PDF profiling report, no automated test suite, and no `renv.lock` dependency lockfile.
6. **Single-file layout** — all UI, CSS, helpers, and server logic reside in `script.R`.

---

## Structure

```text
AutoEDA-Tool/
├── data.csv          # Sample weather dataset (4,001 rows, 5 columns)
├── distribution.jpg  # Example visual asset
├── LICENSE           # MIT License (Copyright 2025 Ajay Soni)
├── README.md         # Project documentation
└── script.R          # Complete R Shiny application (570 lines)
```

---

## Local Run

### 1. Install R packages

```r
install.packages(c("shiny", "ggplot2"))
```

### 2. Launch the app

```r
shiny::runApp("script.R")
```

You can also open `script.R` in **RStudio** and click **Run App**.

---

## Validation & Maturity

AutoEDA-Tool is a **working educational prototype** built for rapid, inspectable exploratory analysis on small-to-medium CSV files. It has no external backend dependencies, no database, and no automated test/CI harness.

---

## Important Notes

- Use numeric columns for histograms, scatter plots, outlier detection, correlations, and density plots (for example, `Temperature`, `Humidity`, `Air_Pressure`, and `Wind_Speed` in `data.csv`).
- Click `RELOAD ANALYSIS` before re-running with a different CSV file or task list to ensure a clean Shiny session.
- Summary statistics and plots describe only the uploaded sample.

---

## License

Released under the [MIT License](LICENSE) — Copyright (c) 2025 Ajay Soni.
