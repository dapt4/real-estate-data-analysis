# Real Estate Data Analysis — Valladolid

An exploratory data analysis project focused on residential property listings in Valladolid, Spain, using Python and Pandas.

The project explores the process of inspecting, cleaning, transforming and analyzing real estate data, starting with the preparation of a raw dataset and an initial analysis of publication trends.

## Dataset

The notebook works with a dataset containing 1,000 property listings and the following fields:

| Column | Description |
|---|---|
| `id_anuncio` | Listing identifier |
| `barrio` | Neighborhood |
| `precio` | Property price |
| `metros_cuadrados` | Surface area in square meters |
| `habitaciones` | Number of rooms |
| `banos` | Number of bathrooms |
| `planta` | Floor level |
| `ascensor` | Elevator availability |
| `garaje` | Garage availability |
| `estado` | Property condition |
| `anio_construccion` | Construction year |
| `fecha_publicacion` | Listing publication date |

The source CSV file is named `pisos_valladolid.csv` and is expected to be available in the project root directory.

## Current Work

### Data inspection and cleaning

- Initial dataset inspection using `info()`, `describe()` and exploratory queries.
- Standardization of neighborhood names and categorical text.
- Normalization of price values into integers.
- Conversion of elevator and garage availability into nullable Boolean values.
- Conversion of construction years into nullable integers.
- Parsing publication dates into datetime values, preserving the original date strings.
- Removal of exact duplicate rows.
- Basic validation of listing identifiers.
- Preservation of missing values rather than replacing them with assumed values.

After removing exact duplicates, the dataset contains **982 records**.

### Initial analysis

The first analytical question explores how the number of published listings changes over time.

- Grouping listings by publication month.
- Counting publications per month.
- Sorting monthly results by frequency.
- Visualizing publication counts with Matplotlib.

In the current dataset, February 2026 has the highest number of publications (93), followed by December 2025 (90).

This analysis describes publication activity, not housing demand or completed property sales.

## Technologies

- Python 3.14+
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Poetry

## Project Structure

```text
real-estate-data-analysis/
├── pisos.ipynb
├── pyproject.toml
├── poetry.lock
├── .gitignore
└── README.md
```

## Getting Started

### Requirements

- Python 3.14 or later
- Poetry

### Installation

Clone the repository:

```bash
git clone https://github.com/dapt4/real-estate-data-analysis.git
cd real-estate-data-analysis
```

Install the project dependencies:

```bash
poetry install
```

Make sure `pisos_valladolid.csv` is available in the project root directory.

### Run the notebook

```bash
poetry run jupyter notebook
```

Open `pisos.ipynb` to explore the analysis.

## Project Status

Work in progress.

This repository is a practical project for developing data analysis skills, with an emphasis on understanding data structures, cleaning real-world datasets and progressively applying exploratory data analysis techniques.
