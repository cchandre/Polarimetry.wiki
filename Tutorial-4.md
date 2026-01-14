# Tutorial 4: Normalizing ρ values with respect to a reference angle or boundary
[Watch Tutorial 4](https://media.githubusercontent.com/media/cchandre/Polarimetry/master/pypolar/tutos/Tutorial4.mp4)
### 1. File preparation and pixel selection
* **Select method and file:** Choose the experimental method and file to analyze as in Step 1 of [Tutorial 1](./tutorial-1).
* **Select pixels to analyze:** Select the pixels to analyze using intensity thresholding, masks, or ROIs. See Tutorials [1](./tutorial-1) and [2](./tutorial-2) for detailed steps.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_1.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_1.png" height="150"/>
  </a>
</p>

---

### 2. Option A: Normalization to a single reference angle
Use this method for normalizing to global orientations like embryo axes, cell division axes, or migration directions.
* **Set angle:** Enter the specific angle value in the _Reference(deg)_ box in the _Rotation_ panel of the _Advanced_ tab and hit Enter. If needed, use the square icon angle tool in the right panel of the _Intensity_ tab to draw a line manually on the image to find the correct angle value. If you have rotated the image (_Figure(deg)_ feature in the _Rotation_ panel of the _Advanced_ tab), ensure the reference angle is determined based on the newly rotated figure appearing in the _Intensity_ tab.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_2Aa.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_2Aa.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_2Ab.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_2Ab.png" height="150"/></a>
</p>

---

### 2. Option B: Normalization to a boundary
Use this method for normalizing to local structural orientations like the cell contour, cell-cell junctions or fibers.
* **Activate Edge Detection tool:** Click the _Edge Detection_ button in the bottom right of the _Thresholding/Mask_ tab. The _Edge Detection_ button remains blue while active. 
* **Detect edges:** Select in the opening window the method for edge detection:
    * **Automatic:** Click _Compute_ to let the software detect boundaries. Detected edges will appear blue in the _Thresholding/Mask_ tab.
    * **Manual mask:** Click _Download_ to use a predefined mask of your boundaries.
* **Refine edge detection:** Use the _Edge Detection_ tab to the right of the _Advanced_ tab to adjust parameters (e.g., the _Smoothing_ window and the minimum length of the detected boundary in the _Length_ box).

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_2Ba.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_2Ba.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_2Bb.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_2Bb.png" height="150"/></a>
</p>

---

### 3. Execution and output exploration
* **Configure Analysis:** Set your experimental parameters, variables to calculate and output files as described in [Tutorial 1](./tutorial-1).
* **Analyze:** Click the _Analysis_ button in the left panel. Explore figures as described in Step 4 of [Tutorial 1](./tutorial-1). If _Histogram_ is selected, additional histograms displaying normalized $\rho$ values in the 0–180° and 0–90° ranges will be generated. If _Data_ (`.csv`), _Data_ (`.mat`) or _Mean values_ (`.xlsx`) is selected, the normalized values are also exported to the respective output files.
* **Verify the edge detection accuracy:**
    * Show or save the _Intensity_ figure.
    * The local orientations of the boundary are color-coded using the $\rho$ value colorbar for visual confirmation.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_3a.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_3a.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_3b.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto4_3b.png" height="150"/></a>
</p>