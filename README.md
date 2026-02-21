# 📊 Data Analyst AI — No-Code Platform

A powerful, no-code data analysis platform built with **Streamlit**. Upload any CSV or Excel file and let AI handle cleaning, visualization, and reporting — designed for both technical and non-technical users.

---

## ✨ Features

### 📁 Smart Data Loading
- **Auto delimiter detection** — handles CSV files with semicolons, tabs, pipes, or any separator
- **Auto encoding detection** — works with UTF-8, Latin-1, Windows-1252, and other encodings
- **Excel support** — `.xlsx` and `.xls` files

### 🔍 Data Preview
- Quick metrics: rows, columns, duplicates, missing cells
- Searchable column list
- Type badges for each column
- Statistical summary & missing values heatmap

### 🔬 Data Profiling
- One-click deep analysis of every column
- Per-column stats: nulls, uniques, min/max/mean
- Distribution charts for numeric columns
- Value frequency bars for categorical columns
- Correlation matrix heatmap
- Outlier detection using IQR method

### 🧹 Data Cleaning
- **AI-powered suggestions** via Groq LLM
- Quick actions: drop duplicates, drop null rows, fill medians
- Custom null value filling per column
- String cleaning: trim, lowercase, uppercase
- Drop columns with safety guardrails
- **Undo support** (up to 10 steps)

### 🔄 Transform
- ✏️ **Rename columns**
- 🔀 **Change column types** (string, float, int, category, datetime)
- ➕ **Calculated columns** (arithmetic + concatenation)
- 🔗 **Merge columns** — combine multiple columns with custom separator
- ✂️ **Split columns** — split text by delimiter into new columns
- 📅 **Date parsing** — extract year, month, day, day of week, hour, quarter, week number
- 📊 **Bin numeric columns** into groups
- 🔃 **Sort data**
- ↔️ **Reorder columns**

### 📈 Smart EDA
- AI picks the most insightful charts for your data
- Supports: histogram, bar, scatter, box, heatmap, line, pie
- 📌 **Pin insights** to include in reports

### 📊 Chart Builder
- Visual, no-code chart creator
- Choose chart type, columns, and title
- Download charts as PNG
- AI explains what the chart shows
- Save charts for reports

### 🔎 Filter & Slice
- Numeric range sliders
- Categorical multi-select
- Date range filters
- Full-text search
- Apply filters or download filtered CSV

### 💬 Ask AI
- Chat with your data using natural language
- AI generates and executes Python code in a sandboxed environment
- Quick question buttons: Summarize, Trends, Compare, Issues
- Show/hide code toggle for technical users
- 📌 **Pin insights** to include in reports

### 📝 AI Report
- AI-generated narrative report with interleaved charts
- Includes your custom Chart Builder charts
- Non-technical language
- Downloadable as Markdown

### 📥 Export Center
- **CSV** download
- **Excel (.xlsx)** download
- **JSON** download
- **SQL CREATE TABLE** statement generation
- Summary chart generation & download
- Full AI report generation
- 📌 **Pinned insights** management

### 🌙 Dark / Light Theme
- Toggle between dark and light themes in the sidebar
- Custom-styled sidebar, metrics, expanders, and badges

### 📋 Change Log
- Every data transformation is logged with timestamp
- Viewable in the sidebar as a collapsible list
- Acts as an audit trail for your analysis

---

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- pip

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd company_shitz

# Install dependencies
pip install -r requirments.txt

# Run the app
streamlit run main.py
```

### API Key Setup

The platform uses **Groq** for AI features (cleaning suggestions, EDA, Ask AI, reports).

1. Get a free API key at [console.groq.com](https://console.groq.com)
2. Either:
   - Enter it in the sidebar when the app runs, or
   - Create a `.env` file: `GROQ_API_KEY=your_key_here`

> **Note:** Basic features (preview, profiling, cleaning, transform, filter, export) work without an API key. Only AI-powered features need it.

---

## 📂 Project Structure

```
company_shitz/
├── main.py                         # Streamlit entry point
├── requirments.txt                 # Python dependencies
├── .env                            # API keys (optional)
├── app/
│   └── python_files/
│       ├── __init__.py
│       ├── config.py               # Page config & dark/light CSS themes
│       ├── data_loader.py          # Smart CSV/Excel loader with encoding detection
│       ├── groq_utils.py           # Groq API helper with error handling
│       ├── tab_preview.py          # 🔍 Dataset preview tab
│       ├── tab_profiling.py        # 🔬 Data profiling tab
│       ├── tab_cleaning.py         # 🧹 Data cleaning tab
│       ├── tab_transform.py        # 🔄 Transform tab (rename, merge, split, dates)
│       ├── tab_eda.py              # 📈 Smart EDA tab
│       ├── tab_chart_builder.py    # 📊 Chart builder tab
│       ├── tab_filter.py           # 🔎 Filter & slice tab
│       ├── tab_ask_ai.py           # 💬 Ask AI chat tab
│       ├── tab_report.py           # 📝 AI report tab
│       └── tab_export.py           # 📥 Export center tab
```

---

## 🛠️ Tech Stack

| Component        | Technology                    |
|------------------|-------------------------------|
| **Frontend**     | Streamlit                     |
| **Data**         | Pandas, NumPy                 |
| **Visualization**| Matplotlib, Seaborn, Plotly   |
| **AI / LLM**     | Groq (LLaMA 3.3 70B)         |
| **Export**        | openpyxl (Excel), JSON, SQL   |
| **Encoding**     | chardet                       |

---

## 🔧 Configuration

### Environment Variables

| Variable       | Description              | Required |
|----------------|--------------------------|----------|
| `GROQ_API_KEY` | Groq API key for AI features | No (optional) |

### Supported File Formats

| Format | Extensions      | Notes                          |
|--------|-----------------|--------------------------------|
| CSV    | `.csv`          | Auto-detects delimiter & encoding |
| Excel  | `.xlsx`, `.xls` | Reads via openpyxl              |

---

## 📋 Change Log

### v2.0 — Major Update
- ✅ Smart CSV delimiter & encoding auto-detection
- ✅ New **Data Profiling** tab with per-column analysis
- ✅ **Column Merge/Split** in Transform
- ✅ **Date Parsing** with component extraction
- ✅ **Multi-format Export**: JSON, SQL DDL
- ✅ **Pin/Bookmark Insights** across Ask AI & EDA
- ✅ **Dark/Light theme** toggle
- ✅ **Data change log** in sidebar
- ✅ **Undo stack** capped at 10 for memory safety
- ✅ **Guardrails** against dropping all rows/columns
- ✅ Fixed `tight_layout` matplotlib warnings
- ✅ Fixed `use_container_width` deprecation warnings
- ✅ Removed sample datasets
- ✅ Fixed `__import__` sandbox error in Ask AI

---

## 📜 License

This project is for internal/educational use.

---

## 🤝 Contributing

1. Fork the repo
2. Create a feature branch
3. Make changes and test locally with `streamlit run main.py`
4. Submit a pull request

---

*Built with ❤️ using Streamlit, Pandas, and Groq AI*
