# Big Tech Revenue Visualizer

## Overview
This notebook fetches annual revenue data for Apple, Microsoft, and Alphabet (Google) from the SEC EDGAR public API and visualizes their revenue trends over time using Python.

**Insight question:** How has annual revenue trended for major tech companies since 2010?

## Data Source
[SEC EDGAR XBRL API](https://www.sec.gov/edgar/sec-api-documentation) — free, public, no API key required. Uses the `Revenues` financial concept (US-GAAP).

## How to Run

### Option 1: Google Colab (recommended)
1. Open the `.ipynb` file in this repo
2. 2. Click the "Open in Colab" badge at the top, or open it directly in Google Colab
   3. 3. Replace `youremail@uw.edu` in Cell 3 with your actual email address
      4. 4. Run all cells (Runtime > Run all)
        
         5. ### Option 2: Local
         6. 1. Install dependencies:
            2.    ```
                     pip install pandas plotly requests
                     ```
                  2. Open the notebook in Jupyter:
                  3.    ```
                           jupyter notebook imt542_i3_big_tech_revenue.ipynb
                           ```

                        ## Libraries Used
                    - `requests` — HTTP calls to the SEC EDGAR API
                    - - `pandas` — data transformation and filtering
                      - - `plotly` — interactive line chart visualization
                       
                        - ## Output
                        - An interactive time-series chart comparing annual revenue (in USD billions) for Apple, Microsoft, and Alphabet from their earliest 10-K filings to present.
                       
                        - ## Assignment
                        - IMT 542 - Portable Information Structures, Spring 2026
                        - I3: Build a light-weight application to visualize, analyze, predict, or automate
