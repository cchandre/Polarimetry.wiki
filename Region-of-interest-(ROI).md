A region of interest (ROI) is a closed area of an image in which you want to focus your image analysis. You can add as many ROIs as you want before starting the polarimetry analysis. ROIs can be polygon-shaped or freeform. ROIs should not overlap with each other.

<p> For managing ROIs, open the <a href="https://github.com/cchandre/Polarimetry/wiki/roi-manager"> ROI Manager </a> by clicking <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/wiki/format_list_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/format_list.png"  alt=" " align="center" width="30">
  <img alt="" align="center" src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/format_list.png">
</picture></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/wiki/roi_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/roi.png"  alt=" " align="center" width="30">
  <img alt="" align="center" src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/roi.png">
</picture> Add ROI: select an ROI on the <a href="https://github.com/cchandre/Polarimetry/wiki/Thresholding-%E2%80%90-Mask"> Thresholding/Mask </a> tab. Each ROI, once confirmed, is numbered and displayed on the intensity image (<a href="https://github.com/cchandre/Polarimetry/wiki/intensity"> Intensity</a> tab), on the thresholded image (<a href="https://github.com/cchandre/Polarimetry/wiki/Thresholding-%E2%80%90-Mask"> Thresholding/Mask </a> tab) and in the <a href="https://github.com/cchandre/Polarimetry/wiki/roi-manager"> ROI Manager </a>. For each ROI, the thresholding needs to be done *before* drawing the ROI to associate the thresholding intensity with the ROI. This thresholding intensity can be changed a posteriori using the <a href="https://github.com/cchandre/Polarimetry/wiki/roi-manager"> ROI Manager </a> (ILow column). 

For polygon-shaped ROIs, click successively the left mouse button.  
For freeform ROIs, click continuously the right mouse button.   
Double click to close the ROI.  
 
NB: When Add ROI is active, it is not possible to use the navigation toolbar (for, e.g., pan, zoom). First close the ROI before using the navigation toolbar again.  