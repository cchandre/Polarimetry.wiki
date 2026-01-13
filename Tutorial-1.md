# Tutorial 1: Analysis and output for single files using intensity thresholding

### 1. Initial setup and image loading
* **Select method:** Choose the experimental method in the left panel (e.g., 1PF).
* **Open file:** Use the _Open file_ button in the image dropdown menu in the left panel to browse and select your file.
* **View intensity:** A summed intensity image of the stack file will appear in the _Intensity_ tab, with the filename displayed below the image.
* **Navigate stack:** Use the bottom-right slider to scroll through stack images.
* **Adjust contrast:** Use the contrast feature in the right panel to adjust the contrast as needed; this will not impact the final analysis.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_1.png">
    <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_1.png" width="150" alt="Tutorial 1 Image"/>
  </a>
</p>


---

### 2. Pixel selection by intensity thresholding
* **Select pixels to analyze:** In the _Thresholding/Mask_ tab, use the $I_{low}$ slider to select the intensity threshold for analysis.
* **Adjust contrast:** Use the contrast feature in the right panel to adjust contrast or use the _Transparency_ slider if high thresholds hide underlying features; these adjustments do not impact analysis.
* **Customize:** Change the colormap or background for thresholding using the tools in the right panel.
* **Use the navigation toolbar:** Use the toolbar to zoom and scroll for finer pixel selection.

<table width="100%">
  <tr>
    <td width="33.3%" align="center">
      <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_2a.png">
        <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_2a.png" width="150"/>
      </a>
    </td>
    <td width="33.3%" align="center">
      <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_2b.png">
        <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_2b.png" width="150"/>
      </a>
    </td>
    <td width="33.3%" align="center">
      <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_2c.png">
        <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_2c.png" width="150"/>
      </a>
    </td>
  </tr>
</table>

---

### 3. Configuration and parameters
* **Choose variables:** In the _Options_ tab, select the variables for analysis, such as variables $\rho$, $\psi$ for 1PF.
* **Select experimental settings:** In the _Advanced_ tab, set experimental parameters to be used for the analysis, such as dark value, polarization direction and offset, and calibration data relevant to the method (e.g., disk cone for 1PF).
* **Select output settings:** In the _Figures_ panel of the _Options_ tab, choose which figures to show and/or save. Select the format for saving figures in the _Save output_ table; `.pdf` is used by default.
* **Select output data (optional):** Select additional output files in the _Save output_ table:
    * `.mat` (Matlab) / `.csv`: For per-pixel values.
    * `.xlsx` (Excel): For mean values. The Excel file also includes all experimental settings used for the analysis, such as $I_{low}$, disk cone, dark value, and polarization direction/offset.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_3a.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_3a.png" width="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_3b.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_3b.png" width="150"/></a>
</p>

---

### 4. Execution and results
* **Run analysis:** Click the _Analysis_ button in the left panel. The icon will turn to pause mode during the analysis process.
* **Explore figures:** Review the generated figures (_Composite_, _Sticks_, _Histogram_, and _Intensity_).
    * **Controls:** Use the navigation toolbar at the bottom of figures to zoom, scroll, or save manually. 
    * **Interactivity:** Hover the mouse over images to see variable values or over histogram bins to see the respective values over bins. Consult [Tutorial 5](./tutorial-5) for more tips on exploring figures interactively.
* **Close figures:** Use the _Close figures_ button in the left panel to close all output figures.
* **Reset workspace:** To clear the _Figures_, _Save output_, and _Variables_ tables, click the _trash_ button at the bottom right of the _Options_ tab.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_4a.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_4a.png" width="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_4b.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto1_4b.png" width="150"/></a>
</p>