# Python Data Quality Profiler

A reproducible command-line tool that profiles a CSV before analysis. It reports dataset dimensions, duplicate rows, fully empty rows, missingness, unique values, inferred data types, and numeric summaries, then exports a machine-readable JSON report.

## Why this project

Data quality checks are an essential first step in analytics and machine learning. This project demonstrates Python, Pandas, defensive input handling, command-line design, JSON reporting, and unit testing.

## Features

- CSV loading with clear errors for missing or unreadable input
- Dataset row and column counts
- Duplicate and fully empty row counts
- Per-column inferred data type, missing count and percentage
- Unique-value counts and up to five example values
- Numeric minimum, maximum, mean, and median
- JSON output for downstream automation
- Unit tests for core behaviour

## Quick start

Python 3.10+ is recommended.

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python src/profiler.py data/customers_sample.csv --output reports/profile.json
python -m unittest discover -s tests -v
```

The generated report is written to `reports/profile.json`. The output directory is created automatically.

## Example dataset

`data/customers_sample.csv` is a tiny, explicitly synthetic dataset created for demonstrating the profiler. It contains missing values and an intentional duplicate row. It is not real customer data and must not be used to draw business conclusions.

## JSON report structure

- `dataset`: row count, column count, duplicate-row count, and fully empty-row count
- `columns`: inferred type, missing count/percentage, unique count, example values, and numeric summary when applicable

## Data and licensing

The checked-in `data/customers_sample.csv` file is synthetic and is used only for deterministic examples and unit tests. It is not real customer data.

### Selected real-world validation dataset

The real-data validation dataset is the Palmer Penguins dataset, collected by Dr. Kristen Gorman and the Palmer Station Long Term Ecological Research (LTER) Program. The checked-in `data/penguins.csv` contains 344 observations and eight fields across three species and three islands. Direct inspection of the committed CSV confirmed the species counts: Adelie 152, Gentoo 124, and Chinstrap 68. Missing values are represented as `NA`: bill length 2, bill depth 2, flipper length 2, body mass 2, and sex 11; the other three columns have no missing values. No exact duplicate rows were found in the checked-in file.

- **Canonical project documentation:** https://allisonhorst.github.io/palmerpenguins/
- **Source CSV:** https://raw.githubusercontent.com/allisonhorst/palmerpenguins/main/inst/extdata/penguins.csv
- **Source repository:** https://github.com/allisonhorst/palmerpenguins
- **Licence:** CC0, subject to the Palmer Station LTER and US LTER data-access policies. The dataset documentation asks users publishing work based on these data to contact Dr. Kristen Gorman; follow that request before publication.
- **Citation:** Horst, A. M., Hill, A. P., & Gorman, K. B. (2020). *palmerpenguins: Palmer Archipelago (Antarctica) penguin data*. R package version 0.1.0. https://doi.org/10.5281/zenodo.3960218
- **Access method:** The original CSV was downloaded from the raw GitHub URL above and committed as `data/penguins.csv`. The committed file was inspected for its dimensions, category counts, missing values, and exact duplicate rows.

The dataset has been integrated and its basic file-level integrity has been checked. The profiler's end-to-end real-data run and saved visualizations are still pending; the descriptive counts above are direct CSV inspection results, not outputs from the profiler.

## Limitations

- CSV type inference depends on Pandas and may not match a formal data dictionary.
- The profiler reads the full CSV into memory; it is intended for small and medium files, not distributed-scale data.
- It does not infer business rules, validate personally identifiable information, or determine whether a value is semantically correct.
- Missingness percentages are descriptive and do not establish why values are missing.

## Validation

GitHub Actions runs the unit test suite on pushes and pull requests. The test suite can also be run locally with the command above.

## Project status

Core profiling, JSON reporting, synthetic example data, and unit tests are included. Validation status is visible in the repository's Actions tab.
