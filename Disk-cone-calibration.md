## Disk Cone Calibration

**Disk Cone Calibration** compensates for post-acquisition optical distortions by identifying the most accurate disk cone for your dataset. The process analyzes image stacks containing a broad range of $\rho$ values but a narrow range of $\psi$ values. By calculating results for thousands of potential disk cones, the system identifies those with the lowest dispersion (standard deviation) in $\psi$.

---

### **Step-by-Step Analysis**

1.  **Open Calibration:** <p> Click the <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/construction_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/construction.png">
      <img alt="Construction" align="center" width="25" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/construction.png">
    </picture>  icon to open the Calibration window.</p>

2.  **Select Folders:**
    * **Disk Folder:** Select the directory containing the library of disk cones.
    * **Stack Folder:** Select the directory containing your image stacks and their corresponding mask or ROI files.

3.  **Run:** Click `Start`. The interface will track the number of disks analyzed in real time.

4.  **Save:** Once finished, an MS Excel file containing the full results is automatically saved in the **Stack Folder**.

### **Visualization and Results**

After the analysis, use the following buttons to evaluate performance:

* **Plot All:** Generates a plot showing the standard deviation of $\psi$ for every analyzed disk.
* **Plot:** Focuses on the **best-performing disks** (lowest standard deviation). This displays:
    * Standard deviation of $\psi$ per disk.
    * $\rho$ and $\psi$ values per disk.
    * $\psi$ values plotted as a function of $\rho$.

> [!TIP]
> **Filtering Results:** By default, the top 20 disk cones are displayed with their ID, full name, and standard deviation. Use the **spinner** to increase or decrease the number of top performers shown. Note that generated plots must be **saved manually**.

## Disk Cone Calibration

**Disk Cone Calibration** identifies the best performing disk cone for analysis to compensate for optical distortions post-acquisition. To this end, **Disk Cone Calibration** analyzes acquired image stacks that contain a wide range of ρ values and which are expected to contain a narrow range of ψ values. **Disk Cone Calibration** calculates ρ and ψ values for a large set of disk cones (of the order of thousands) to identify the disk cones with the lowest dispersion in ψ values.


<p> Click the <picture> 
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/construction_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/construction.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/construction.png"> </picture> button and then, in the Calibration window, select the disk folder and stack folder, used for the analysis. The disk folder contains the large set of disk cones. The stack folder contains the image stacks to use for analysis along with the respective mask or ROI files. Click on the `Start` button to launch the analysis. The number of disk analyzed is displayed in real time. When the analysis is complete, the MS Excel file containing the results of the analysis is automatically saved in the same folder as the image stacks, and the options `Plot All` and `Plot` appear in the calibration window. Click on `Plot All` to plot the standard deviation of ψ values per disk for all disks. Click on `Plot` to plot the standard deviation of ψ values per disk, the ρ and ψ values per disk, as well as the ψ values per disc as function of the respective ρ values, for the best performing disk cones, i.e., with the lowest standard deviation of ψ values. The 20 disk cones with the lowest standard deviation of ψ are displayed by default along with their number, full names and respective values of standard deviation of ψ. Use the spinner to change the number of best performing disk cones to be displayed. Save the generated plots manually as needed.
 </p>