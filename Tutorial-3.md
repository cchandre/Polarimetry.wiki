# Tutorial 3: Batch analysis for multiple files
[Watch Tutorial 3](https://media.githubusercontent.com/media/cchandre/Polarimetry/master/pypolar/tutos/Tutorial3.mp4)
### 1. Preparation and folder setup
* **Select method:** Choose the experimental method (e.g., 1PF) in the left panel.
* **Organize data:** Place all image stacks to be analyzed in a single folder. If using masks or ROIs, ensure that mask/ROI filenames match their corresponding image stack filenames exactly. 
    * Mask files must be `.png` files. 
    * ROI files must be `.pyroi`/`.roi`/`.zip` files.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto3_1.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto3_1.png" height="150"/>
  </a>
</p>

---

### 2. Loading batch
* **Open batch:** Select _Open folder_ from the image dropdown menu in the left panel to browse and select the folder containing your image stacks.
* **Define intensity threshold:** If not using masks or ROIs, set a global $I_{low}$ threshold in the _Thresholding/Mask_ tab that is appropriate for the signal levels across all files.
* **Include masks/ROIs:** If you wish to use predefined masks or ROIs for the batch, select _Mask_ or _ROI_ in the tool dropdown in the left panel. Browse and select the folder containing your mask or ROI files. The software will automatically pair image files with their corresponding `.png` or `.pyroi`/`.roi`/`.zip` files.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto3_2a.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto3_2a.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto3_2b.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto3_2b.png" height="150"/></a>
</p>

---

### 3. Configuration and parameters
* **Select variables and experimental settings:** In the _Options_ and _Advanced_ tabs, set the variables (e.g., $\rho$, $\psi$ for 1PF) and experimental parameters (dark value, polarization offset, etc...) that will apply to the entire batch.
* **Select output settings:** Choose your desired figure formats and data tables in the _Options_ tab. If results need to be displayed individually for each ROI, click _per ROI_ in the _Options_ tab. 

---

### 4. Executing batch
* **Analyze:** Click the _Analysis_ button in the left panel. Explore figures as described in Step 4 of [Tutorial 1](./tutorial-1). Batch results are automatically saved within the same folder as the original files.
* **Reset workspace:** To clear the batch configuration and prepare for a new set of data, click the _trash_ button at the bottom right of the _Options_ tab.