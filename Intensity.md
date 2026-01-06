# Intensity Tab

The intensity tab displays the total intensity (total = sum over the polarization angles) image of the stack to be analyzed if the `Stack` slider in the lower right part of the tab is set to 'T', or the image *n* of the stack if the value of the `Stack` slider is set to *n*. The selected dark value has been removed from the total intensity (see [Dark value](./dark-value) for more information on the computation of the dark value).  

Information on the Navigation toolbar can be found [here](https://github.com/cchandre/Polarimetry/wiki/navigation-toolbar).

<ul>
  <li><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/contrast_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/contrast.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/contrast.png">
</picture> The contrast can be adjusted with the contrast slider on the right hand side of the tab. This value of the contrast will be used in the intensity images in the figures, but does not affect the analysis. </li>

  <li> <p> Click the <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/square_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/square.png"  alt=" " align="center" width="30">
  <img alt="" align="center" width="30" src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/square.png">
</picture> button to display the angle (in deg) and the length (in number of pixels) of the segment selected on the intensity image. In order to display the distance in &mu;m, enter the length of a pixel in nm in the entry box right below. The angle is defined counter-clockwise in the field of view (see <a href="./orientation-convention"> Angle orientation</a>). Click the left mouse button to select the start and end of this segment. 

> [!NOTE]
> Click the square button at any time to exit the line segment drawing mode.
When the square button is active, it is not possible to use the navigation toolbar (for, e.g., pan, zoom). First draw the line segment, or click again the square button, before using the navigation toolbar again.   </p>

</li>

</ul>

  The lower left part of the tab indicates the name of the stack to be analyzed.
