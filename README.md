# Week 02 – Study-time Statistics

## Purpose and limitations
Explore descriptive statistics, paired linear association and gradient descent using small fictional datasets. Eight observations cannot represent a student population or establish causation. The deliberate 25-hour daily value is impossible and should be investigated as an invalid measurement, not silently removed.

## Data provenance and plan
The eight paired values are the synthetic teaching sample supplied in Sheet 5. The three original walkthrough scripts and optimization inputs come from Sheet 3. No external data is required. First reproduce the walkthrough, then compute summaries, dot product and paired statistics, test the outlier and constant vector, and compare optimization histories. Expected outputs are numerical summaries, a test report and a loss plot. NumPy handles array calculations and Matplotlib plots loss.

## Setup (Windows PowerShell)
From the week-02 folder:
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python walkthrough/lesson.py
python walkthrough/statistics_workshop.py
python walkthrough/learn_one_weight.py
python independent/study_statistics.py
```
On macOS/Linux activate with `source .venv/bin/activate` instead. Tested with Python 3.13.5; Python 3.11 or newer with compatible packages is suitable. If activation is blocked on Windows, use `.venv\Scripts\python.exe` directly instead of `python`.

## Evidence
The outputs directory contains captured stdout from all four scripts, a CSV loss history, a CSV test report and a PNG plot. To regenerate each text output, append `> outputs/<script_name>.txt` to its execution command. The independent script automatically regenerates the CSV files and plot. See calculations.md for manual checks. A successful run reports nine PASS results.

## Observations
- Mean rises from 2.8125 to 5.3125 and population variance from 1.55859375 to 56.24609375 after the outlier; median stays 2.75.
- Pearson correlation is approximately 0.995 for the original fictional pairs, but this is not causal evidence. Constant-vector correlation is undefined because its standard deviation is zero; the script returns None rather than dividing by zero.
- All three learning rates decrease loss for the supplied one-weight MSE objective. Rate 0.1 converges fastest among these runs; this is not a universal best rate. The third rate 0.05 retains the original walkthrough configuration. Each run starts at zero and performs 12 updates, recording iteration zero and the final state.
- Population variance/covariance divide by n (ddof=0); sample variance divides by n-1 (ddof=1). Both standard deviation conventions are reported.
