The ROI Manager helps you edit, select, tag and save [regions of interest (ROI)](https://github.com/cchandre/Polarimetry/wiki/region-of-interest-(ROI)) for a facilitated use of ROIs and for future uses. 


<p> Click <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/wiki/format_list_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/format_list.png"  alt=" " align="center" width="30">
  <img alt="" align="center" src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/format_list.png">
</picture> to open the ROI Manager. </p>
    
 - `ROI`: displays the index of the ROI, as displayed in the intensity and thresholding/mask images and saved in the MS Excel; this numbering can be changed by the user
 - `ILow`: value of the thresholding intensity used for the ROI (which can be changed by the user); it will be saved in the MS Excel; when loading ROIs from [ImageJ/Fiji](https://imagej.net/software/fiji/), `ILow` is 0 by default and should be changed if needed
 - `label 1`, `label 2`, `label 3`: labels to be entered by the user as tags of the specific ROI; it will be saved in the MS Excel
 - `select`: select the ROIs to be considered in the analysis
 - `delete`: select the ROIs to be permanently deleted (then click the button `Delete` to actually delete them and update the table and images)
 - Button `Save`: save the information on all the ROIs as a PyPOLAR ROI `.pyroi` file; the saved ROIs also contain the associated thresholding intensity for each ROI
 - Button `Load`: load the ROIs from a PyPOLAR ROI `.pyroi` file, or from an [ImageJ/Fiji](https://imagej.net/software/fiji/) ROI `.zip` or `.roi` file; for ROIs loaded from [ImageJ/Fiji](https://imagej.net/software/fiji/), `label 1` is the name of the ROI in [ImageJ/Fiji](https://imagej.net/software/fiji/) and can be changed
 - Button `Delete`: permanently deletes all the ROIs selected in `delete`; ROIs are renumbered in the ROI Manager and in the intensity and thresholding/mask images

Use the toggle header to select or deselect all ROIs. 