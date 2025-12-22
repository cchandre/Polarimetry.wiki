<p> <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/blob/master/pypolar/icons/palette_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/palette.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/palette.png">
</picture> click this button to open a Jupyter notebook (hosted in Google Colab) to visualize, customize and save the colorbars used in PyPOLAR. This Jupyter notebook can be found <a href="https://colab.research.google.com/drive/1Ho8kU1yYrtltQ0xPs5SB9osiB2fRG4SJ?usp=sharing"> here</a>. </p>

The Jupyter notebook generates the colorbar which is used to display the data. Each variable (see [Polarimetry methods](./polarimetry-methods) for more details) has two associated colormaps, the main (default) one and the colorblind-friendly one. 

- The colormap for orientation angles &rho;, &rho;<sub>contour</sub> and &rho;<sub>angle</sub>, is `hsv` (and `colorwheel` from [Colorcet](https://colorcet.holoviz.org/) for colorblind-friendly visualization). 

- The colormap for &psi;, S<sub>2</sub>, S<sub>4</sub>, S<sub>SHG</sub> is `jet` (and `viridis` for colorblind-friendly visualization). 

- The colormap for &eta; is `plasma`.   

<div align="center">
<img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/colorbars.jpg" alt=" " width="500"/>  
</div>

The options for the displayed colorbar are:
- **colorbar type:** 'horizontal' (for all variables), 'vertical' (for all variables), 'polar90' (for &eta;, &rho;<sub>contour</sub> and &rho;<sub>angle</sub>) and 'polar180' (for &rho;, &rho;<sub>contour</sub> and &rho;<sub>angle</sub>)
- **color:** 'k' (black), 'w' (white), or any other color to be entered manually (see [matplotlib documentation](https://matplotlib.org/stable/gallery/color/named_colors.html) for more a complete list)
- **label side:** 'none' (for no labels displayed), 'right' or 'left' (for vertical colorbars), 'top' or 'bottom' (for horizontal colorbars)
- **colorblind:** True or False; use the colorblind-friendly colormap if True
- **number of ticks:** number of ticks and labels to be used on the colorbar
- **figure size:** size of the figure to be displayed (in inches)
- **aspect ratio:** ratio between the largest side and the smallest side of the colorbar to be displayed
- **font size:** size of the font for the tick labels
- **font:** font used for the tick labels; possibilities include 'DejaVu Sans', 'DejaVu Sans Mono', 'Liberation Sans', 'Liberation Sans Narrow', 'STIXGeneral'
- **font style:** style of the font to be used for the tick labels; possibilities are 'bold' and 'normal'
- **save extension:** the colorbar is saved using the extension specified here; possibilities are '.tif' and '.png'; click the folder icon on the left side of the notebook to locate the file
- **resolution:** resolution of the image saved in the file

# [<img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/fiji.svg" alt=" " width="50"/>](https://imagej.net/software/fiji/) Colormaps used in PyPOLAR for ImageJ 

The PyPOLAR `.tif(ImageJ)` format saves a composite image of the intensity image and the composite image.

The colormaps used in PyPOLAR can be downloaded <a id="raw-url" href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/AdditionalFiles/LUT4ImageJ.zip">here</a> for their use as look-up tables in [ImageJ](https://imagej.net/software/fiji/).

It should be noted that the first color of the LUTs used for displaying NaN (as for not assigned pixels) is black. 

To apply the LUT to the composite image, open the `*_ImageJ.tif` file in ImageJ. Select the channel with the variable values and select the LUT of interest through `File`>`Import`>`LUT`. Then use the `Image`>`Adjust`>`Brightness/Contrast` window to set the display range to the min and max values used for analysis in PyPOLAR. To add the look-up tables (LUTs) to the LUT drop-down menu of the ImageJ toolbar, drag and drop the `.lut` files to the `ImageJ\LUTs` folder and restart ImageJ. 
