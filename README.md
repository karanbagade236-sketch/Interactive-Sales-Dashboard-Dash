# Interactive Sales Dashboard Using Dash

## Project Overview

This project demonstrates an interactive sales dashboard developed using Python, Dash, Pandas, and Plotly Express.

The dashboard provides visual insights into sales performance through interactive filters and dynamic visualizations.

## Features

- Interactive category selection using a dropdown.
- Interactive region selection using a multi-select dropdown.
- Monthly sales trend visualization using a line chart.
- Regional sales comparison using a bar chart.
- Dynamic chart updates based on selected filters.
- Data processing and analysis using Pandas.

## Technologies Used

- Python
- Pandas
- Plotly Express
- Dash
- Google Colab

## Dataset

The project uses `sales.csv`, which contains sales records with the following columns:

- Order Date
- Category
- Region
- Sales

## Visualizations

### 1. Monthly Sales Trend
A line chart displaying monthly sales based on the selected product category and region.

### 2. Sales by Region
A bar chart comparing sales performance across different regions.

## How to Run

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install dash pandas plotly
```

3. Make sure `sales.csv` is in the same folder as the Python program.
4. Run the Python program:

```bash
python sales_dashboard.py
```

5. Open the local Dash URL displayed in the terminal.

## Project Files

- `sales_dashboard.ipynb` – Google Colab notebook containing the source code.
- `sales.csv` – Dataset.
- `dashboard_output.png` – Dashboard output screenshot.
- `README.md` – Project documentation.

## Author

Developed as a Python Data Visualization project using Dash.

## License

This project is available for educational and learning purposes.
