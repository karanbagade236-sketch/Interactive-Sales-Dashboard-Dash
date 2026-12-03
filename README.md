# 📊 Interactive Sales Dashboard Using Dash

## 📌 Project Overview

This project demonstrates an interactive sales dashboard developed using Python, Dash, Pandas, and Plotly Express.

The dashboard provides visual insights into sales performance through interactive filters and dynamic visualizations. Users can explore monthly sales trends and compare sales performance across different regions by selecting product categories and regions.

## ✨ Features

- Interactive category selection using a dropdown.
- Interactive region selection using a multi-select dropdown.
- Monthly sales trend visualization using a line chart.
- Regional sales comparison using a bar chart.
- Dynamic chart updates based on selected filters.
- Data processing and analysis using Pandas.
- Exported visualizations in PNG format.

## 🛠️ Technologies Used

- Python
- Pandas
- Plotly Express
- Dash
- Kaleido
- Google Colab

## 📁 Project Structure

```text
Interactive-Sales-Dashboard-Dash/
│
├── sales_dashboard.ipynb
├── sales_dashboard.py
├── sales.csv
├── dashboard_output.png
├── region_output.png
└── README.md
```

## 📂 Dataset

The project uses `sales.csv`, which contains sales records with the following attributes:

- Order Date
- Category
- Region
- Sales

## 📈 Dashboard Visualizations

### 1. Monthly Sales Trend

A line chart displaying monthly sales trends based on the selected product category and region.

![Monthly Sales Dashboard](dashboard_output.png)

### 2. Sales by Region

A bar chart comparing sales performance across different geographical regions.

![Regional Sales Dashboard](region_output.png)

## ⚙️ Installation

Install the required Python libraries:

```bash
pip install dash pandas plotly kaleido
```

## ▶️ How to Run

1. Clone or download this repository.
2. Make sure `sales.csv` is in the same directory as the Python program.
3. Install the required libraries.
4. Run the Python application:

```bash
python sales_dashboard.py
```

5. Open the local Dash URL displayed in the terminal (usually http://127.0.0.1:8050).
6. Use the Category and Region dropdowns to interact with the dashboard.

## 🎯 Project Objective

The main objective of this project is to develop an interactive dashboard that helps users understand sales performance through data visualization and dynamic filtering.

## 👨‍💻 Author

**Karan N B**

Computer Science and Engineering Student

## 📜 License

This project is intended for educational and learning purposes.
