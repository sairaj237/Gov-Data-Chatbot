# Gov Data Chatbot

An LLM-powered chatbot that lets users analyze Indian crop production data using natural language and receive data-backed answers and visualizations.

## Features

- **Natural Language Queries:** Ask questions in plain English.
- **LLM Query Parsing:** Converts questions into structured JSON using OpenRouter.
- **Data Processing:** Executes validated queries using Pandas.
- **Supported Operations:** Min, max, sum, average, top N, and trend analysis.
- **Visualizations:** Generates trend and comparison charts.
- **Validation:** Checks crop names, states, years, and operations.
- **Explainable Results:** Provides computed answers with explanations.
- **Out-of-Scope Handling:** Rejects questions unrelated to the dataset.

## Dataset

**Crop Production in India (2003–2014)**

Source: [IndiaAI Dataset Portal](https://aikosh.indiaai.gov.in/home/datasets/details/agriculture_production_of_different_foodgrains_from_year_2003_to_2014_at_all_india_level.html)

Columns: State_Name, District_Name, Crop_Year, Season, Crop, Area, Production.

Data cleaning includes handling missing values, standardizing categories, trimming whitespace, and validating years.

## Architecture

User Question → Streamlit UI → LLM Query Parser → JSON Validation → Pandas Query Engine → Results & Visualizations → Explanation

## Project Structure

```text
gov-data-chatbot/
├── app.py
├── requirements.txt
├── README.md
├── data/
│   └── crop_production.csv
├── metadata/
│   ├── schema.json
│   └── dataset_summary.txt
├── src/
│   ├── data_loader/
│   ├── nlp/
│   ├── engine/
│   ├── visualization/
│   ├── explanation/
│   ├── validation/
│   └── utils/
├── outputs/
│   ├── charts/
│   └── logs/
├── notebooks/
│   └── exploration.ipynb
└── tests/
```

## Tech Stack

- **Frontend:** Streamlit
- **LLM:** OpenRouter, Google Gemma 4
- **Processing:** Pandas
- **Visualization:** Matplotlib
- **Configuration:** Python Dotenv

## Installation

```bash
git clone YOUR_REPOSITORY_URL
cd gov-data-chatbot
pip install -r requirements.txt
```

Create a `.env` file:

```env
OPENROUTER_API_KEY=YOUR_API_KEY
```

Run:

```bash
streamlit run app.py
```

## Example Queries

- Which state produced the most rice in 2014?
- What was the total rice production in 2014?
- Top 10 states by wheat production.
- Show rice production trends in Punjab.
- Which state produced the least wheat in 2012?

## Correctness and Security

- Answers are computed from actual dataset values using Pandas.
- The LLM generates structured JSON, not executable code.
- Queries are validated before execution.
- Reduces hallucinations and prevents arbitrary code execution.

## Limitations

- Supports one dataset.
- Limited analytical operations.
- No cross-dataset queries or authentication.
- Depends on an external LLM API.
- Limited handling of ambiguous questions.

## Future Improvements

- Multi-dataset support.
- SQL backend.
- RAG-based querying.
- Authentication and audit logging.
- Advanced analytics and deployment.

## Contributing

Contributions are welcome. Feel free to open issues or submit pull requests for improvements, bug fixes, and new features.
