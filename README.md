Ca²⁺ RGECO Tracking — Calcium Pulse Analysis

Python notebook to process RGECO fluorescence traces (measured in FIJI) and analyze calcium dynamics in cells under two experimental conditions

Experimental context
Time-lapse recordings in the RGECO (mCherry) channel were acquired under identical imaging conditions for all samples. Summed  timelapse intensity projections were generated in FIJI (v2.9.0) and cells were segmented with Cellpose (v2.3, `cyto3` base model) followed by manual correction of the boundaries. Per-cell intensity traces were extracted using FIJI's *Measure* function and exported as CSV: These CSVs are the starting point of this notebook.Last region is an empty region outside the cell, that is used for background substruction.



For each condition (`ctrl` and `n`), the pipeline:

1. Loads the CSVs exported from FIJI (time column + one column per cell + a background column).
2. Subtracts background, scaled by a factor `alpha = 0.9`.
3. Computes a dynamic baseline (F₀) via rolling percentile (20th percentile, 9 s window) instead of a fixed F₀ per trace.
4. Computes ΔF/F₀ = (F − F₀) / F₀ and saves the result to `dff_traces_corrected_ctrl.csv` / `dff_traces_corrected_n.csv`.
5. Detects peaks per cell with `scipy.signal.find_peaks` (ignoring the first 3 s of each trace to avoid onset artifacts; cells with near-flat signal are discarded).
6. Computes z-score per cell (across time) and discards cells containing NaNs.
7. Generates heatmaps (dF/F and z-score) per condition, with a shared dF/F color scale across both conditions (global 2nd–98th percentiles).
8. Computes the mean trace ± SEM per condition and detects peaks on that mean trace.
9. Exports figures as `.svg`.

Expected input data structure

Each FIJI CSV should have:
- 1st column: time
- middle columns: one per segmented cell
- last column: background


Requirements

```bash
pip install pandas numpy matplotlib scipy scikit-learn
```

Python 3.10 (originally used).

Usage

1. Update the input CSV paths at the start of the notebook (`csv_path_ctrl`, `csv_path_n`).
2. Run the cells in order.
3. The ΔF/F CSVs and `.svg` figures are saved to the paths specified inside the notebook — update them to match your local folder before running.


- Raw data (`.csv` files from FIJI) is not included — keep these out of the repository (see `.gitignore`).
- Currently processes a single replicate (`Replicate_1`) per run; combining replicates would require adapting the notebook to iterate over multiple folders.