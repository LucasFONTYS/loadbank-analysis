🔧 Loadbank Engine Data Analysis & SCR Performance Evaluation

This project analyzes engine loadbank test data at 20%, 40%, and 60% load conditions using Python.
It focuses on thermal behavior, engine load, and SCR (Selective Catalytic Reduction) NOx reduction efficiency over time.

The script reads measurement data from Excel files, processes timestamps, and generates a series of informative plots to evaluate engine and aftertreatment performance 📈.

📁 Project Structure
.
├── Loadbank_20.xlsx
├── Loadbank_40.xlsx
├── Loadbank_60.xlsx
├── loadbank_analysis.py
└── README.md


Each Excel file must contain a Summary sheet with engine, temperature, and emissions data.

🧠 Key Features

⏱️ Converts PC timestamps to elapsed time (seconds)

📊 Visualizes engine load for different loadbank settings

🌡️ Analyzes thermal behavior:

Coolant temperature

Oil temperature

Exhaust temperature

Intake manifold temperature

🧪 Evaluates SCR performance:

NOx before SCR

NOx after SCR

SCR inlet temperature

✅ Calculates SCR efficiency over time for each load case

📈 Generated Visualizations
1. Load vs Time

Compares engine load profiles at 20%, 40%, and 60%

2. Thermal Behavior (Combined)

Coolant, oil, and exhaust temperatures across all load cases

3. Thermal Behavior per Load

Intake manifold vs coolant temperature for each load condition

4. NOx Emissions Analysis

NOx entering vs exiting the SCR

Load influence on NOx output

5. SCR Effectiveness

NOx levels and SCR inlet temperature

Calculated SCR efficiency (%)

Separate analysis for:

20% Load

40% Load

60% Load

⚙️ SCR Efficiency Formula

The SCR efficiency is calculated as:

SCR_eff = 1 − (NOx_out / NOx_in)


To avoid division errors, zero NOx input values are safely handled.

🛠️ Requirements

Make sure you have the following Python packages installed:

pip install pandas matplotlib openpyxl

Python Version

Python 3.8+ recommended

▶️ How to Run

Place the Excel files in the same directory as the script

Ensure the sheet name is "Summary"

Run the script:

python loadbank_analysis.py


All plots will be displayed sequentially using Matplotlib.

🧪 Data Assumptions

Decimal separator in Excel files is a comma (,)

Timestamps are in day-first format

Column names match those used in the script (e.g. Load (Q), T-Coolant (Q), SCR IntakeNOx (Q))

👤 Author

Lucas Keersmaekers
📅 Created: October 24, 2025
