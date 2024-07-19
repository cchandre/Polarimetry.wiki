The ROI Manager helps you edit, select, tag and save [regions of interest (ROI)](https://github.com/cchandre/Polarimetry/wiki/region-of-interest-(ROI)) for a facilitated use of ROIs and for future uses. 


<p> Click <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/wiki/format_list_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/format_list.png"  alt=" " align="center" width="30">
  <img alt="" align="center" src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/format_list.png">
</picture> to open the ROI Manager. </p>
    
 - `ROI`: displays the index of the ROI, as displayed in the intensity and thresholding/mask images **and saved in the MS Excel**.
 - `name`: to be entered by the user as a tag of the specific ROI; it will be saved in the MS Excel.
 - `group `: to be entered by the user as a tag of the specific group the ROI belongs to; it will be saved in the MS Excel.
 - `select`: select the ROIs to be considered in the analysis.
 - `delete`: select the ROIs to be permanently deleted (then click the button `Delete` to actually delete them and update the table and images).
 - (for versions < 2.5) Button `Commit`: click this button to commit the changes made to the labels of the ROIs (names, groups and selection).
**remove the Commit info?**
 - Button `Save`: save the information on all the ROIs as a binary `.pyroi` file. **Mention that this takes into account the associated thresholding intensity per ROI.**
**Also mention (probably in the Thresholding tab info) that when doing both ROI and intensity, one has to do first intensity then ROI!**
 - Button `Load`: load the ROIs from a binary `.pyroi` file.
 - Button `Delete`: permanently deletes all the ROIs selected in `delete`; ROIs are renumbered in the ROI Manager and in the intensity and thresholding/mask images.

Use the toggle header to select or deselect all ROIs. 