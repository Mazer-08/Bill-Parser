# Order Processing Application

A web application to process order data from text files, generate invoice summaries, and handle errors. Built with FastAPI (Backend) and Streamlit (Frontend).

## Features
- **File Upload**: Upload multiple pipe-delimited text files at once.
- **Data Processing**:
  - Parses order records.
  - Validates data (quantity, price, date format).
  - Calculates totals and applies 10% discount for orders > $500.
  - Generates detailed, clean summary reports grouped by customer (using `tabulate`).
- **Error Handling**: Logs malformed records to a separate error file.
- **History**: View previously processed files.
- **Interactive UI**: Toggle between output reports and error logs.
- **Download**: Download generated reports and error logs.

## Setup Instructions

### Prerequisites
- Python 3.9+
- pip

### Installation
1.  Clone the repository or navigate to the project directory.
2.  Install dependencies:
    ```bash
    pip install -r requirements.txt
    ```

### Running the Application

You need to run both the backend and frontend servers.

#### 1. Start the Backend (FastAPI)
Open a terminal and run:
```bash
uvicorn backend.main:app --reload
```
 The backend will start at `http://127.0.0.1:8000`.

#### 2. Start the Frontend (Streamlit)
Open a *new* terminal and run:
```bash
streamlit run frontend/app.py
```
The frontend will open in your browser at `http://localhost:8501`.

## Usage
1.  Open the Streamlit app in your browser.
2.  Use the **Upload New Files** section to upload one or multiple text files.
3.  Click **Process Files**.
4.  Once processed, the files will appear in the **History** sidebar.
5.  Select a file from the sidebar to view it.
6.  Use the radio buttons to switch between **Output Report** and **Error Log**.
7.  Click **Download** to save the reports locally.

## Project Structure
- `backend/`: FastAPI application code.
  - `core/`: Business logic and data models.
  - `api/`: API route definitions.
  - `data/`: Storage for uploads, outputs, and errors.
- `frontend/`: Streamlit application code.
- `tests/`: Unit tests.

## Assumptions
- **Input Format**: `OrderID|CustomerName|ProductName|Quantity|UnitPrice|OrderDate`
- **Date Format**: `YYYY-MM-DD`
- **Discount**: 10% on line totals strictly greater than $500.
- **Persistence**: Usage history is stored in a local JSON file (`backend/data/history.json`).
