
## Figures

 The `Show/Save` table lists all display outputs (`Composite`, `Sticks`, `Histogram`, `Intensity`):
  * `Composite` image of the variable *C* displays the values of *C* as color-coded pixels on top of the intensity image using the colors in the colormap. For a list of variables for each polarimetry method, click [here](https://github.com/cchandre/Polarimetry/wiki/polarimetry-methods)
  * `Sticks` image of the variable *C* displays the values of *C* as color-coded sticks (centered around pixels) on top of the intensity image with a color given by the value of *C* and an orientation given by the value of *&rho;*
  * `Histogram` displays the histograms of the selected variables *C*. NB: the histograms for the variables *&rho;* (for all methods) and *&eta;* (for `4POLAR 3D`) are displayed as polar histograms
  * `Intensity` image displays the intensity image of the [Intensity](https://github.com/cchandre/Polarimetry/wiki/intensity) tab with the applied contrast and the selected numbered ROIs

Check the boxes in the Show column for the figure types to be displayed, and in the Save column for the figures to be saved. The format of the figures to be saved is selected using the option menu in the frame [`Save output`](#save-output). 


***

## Variables

  The `Variables` table lists all the possible variables *C*. Check the boxes for the variables *C* to be displayed and/or saved in the analysis. See the list of variables for each polarimetry method [here](https://github.com/cchandre/Polarimetry/wiki/polarimetry-methods). The second and third columns display the minimum and maximum values of the variables used for the colorbars of histograms and composite and stick maps. These elements are editable (except for &rho;) if the toggle is activated.
  
  The colormaps for each variable are detailed [here](https://github.com/cchandre/Polarimetry/wiki/polarimetry-methods).  
 

***

## Preferences
<ul>
  <li> Checkbox <code>Axes on figures</code>: if ticked, the pixel numbers on the axes of each figure are displayed on the showed or saved figure images </li>

  <li> Checkbox <code>Colorbar on figures</code>: if ticked, the colorbar of each composite or stick figure is displayed on the showed or saved figure images </li>
  
  <li> Checkbox <code>Colorblind-friendly</code>: if ticked, uses colorblind-friendly colormaps on the showed or saved figure images </li>
  
  <li> Spinners for the number of pixels separating sticks on stick maps: <code>vertical</code> = number of pixels separating sticks vertically, <code>horizontal</code> = number of pixels separating sticks horizontally (i.e., 1 means every pixel, 2 means every other pixel, etc...); the spinners apply directly to open stick figures </li>
  
  <li> Spinner for the number of bins used in histograms (default=60) </li>

 <li> 
  Button 
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/crop_w.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/crop.png">
    <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/crop.png" alt="Crop Icon" align="center" width="30">
  </picture>: click to open the Crop Manager
  <ul>
    <li>enter the x-range (xlim) and y-range (ylim) in the entry boxes</li> 
    <li>click <code>Get</code> to get the x-range and y-range of the active figure</li>
    <li>click <code>Crop</code> for cropping figures to the same xlim and ylim as the active figure</li>
    <li>click <code>Resize</code> to resize all the figure windows to the same size as the active figure</li>
    <li>click on <code>Create ROI</code> to create a rectangular ROI with the set limit on the active figure; the values are also the ones used in the saved animated gif (see <code>Save output</code>)</li>
    <li>click on <code>Reset</code> to go back to the original x-range and y-range.</li>
  </ul>
</li>

</ul>

***

## Miscellaneous tools
<ul>
<li> Button <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/query_stats_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/query_stats.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/query_stats.png">
</picture>: Click this button to visualize the accuracy of the fitting per pixel. The selection of the pixel is done on the composite figure of &rho;. </li>

<li> Button <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/wiki/merge_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/merge.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/merge.png">
</picture>: Click this button to merge the histograms of the variables selected in the Variables table. Select the folder containing the <code>.mat>/code> files to be concatenated. </li>

<li> Checkbox <code>per ROI</code>: if ticked, the results in histograms and in the excel files are displayed and saved separately for each ROI; otherwise, the results are displayed and saved by grouping all ROIs. It acts interactively on displayed histograms of grouped ROIs to convert them to histograms per ROI and vice versa. </li>

</ul>

***

## Save output

  The `Save output` table lists the saving options: `Data (.mat)` for saving the values of the variables for each pixel used in the analysis as a MATLAB `.mat` file, `Mean values (.xlsx)` for saving the mean values of the variables in a MS Excel file, and `Movie (.gif)` for an animated gif file of the acquired stack or a region of the stack. Use the Crop Manager to define this region.
  Note that the stem (i.e., filename without the extension) of the saved files is the stem of the analyzed polar stack. If the same polar stack is used for multiple analyses, the data are appended in the same MS Excel file. For a single ROI, its `ILow` and labels are displayed in the MS Excel file only if `perROI` is clicked.
  Using the option menu `Figures`, select the format of the figures to be saved (as selected in the Figures table for the variables selected in the Variables table). Possible formats are `.pdf` (default), `.png`, `.jpeg`, `.tif`, `.tif(ImageJ)` (for later use in [ImageJ/Fiji](https://imagej.net/software/fiji/)) and `.pyfig` (for later use in `Open figure` in PyPOLAR). The `.tif(ImageJ)` format saves a composite image of the intensity image and the composite image of the variable values per analyzed pixel. To save figures in the `.tif(ImageJ)` format, `Save` for the `Composite` image must be selected.

`.pyfig` files are PyPOLAR files storing (as a pickled file) all information on the produced figures during an analysis. This is used for minor changes in the layout of the produced figures (such as zooming, cropping, removing axes, changing colormaps, removing colorbars...)  without redoing the analysis from scratch. A `.pyfig` file of the composite image displays the value of the selected variable (e.g., rho, psi...) per pixel in the image.

<p> <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/palette_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/palette.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/palette.png">
</picture> click this button to open a Jupyter notebook to visualize, customize and save the colorbars used in PyPOLAR. This Jupyter notebook can be found <a href="https://colab.research.google.com/drive/1Ho8kU1yYrtltQ0xPs5SB9osiB2fRG4SJ?usp=sharing"> here</a>. For more details on this Jupyter notebook and the options to generate the colorbars, click <a href='./colorbars'> here</a> </p>

<p> <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/delete_forever_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/delete_forever.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/delete_forever.png">
</picture> reinitializes the <a href="#figures"> Show/Save</a> and <a href="#variables"> Variables</a> tables. </p>

