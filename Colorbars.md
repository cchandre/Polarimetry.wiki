### 🎨 Colorbar Customization

You can visualize and export customized colorbars using our hosted Jupyter notebook:

[<img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/palette.png" width="30" valign="middle"/> **Open Colorbar Generator (Google Colab)**](https://colab.research.google.com/drive/1Ho8kU1yYrtltQ0xPs5SB9osiB2fRG4SJ?usp=sharing)

#### Colormap Assignments
* **Orientation ($\rho$):** Uses `hsv` or `colorwheel` (colorblind-friendly).
* **Order ($\psi$, $S_2$, $S_4$):** Uses `jet` or `viridis` (colorblind-friendly).
* **Out-of-plane ($\eta$):** Uses `plasma`.

<p align="center">
  <img src="https://raw.githubusercontent.com/cchandre/Polarimetry/master/pypolar/icons/wiki/colorbars.jpg" width="500"/>
</p>

---

### 🔬 Look-Up Tables (LUT) for ImageJ/Fiji

To use PyPOLAR colormaps in Fiji:
1. Download the [LUT files here](https://raw.githubusercontent.com/cchandre/Polarimetry/master/AdditionalFiles/LUT4ImageJ.zip).
2. Place them in your `Fiji.app/luts/` directory.
3. Apply them via `Image > Lookup Tables` after opening your exported `*_ImageJ.tif` file.