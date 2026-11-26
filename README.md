# ENSO and Summer Heatwaves in British Columbia

EOSC 410 data project at the University of British Columbia by Darren A. Hartono and Saman Atiq.

[Read the final project report (PDF)](EOSC410_Heatwaves_Report.pdf)

## Overview

This project examines how summer heatwave patterns vary across British Columbia and whether winter and spring El Niño–Southern Oscillation (ENSO) conditions help predict the province-wide average number of summer heatwave days.

## Run the analysis

1. Clone the repository and open it in VS Code.

   ```bash
   git clone https://github.com/drrnaxl/Heatwaves_Project.git
   cd Heatwaves_Project
   ```

2. Get the project data from [GitHub Releases](https://github.com/drrnaxl/Heatwaves_Project/releases). Extract the downloads as needed and place the two inputs at `data/bc_cpc_tmax.nc` and `data/roni.csv`.
3. Install the dependencies in your notebook's Python environment.

   ```bash
   python -m pip install numpy pandas xarray netCDF4 matplotlib scikit-learn ipykernel
   ```

4. Open the analysis notebook, select that Python environment as the kernel, set `DEMO = False`, and run the cells in order.

## Results

- The leading principal component explained **51.9%** of the variance in the processed data and showed that heatwave-day counts tended to vary together across much of BC.
- A pattern with widespread above-average heatwave days occurred after **6 of 18 La Niña winters** and **2 of 15 El Niño winters**. This is a descriptive comparison.
- On the **2006–2025** test summers, the ENSO-based neural network and the historical-average baseline both had an RMSE of **7.80 days**. The MSE skill score was **0.000** at the reported precision.
