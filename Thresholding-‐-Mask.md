# Thresholding/Mask Tab

The **Thresholding/Mask** tab displays the total intensity image (the sum over all angles) of the stack to be analyzed, based on the threshold specified in `ILow`. Note that the [Dark value](./dark-value) is subtracted prior to displaying this intensity.

For general interface navigation, refer to the [Navigation toolbar](https://github.com/cchandre/Polarimetry/wiki/navigation-toolbar) documentation.

---

### Intensity Control (`ILow`)
The `ILow` value determines the threshold for analysis. You can adjust it using the slider or by entering a value manually in the text box. The `ILow` value used during processing is automatically saved in the exported MS Excel file (see the [Options](#options-tab) tab).

---

### Visualization & Tools

<ul>
  <li>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/contrast_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/contrast.png">
      <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/contrast.png" valign="middle" width="30">
    </picture> 
    <strong>Contrast & Transparency:</strong> Adjust visualization contrast using the right-hand slider. Use the <code>Transparency</code> slider to view pixels below the threshold. <em>Note: These settings assist with visualization only and do not affect the final analysis.</em>
  </li>

  <li>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/colorize_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/colorize.png">
      <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/colorize.png" valign="middle" width="30">
    </picture> 
    <strong>Colormap:</strong> Click to toggle the thresholded image colormap between 'hot' and 'gray'.
  </li>

  <li>
    <strong>Background Mode:</strong> Switch between 
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/photo_fill_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/photo_fill.png">
      <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/photo_fill.png" valign="middle" width="30">
    </picture> dark mode or 
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/photo_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/photo.png">
      <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/photo.png" valign="middle" width="30">
    </picture> light mode for the background.
  </li>

  <li>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/open_in_new_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/open_in_new.png">
      <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/open_in_new.png" valign="middle" width="30">
    </picture> 
    <strong>Export Mask:</strong> Save the binary mask as a <code>.png</code>. You can generate masks from ROIs, the intensity threshold, or a combination of both. 
    <blockquote>
      <strong>Note:</strong> Files are exported with the suffix <code>_roi</code> if `ROI`is selected. If <code>per ROI</code> is selected in the `Options` Tab, the masks are exported individually for each ROI with the suffix <code>_roi#</code>. If combined with `Intensity` an additional suffix <code>_intensity</code> is added. To use this mask for future PyPOLAR sessions, remove the suffix so the filename matches the name of the stack exactly.
    </blockquote>
  </li>

  <li>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/format_list_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/format_list.png">
      <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/format_list.png" valign="middle" width="30">
    </picture> 
    <strong>ROI Manager:</strong> Opens the <a href="https://github.com/cchandre/Polarimetry/wiki/roi-manager">ROI Manager</a> for detailed region selection.
  </li>

  <li>
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/multiline_chart_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/multiline_chart.png">
      <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/multiline_chart.png" valign="middle" width="30">
    </picture> 
    <strong>Edge Detection:</strong> Opens the <a href="https://github.com/cchandre/Polarimetry/wiki/edge-detection">Edge Detection</a> window. Use 'Compute' to detect edges from current threshold settings or 'Download' to import an external mask for contour determination.
  </li>
</ul>  


