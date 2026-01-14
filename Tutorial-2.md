# Tutorial 2: Masks and ROI management
[Watch Tutorial 2](https://media.githubusercontent.com/media/cchandre/Polarimetry/master/pypolar/tutos/Tutorial2.mp4)
### 1. Initial setup and image loading
* Choose the experimental method and file to analyze as in Step 1 of [Tutorial 1](./tutorial-1).

---

### 2. Option A: Pixel selection using a predefined binary segmentation mask  
* **Select mask mode:** Select _Mask_ from the tool dropdown menu in the left panel.
* **Select mask file:** Browse and select the folder containing your mask file. The mask file must be a `.png` with a filename identical to the image stack filename. Once imported, the pixels contained in the mask will appear in the _Thresholding/Mask_ tab.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Aa.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Aa.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Ab.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Ab.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Ac.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Ac.png" height="150"/></a>
</p>

---

### 2. Option B: Pixel selection by manual ROI creation
* **Activate draw mode:** Navigate to the _Thresholding/Mask_ tab to begin manual ROI creation. Click the _Add ROI_ button in the left panel to enable the drawing tool.
* **Draw ROI:** Manually draw the regions of interest (ROIs) directly on the image. Click the _Add ROI_ button again at any time to exit the drawing mode. Each confirmed ROI is numbered and visible on the _Intensity_ tab, the _Thresholding/Mask_ tab, and within the _ROI Manager_ list. To open the latter, click the _ROI Manager_ button in the right panel of the _Thresholding/Mask_ tab. To
combine intensity thresholding with ROIs, adjust the threshold intensity $I_{low}$ before drawing; each ROI can maintain a unique $I_{low}$ value, which will also be listed in the ROI Manager.
* **Save ROI (optional):** Click the _Save_ button in the _ROI Manager_ to save the defined ROIs as a `.pyroi` file and reuse it for analysis by clicking the _Load_ button within the ROI Manager.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Ba.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Ba.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Bb.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2Bb.png" height="150"/></a>
</p>

---

### 2. Option C: Pixel selection by importing predefined ROIs 
* **Load ROIs:** PyPOLAR supports native `.pyroi` files, as well as `.roi` or `.zip` files generated in [ImageJ/Fiji](https://imagej.net/software/fiji/).
    * Select _ROI_ from the tool dropdown menu in the left panel to browse for your file. The ROI filename must be identical to the image stack filename.
    * Alternatively, load ROIs directly within the _ROI Manager_ using the _Load_ button.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2C.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_2C.png" height="150"/>
  </a>
</p>

---

### 3. Interacting with the ROI Manager
* **Explore and modify the ROI list:** The index number of the ROI is used in the Excel export. You can manually renumber these if necessary. Specific ROIs can be selected or deselected for analysis in the _ROI Manager_, and appear interactively in the _Intensity_ and _Thresholding/Mask_ tabs. If an ROI is permanently deleted, the remaining regions are renumbered automatically. $I_{low}$ values and labels added and displayed in the _ROI Manager_ are saved in the `.pyroi` file and in the final Excel file.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_3.png">
    <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_3.png" height="150"/>
  </a>
</p>

---

### 4. Analysis and results 
* **Configure analysis:** Set your experimental parameters, variables to calculate and output files as described in Step 3 of [Tutorial 1](./tutorial-1). If results need to be displayed individually for each ROI, click _per ROI_ in the _Options_ tab to generate histograms and Excel reports for individual ROIs. The _per ROI_ feature is interactive; clicking it again will pool all ROI data into a single result.
* **Analyze:** Click the _Analysis_ button in the left panel. Explore figures as described in Step 4 of [Tutorial 1](./tutorial-1).

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_4a.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_4a.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_4b.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto2_4b.png" height="150"/></a>
</p>