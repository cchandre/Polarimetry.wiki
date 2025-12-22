A **Region of Interest (ROI)** is a closed area within an image used to isolate specific data for analysis. You can define multiple polygon or freeform ROIs before starting the polarimetry analysis. 

> [!IMPORTANT]
> To ensure accurate data, ROIs should not overlap with one another.

<p>To manage your selections, open the <a href="https://github.com/cchandre/Polarimetry/wiki/roi-manager"> ROI Manager</a> by clicking the 
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/format_list_w.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/format_list.png">
  <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/format_list.png" valign="middle" width="30">
</picture> icon. </p>

### How to add an ROI

<ol>
  <li>
    <strong>Threshold First:</strong> Adjust the thresholding intensity on the 
    <a href="https://github.com/cchandre/Polarimetry/wiki/Thresholding-%E2%80%90-Mask">Thresholding/Mask</a> 
    tab <strong>before</strong> drawing. This associates the current <code>ILow</code> value with that specific ROI.
    <ul>
      <li><em>Note: You can later modify this value in the <code>ILow</code> column of the ROI Manager.</em></li>
    </ul>
  </li>

  <li>
    <strong>Activate Tool:</strong> Click the <strong>Add ROI</strong> button 
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/roi_w.png">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/roi.png">
      <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/roi.png" valign="middle" width="30" alt="Add ROI Icon">
    </picture>.
  </li>

  <li>
    <strong>Draw on Image:</strong>
    <ul>
      <li><strong>Polygon Shape:</strong> Click the <strong>left mouse button</strong> successively to place vertices.</li>
      <li><strong>Freeform Shape:</strong> Click and hold the <strong>right mouse button</strong> to draw manually.</li>
      <li><strong>Close ROI:</strong> <strong>Double-click</strong> to complete the shape.</li>
    </ul>
  </li>
</ol>

Once confirmed, each ROI is numbered and visible on the [Intensity](https://github.com/cchandre/Polarimetry/wiki/intensity) tab, the Thresholding/Mask tab, and within the ROI Manager list.  
 
> [!NOTE]
> When `Add ROI` is active, it is not possible to use the navigation toolbar (for, e.g., pan, zoom). First close the ROI, or click again the button `Add ROI`, before using the navigation toolbar again.  
When `Add ROI` is active, whether in the middle of drawing an ROI or not, click again the button to stop using it. 