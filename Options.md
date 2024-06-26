
## Figures

 The `Show/Save` table lists all display outputs (`Composite`, `Sticks`, `Histogram`, `Intensity`):
  * `Composite` image of the variable *C* displays the values of *C* as color-coded pixels on top of the intensity image using the colors in the colormap.
  * `Sticks` image of the variable *C* displays the values of *C* as color-coded sticks (centered around pixels) on top of the intensity image with a color given by the value of *C* and an orientation given by the value of *&rho;*.
  * `Histogram` displays the histograms of the selected variables *C*. NB: the histograms for the variables *&rho;* (for all methods) and *&eta;* (for `4POLAR 3D`) are displayed as polar histograms.
  * `Intensity` image displays the intensity image of the [Intensity](#intensity-tab) tab with the applied contrast and the selected numbered ROIs.

Check the boxes in the Show column for the figure types to be displayed, and in the Save column for the figures to be saved (as `.tif` files).

***

## Variables

  The `Variables` table lists all the possible variables *C*. Check the boxes for the variables *C* to be displayed and/or saved in the analysis. For `1PF`, `4POLAR 2D`: (&rho;, &psi;). For `CARS`, `SRS`, `2PF`: (&rho;, S<sub>2</sub>, S<sub>4</sub>). For `SHG`: (&rho;, S<sub>SHG</sub>). For `4POLAR 3D`: (&rho;, &psi;, &eta;). The second and third columns display the minimum and maximum values of the variables used for the colorbars of histograms and composite and stick maps. These elements are editable (except for &rho;) if the switch is selected.
  The colormap for &rho; is `hsv` (and `colorwheel` from [Colorcet](https://colorcet.holoviz.org/) for colorblind-friendly visualization). The colormap for &psi;, S<sub>2</sub>, S<sub>4</sub>, S<sub>SHG</sub> is `jet` (and `viridis` for colorblind-friendly visualization). The colormap for &eta; is `plasma`.   
  The format of the figures to be saved is selected using the option menu in the frame `Save output`. 
  
***

## Preferences
  * Checkbox `Axes on figures`: if selected, the pixel numbers on the axes of each figure is displayed (also visible on the `.tif` images if selected).
  
  * Checkbox `Colorbar on figures`: if selected, the colorbar of each composite or stick figure is displayed (also visible on the `.tif` images if selected).
  
  * Checkbox `Colorblind-friendly`: if selected, uses colorblind-friendly colormaps for figure (also used in the `.tif` images if selected).
  
  * Spinners for the number of pixels separating sticks on stick maps: `vertical` = number of pixels separating sticks vertically, `horizontal` = number of pixels separating sticks horizontally (i.e., 1 means every pixel, 2 means every other pixel, etc...); the spinners apply directly to open stick figures.
  
  * Spiiner for the number of bins used in histogrames (default=60). 

  * Button <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/crop.png" alt=" " width="30"/>: click to open the Crop Manager. Enter the x-range (xlim) and y-range (ylim) and then click `Crop` for cropping figures; or click `Get` to get the x-range and y-range of the active figure; click on 'Create ROI' to create a rectangular ROI with the set limit on the active figure; the values are also the ones used in the saved animated gif (see `Save output`). Click on `Reset` to go back to the original x-range and y-range.
  

***

## Miscellaneous tools
* Button <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/query_stats.png" alt=" " width="30"/>: Click this button to visualize the accuracy of the fitting per pixel. The selection of the pixel is done on the composite figure of &rho;. 

* Button <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/merge.png" alt=" " width="30"/>: Click this button to merge the histograms of the variables selected in the Variables table. Select the folder containing the `.mat` files to be concatenated. 

 * Checkbox `per ROI`: if selected, the results are displayed and saved separately for each ROI; otherwise, the results are displayed and saved by grouping all ROIs. 

***

## Save output

  The `Save output` table lists the saving options: `Data (.pykl)` for saving data as a compressed pickle file (to download as `Open analysis` in the download selection), `Data (.mat)` for saving the values of the variables for each pixel used in the analysis as a MATLAB `.mat` file, `Mean values (.xlsx)` for saving the mean values of the variables in a MS Excel file, and `Movie (.gif)` for an animated gif file of the stack or a region of the stack. Use the Crop Manager to define this region.
  Note that the stem (i.e., filename without the extension) of the saved files is the stem of the analyzed polar stack. If the same polar stack is used for multiple analyses, the data are appended in the same MS Excel file.
  Using the option menu `Figures`, select the format of the figures to be saved (as selected in the Figures table for the variables selected in the Variables table). Possible formats are `.pdf` (default), `.png`, `.jpeg`, `.tif` and `.pyfig` (for later use in `Open figure`). 

 * <img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/delete_forever.png" alt=" " width="30"/> reinitializes the `Show/Save` and `Variable` tables.


*Convention for the origin of the angles*: The orientation angles &rho; (for sticks and histograms) are computed counter-clockwise in the field of view using the convention specified in the following image. Please also note the numbering of the pixels in the horizontal and vertical axes. 

<img src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/convention.png" alt=" " width="300"/>

For 4POLAR methods, the orientation angles &eta; (for sticks and histograms) are computed such that 0&deg; corresponds to being perpendicular to the image plane and 90&deg; to being parallel to the image plane. 