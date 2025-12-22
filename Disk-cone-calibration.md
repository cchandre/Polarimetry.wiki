## Disk Cone Calibration

**Disk Cone Calibration** identifies the best performing disc cone for analysis to compensate for optical distortions post-acquisition. To this end, **Disk Cone Calibration** analyzes acquired image stacks that contain a wide range of ρ values and which are expected to contain a narrow range of ψ values. **Disk Cone Calibration** calculates ρ and ψ values for a set of 8000 disc cones to identify the disc cones with the lowest dispersion in ψ values.


<p> Click the <picture> 
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/construction_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/construction.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/construction.png"> </picture> button to select the disc folder and stack folder to use for analysis. The disc folder contains the set of 8000 disc cones. The stack folder will contain the image stacks to use for analysis along with the respective mask or ROI files. Click on the Start button to launch the analysis. The number of disc analyzed is displayed in real time. When analysis is complete, the excel file with the analysis is automatically saved in the same folder as the image stacks, and the options Plot all and Plot appear in the calibration window. Click on Plot all to plot the standard deviation of ψ values per disc for all 8000 discs. Click on Plot to plot the standard deviation of ψ values per disc, the ρ and ψ values per disc, as well as the ψ values per disc as function of the respective ρ values, for the best performing disc cones i.e. with the lowest standard deviation of ψ values. The twenty disc cones with the lowest standard deviation of ψ are displayed by default. Use the spinner to change the number of best performing disc cones to display.


 </p>