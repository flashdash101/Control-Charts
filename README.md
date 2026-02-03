# Statistical Process Control (SPC) for Anomaly Detection

### [ Click here to view the Analysis Notebook](https://github.com/flashdash101/Control-Charts/blob/main/Control.ipynb)

##  Overview
This project implements an automated **Statistical Process Control (SPC)** system designed to detect anomalies in industrial sensor data.

By utilizing **Individuals-Moving Range (I-MR)** control charts, the system identifies statistical deviations that indicate potential equipment failure or calibration issues. This serves as a foundational tool for **predictive maintenance** workflows, allowing engineers to address instability before it leads to critical failure.

## 📊 Key Achievements
*   **High-Volume Processing:** Built a pipeline capable of analyzing **750,000 data points** across **15 distinct sensors**.
*   **Dynamic Thresholding:** Calculated dynamic **Upper and Lower Control Limits (UCL/LCL)** based on statistical variance (3-sigma) rather than static hard-coded values.
*   **False Positive Reduction:** Utilized robust scaling techniques to differentiate between normal process noise and genuine anomalies.
*   **Automated Visualization:** Engineered a loop-based generation system to instantly plot control charts for all 15 sensors without manual intervention.

##  Methodology
The analysis follows the standard logic found in `Control.ipynb`:

1.  **Data Ingestion & Cleaning:**
    *   Parses raw CSV data and converts timestamps.
    *   Samples data (n=50,000) to ensure performant visualization while maintaining statistical significance.
2.  **I-MR Calculation:**
    *   Calculates the **Moving Range** ($MR = |X_i - X_{i-1}|$) to measure volatility.
    *   Applies the standard constant $d_2 = 1.128$ for accurate limit estimation.
3.  **Limit Definition:**
    *   $UCL = Mean + 3 \times (\frac{\bar{MR}}{d_2})$
    *   $LCL = Mean - 3 \times (\frac{\bar{MR}}{d_2})$
4.  **Anomaly Detection:**
    *   Iterates through all 15 sensors.
    *   Flags data points falling outside the calculated 3-sigma limits as outliers.

##  Tech Stack
*   **Python:** Core logic.
*   **Pandas & NumPy:** High-performance vectorization for calculating Moving Ranges and Control Limits across large arrays.
*   **Matplotlib:** Generation of I-MR control charts.
*   **SciPy:** Statistical normal distribution analysis.

##  Project Structure
*   `Control.ipynb`: **Main analysis file.** Contains the full pipeline from data loading to outlier detection and visualization.
*   `data_X.csv` / `data_Y.csv`: Raw sensor datasets.

## 📧 Contact
**adesina0202@gmail.com**
