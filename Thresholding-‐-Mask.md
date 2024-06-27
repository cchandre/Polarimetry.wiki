  The thresholding/mask tab displays the total intensity (total = sum over the angles) image of the stack to be analyzed with a threshold specified in `ILow`. The selected dark value has been removed from the intensity (see [Advanced](https://github.com/cchandre/Polarimetry/wiki/Advanced-options) tab for more information on the dark).

Information on the Navigation toolbar can be found [here](https://github.com/cchandre/Polarimetry/wiki/navigation-toolbar).

  The value of `ILow` can be modified with the `ILow` slider. The entry box displays the selected `ILow` which can also be entered manually. The value of `ILow` used for the analysis is saved in the MS Excel file (see `Save output` in [Options](#options-tab) tab).

  * <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/contrast.png" alt=" " align="center" width="30"/> For improved visualization, the contrast can be adjusted with the slider on the right hand side of the tab. The selected contrast does not affect the analysis. 

  The component of the image below the intensity threshold can be visualized in transparency using the `Transparency` slider. The selected transparency does not affect the analysis.

  * <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/palette.png" alt=" " align="center" width="30"/>: click this button to change the colormaps used in the thresholded image ('hot' or 'gray').

 * For improved visualization, a dark <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/photo_fill.png" alt=" " align="center" width="30"/> or light <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/photo.png" alt=" " align="center" width="30"/> mode can be selected for the background.

* <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/open_in_new.png" alt=" " align="center" width="30"/> exports the binary mask in a `.png` format. Three options to create the masks: using selected ROIs only, using the image above threshold, or a combination of both (component of the image above threshold and inside selected ROIs). The file name of the exported mask includes the suffix `_mask` to avoid overwriting an existing mask for the same file. To use it for further analysis, remove this suffix.

* <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/multiline_chart.png" alt=" " align="center" width="30"/>: Click the (orange) button <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/multiline_chart.png" alt=" " align="center" width="30"/> to open a window for the determination of the edges of the thresholded image (click 'Compute') as displayed in the [Thresholding/Mask](https://github.com/cchandre/Polarimetry/wiki/Thresholding-%E2%80%90-Mask) tab, or the contours of the dowloaded image (click 'Download'); see [Edge detection](https://github.com/cchandre/Polarimetry/wiki/edge-detection) for more details
