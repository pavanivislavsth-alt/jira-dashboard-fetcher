# Jira Dashboard Fetcher

Automates extraction of data from a Jira dashboard's ag-Grid gadget using Selenium WebDriver, then saves results to Excel.

## Features
- Handles iframe gadget frames and shadow DOM
- Tries ag-Grid JavaScript API first, falls back to DOM scrolling
- Appends to existing Excel sheet if present

## Requirements
`
pip install selenium pandas openpyxl
`
ChromeDriver must be on PATH and match your Chrome version.

## Configuration
Edit JIRA_URL and OUT_FILE at the top of the script.

## Run
`
python JiraDashboardFetching.py
`
