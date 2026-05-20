# Tutorial 5: Interactive figure exploration, cropping, and colorbar customization
[Watch Tutorial 5](https://media.githubusercontent.com/media/cchandre/Polarimetry/master/pypolar/tutos/Tutorial5.mp4)
### 1. Interactive figure exploration
* **Edit figures:** In the _Options_ tab, look for the _Preferences_ panel.
    * Choose whether you want to display the axes and colorbars in the displayed figures by selecting the respective buttons. If needed, use colorblind-friendly colorbars by selecting the respective button. 
    * Choose how many sticks you want to show/save (e.g., sticks for every pixel or sticks every other pixel) by using the respective spinners for the _x_ and _y_ axes.
    * Choose the bin number of histograms by using the respective spinner.
>[!NOTE] 
>All features are interactive and apply both to shown and saved figures.
* **Hover data:** When exploring _Composite_ and _Sticks_ figures, move your mouse over specific pixels to see the calculated values for the respective variables. Hover over histogram bins to see the counts and variable values for that bin.
* **Use the navigation toolbar:** Every figure includes a standard navigation toolbar at the bottom:
    * _Home_: Reset to the original view.
    * _Pan/Zoom_: Click to zoom into the image or to scroll across zoomed regions.
    * _Save_: Manually export the current view as an image file.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1a.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1a.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1b.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1b.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1c.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1c.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1d.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1d.png" height="150"/></a>
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1e.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_1e.png" height="150"/></a>
</p>

---

### 2. Using the Crop Manager
* **Open the Crop Manager:** Click the _Crop Manager_ button at the bottom of the _Preferences_ panel in the _Options_ tab.
* **Get axis limits:** Display the _x_ and _y_ axis limits of any active image figure by clicking the _Get_ button.  
* **Crop figures:**
    * Enter the _x_ and _y_ axis limits in the _xlim_, _ylim_ boxes to crop all image figures using these limits.
    * Alternatively, use the zoom and pan tools of the navigation bar of the image figure of interest to select the region to crop. Click the _Crop_ button to apply the same crop to all image figures. This allows visualization of all variables (e.g., $\rho$, $\psi$ for 1PF) in the exact same regions of the respective _Composite_ or _Sticks_ figures. 
    * Reset the original axis limits by clicking _Reset_.
* **Create ROI from crop (optional):** You can convert your current zoom/crop limits into a rectangle ROI by clicking _Create ROI_.
* **Resize figures:** To optimize your workspace when managing multiple figure windows, resize your figure of interest and click _Resize_ to match all other figures to its dimensions. Select or update the reference figure at any time by double-clicking it before hitting the _Resize_ button.

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_2.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_2.png" height="150"/>
  </a>
</p>

---

### 3. Customizing colorbars
Click the palette button at the bottom right of the _Options_ tab to customize the colorbars used for displaying variable values. This opens a [Jupyter notebook](https://colab.research.google.com/drive/1Ho8kU1yYrtltQ0xPs5SB9osiB2fRG4SJ?usp=sharing) when you can visualize colorbars and personalize their appearance (horizontal, vertical, or polar; label position; figure and font size; number of ticks; colorblind-friendly etc).

<p align="center">
  <a href="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_3.png"><img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/tutos/Tuto5_3.png" height="150"/>
  </a>
</p>