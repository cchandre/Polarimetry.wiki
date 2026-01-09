# Tutorial 1: Analysis and Output for Single Files Using Intensity Thresholding

This tutorial guides you through the process of performing a single-file analysis by setting an intensity threshold to isolate pixels of interest.

---

## 1. Initial Setup and Image Loading

* **Select Method:** Choose the experimental method in the left panel (e.g., **1PF**).
* **Open File:** Use the **Open file** button in the image dropdown menu in the left panel to browse and select your file.
* **View Intensity:** A summed intensity image of the stack file will appear in the **Intensity** tab, with the filename displayed below the image.
* **Navigate Stack:** Use the bottom-right slider to scroll through stack images.
* **Adjust Contrast:** Use the contrast feature in the right panel to adjust the contrast as needed; this will **not** impact the final analysis.

---

## 2. Pixel Selection by Intensity Thresholding

* **Select Pixels to Analyze:** In the **Thresholding/Mask** tab, use the **$I_{low}$** slider to select the intensity threshold for analysis.
* **Adjust Contrast:** Use the contrast feature in the right panel to adjust contrast or use the **Transparency** slider if high thresholds hide underlying features; these adjustments do not impact analysis.
* **Customize:** Change the colormap or background for thresholding using the tools in the right panel.
* **Use the Navigation Toolbar:** Use the toolbar to zoom and scroll for finer pixel selection.

---

## 3. Configuration and Parameters

* **Choose Variables:** In the **Options** tab, select the variables for analysis, such as variables $\rho$ and $\psi$ for 1PF.
* **Select Experimental Settings:** In the **Advanced** tab, set experimental parameters to be used for the analysis, such as:
    * Dark value
    * Polarization direction and offset
    * Calibration data (e.g., disk cone for 1PF)
* **Select Output Settings:** In the **Figures** panel of the Options tab, choose which figures to show and/or save. Select the format for saving figures in the **Save output** table; `.pdf` is used by default.
* **Select Output Data (Optional):** Select additional output files in the Save output table:
    * **`.mat` (Matlab) / `.csv`**: For per-pixel values.
    * **`.xlsx` (Excel)**: For mean values. The Excel file also includes all experimental settings used for the analysis, such as $I_{low}$, disk cone, dark value, and polarization direction/offset.

---

## 4. Execution and Results

* **Run Analysis:** Click the **Analysis** button in the left panel. The icon will turn to pause mode during the analysis process.
* **Explore Figures:** Review the generated figures (Composite, Sticks, Histogram, and Intensity).
    * **Controls:** Use the navigation toolbar at the bottom of figures to zoom, scroll, or save manually. 
    * **Interactivity:** Hover the mouse over images to see variable values or over histogram bins to see the respective values.
    > **Note:** Consult Tutorial 5 for more tips on exploring figures interactively.
* **Close Figures:** Use the **Close figures** button in the left panel to close all output figures.
* **Reset Workspace:** To clear the Figures, Save output, and Variables tables, click the **trash icon** button at the bottom right of the Options tab.