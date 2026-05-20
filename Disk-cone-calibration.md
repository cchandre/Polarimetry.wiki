# Disk Cone Calibration

**Disk Cone Calibration** compensates for optical distortions by identifying the most accurate disk cone for your dataset post-acquisition. The process analyzes image stacks containing a broad range of $\rho$ values but a narrow range of $\psi$ values. By calculating results for thousands of potential disk cones, the system identifies those with the lowest dispersion (standard deviation) in $\psi$.

---

### **Step-by-Step Analysis**

<ol>
  <li>
    <strong>Open Calibration:</strong> Click the 
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/construction_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/construction.png">
      <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/construction.png" alt="Construction Icon" style="vertical-align: middle;" width="30">
    </picture> 
    icon to open the Calibration window.
  </li>

  <li>
    <strong>Select Folders:</strong>
    <ul>
      <li><strong>Disk Folder:</strong> Select the directory containing the library of disk cones.</li>
      <li><strong>Stack Folder:</strong> Select the directory containing your image stacks and their corresponding mask or ROI files.</li>
    </ul>
  </li>

  <li>
    <strong>Run:</strong> Click <code>Start</code>. The interface will track the number of disks analyzed in real time.
  </li>

  <li>
    <strong>Save:</strong> Once finished, a CSV file and an MS Excel file containing the full results are automatically saved in the <strong>Stack Folder</strong>.
  </li>

  <li>
    <strong>Load:</strong> It is possible to load a previous analysis to plot the results of the disk cone calibration a posteriori. Click <code>Load</code> and select a CSV file from a previous calibration. 
  </li>
</ol>

>[!NOTE]
> **Naming Convention**: The ROI or mask filename must be **identical** to the image stack filename.   
> **File Format**: The mask must be a `.png` file. The ROI must be a `.pyroi` (PyPOLAR ROIs) file, a `.roi` (ImageJ) file, or a `.zip` (ImageJ) file.


### **Visualization and Results**

After the analysis, use the following buttons to evaluate performance:

* **Plot All:** Generates a plot showing the standard deviation of $\psi$ for every analyzed disk.
* **Plot:** Focuses on the **best-performing disks** (lowest standard deviation). This displays:
    * Standard deviation of $\psi$ per disk.
    * $\rho$ and $\psi$ values per disk.
    * $\psi$ values plotted as a function of $\rho$.

> [!TIP]
> **Filtering Results:** By default, the top 20 disk cones are displayed with their ID, full name, and standard deviation, including at the very top the disk cone with no distortions for comparison; the ID of the latter is labeled with an asterisk. Use the **spinner** to increase or decrease the number of top performers shown. Note that generated plots must be **saved manually**.

