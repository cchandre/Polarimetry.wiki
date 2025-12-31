# Left Panel

The basic elements to perform an analysis are listed on the left panel: select a polarimetry method, a stack to be analyzed and a method of analysis; then click the button `Analysis`

***

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/microscope_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/microscope.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/microscope.png">
</picture> select a polarimetry method </h2>

The list of methods is available [here](https://github.com/cchandre/Polarimetry/wiki/polarimetry-methods)

Note that when 4POLAR2D or 4POLAR3D is selected, an image registration is required (see [here](https://github.com/cchandre/Polarimetry/wiki/image-registration) for more details) 

***

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/download_file_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/download_file.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/download_file.png">
</picture> download data to be analyzed </h2>

<ul>
 <li><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/photo_fill_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/photo_fill.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/photo_fill.png">
</picture> <code>Open file</code>: select a <code>.tiff</code> or <code>.tif</code> stack file  </li>
 <li><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/folder_open_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/folder_open.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/folder_open.png">
</picture> <code>Open folder</code>: select a folder containing <code>.tiff</code> or <code>.tif</code> stack files for batch analysis </li>
 <li><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/imagesmode_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/imagesmode.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/imagesmode.png">
</picture> <code>Open figure</code>: select a <code>.pyfig</code> pickled file saved from a previous PyPOLAR analysis.
For more information on <code>.pyfig</code> files, click <a href="./options/#save-output"> here</a>
 </li>
</ul>



*** 

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/build_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/build.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/build.png">
</picture> select the method of analysis </h2>

**Version:** `2.9.0` or later   

* **`Thresholding`**: Manually define threshold levels and select regions of interest (ROI) within the interface.
* **`Mask`**: Apply external binary segmentation masks to your analysis. 
    * **Action**: Browse and select the folder containing your mask files.
    * **Naming Convention**: The mask filename must be **identical** to the image stack filename.
    * **File Format**: The mask must be a `.png` file.
* **`ROI`**: Apply external ROIs to your analysis. 
    * **Action**: Browse and select the folder containing your ROI files.
    * **Naming Convention**: The ROI filename must be **identical** to the image stack filename.
    * **File Format**: The ROI must be a `.pyroi` (PyPOLAR ROIs) file, a `.roi` (ImageJ) file, or a `.zip` (ImageJ) file.


**Version:** prior to `2.9.0`
   
- `Thresholding (manual)`: thresholding and regions of interest are manually selected for each stack  
- `Thresholding (auto)`: thresholding and regions of interest are selected for the first stack and applied to each stack to be analyzed in batch mode  
- `Mask (manual)`: a binary segmentation mask is applied to the analysis; the name of the segmentation mask has to be identical to the one of the stack with a `.png` extension. The mask file should be in the same folder as the stack.  
- `Mask (auto)`: batch analysis, similar to `Thresholding (auto)` but with a segmentation mask applied to each stack. The mask files should be in the same folder as the stacks.
&nbsp; <p>For <code>Thresholding (auto)</code> and <code>Mask (auto)</code>, the menu icon is changed to <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/build_fill_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/build_fill.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/build_fill.png">
</picture></p>



***

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/roi_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/roi.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/roi.png">
</picture> add one or multiple region(s) of interest (ROI) </h2>

Click <code>Add ROI</code>. This selection is made on the [Thresholding/Mask](https://github.com/cchandre/Polarimetry/wiki/Thresholding-%E2%80%90-Mask) tab;  for more [details on ROIs](https://github.com/cchandre/Polarimetry/wiki/region-of-interest-(ROI))

For polygon-shaped ROIs, click successively the left mouse button.  
For freeform ROIs, click continuously the right mouse button.  
Double click to close the ROI.  


***

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/play_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/play.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/play.png">
</picture> click on <code>Analysis</code> </h2>  

<p>Once the methods and data are selected, click on <code>Analysis</code> to perform the analysis; the icon becomes red <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/pause_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/pause.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/pause.png">
</picture> during the analysis</p>

The analysis is performed with 8 or 16-bit images. In case of 32-bit images, they are converted to 16-bit images before analysis.  

***

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/close_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/close.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/close.png">
</picture> close figures </h2>  

Click on close figures to close all windows containing output figures