# Crop Manager

The **Crop Manager** provides a centralized interface to explore and edit the figures. Using the manager ensures that the exact same regions can be tracked accurately across different figures.

  <p> Open the manager by clicking the 
<picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/crop_w.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/crop.png">
    <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/crop.png" alt="Crop Icon" align="center" width="30">
   icon. </p>

  <ul>
    <li>enter the axis limits, x-range (xlim) and y-range (ylim), of interest in the entry boxes by clicking enter after entering each value. The new axis limits are automatically applied to all displayed figures associated with the last stack if the toggle <code>for all</code> is off, and to all displayed figures if this toggle is on. </li>
    <li>click a reference figure, then click <code>Get</code> to display its axis limits (xlim and ylim)</li>
    <li>click <code>Crop</code> to crop figures according to the displayed axis limits</li>
    <li>double-click a reference figure, then click <code>Resize</code> to match all other figures to its size</li>
    <li>click on <code>Create ROI</code> to create a rectangular ROI with the displayed axis limits; the values are also the ones used in the saved animated gif (see <code>Save output</code>)</li>
    <li>click on <code>Reset</code> to reset axis limits to their original values</li>
  </ul>
</li>

</ul>
