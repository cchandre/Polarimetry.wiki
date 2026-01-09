# Tutorial 2: Masks and ROI Management

This tutorial covers advanced pixel selection techniques, including using predefined binary masks and managing Regions of Interest (ROIs).

---

## 1. Initial Setup and Image Loading

* **Setup:** Choose the experimental method and file to analyze as described in **Step 1 of Tutorial 1**.

---

## 2. Option A: Pixel Selection Using a Predefined Binary Segmentation Mask

* **Select Mask Mode:** Select **Mask** from the tool dropdown menu in the left panel.
* **Select Mask File:** Browse and select the folder containing your mask file. 
    > **Note:** The mask file must be a **.png** with a filename identical to the image stack filename. 
* **Verification:** Once imported, the pixels contained in the mask will appear in the **Thresholding/Mask** tab.

---

## 3. Option B: Pixel Selection by Manual ROI Creation

* **Activate Draw Mode:** Navigate to the **Thresholding/Mask** tab. Click the **Add ROI** button in the left panel to enable the drawing tool.
* **Draw ROI:** Manually draw the regions of interest (ROIs) directly on the image. Click the **Add ROI** button again at any time to exit the drawing mode.
* **ROI Visibility:** Each confirmed ROI is numbered and visible on the **Intensity** tab, the **Thresholding/Mask** tab, and within the **ROI Manager** list.
* **ROI Manager:** Click the **ROI Manager icon** in the right panel of the **Thresholding/Mask** tab to open the list.
* **Combine with Thresholding:** To combine intensity thresholding with ROIs, adjust the threshold intensity ($I_{low}$) before drawing; each ROI can maintain a unique $I_{low}$ value, which will also be listed in the ROI Manager.
* **Save ROI (Optional):** Click **Save** in the ROI Manager to save the defined ROIs as a **.pyroi** file. These can be reused later by using the **Load** button within the ROI Manager.

---

## 4. Option C: Pixel Selection by Importing Predefined ROIs

* **Compatibility:** PyPOLAR supports native **.pyroi** files, as well as **.roi** or **.zip** files generated in ImageJ/Fiji.
* **Loading via Menu:** Select **ROI** from the tool dropdown menu in the left panel to browse for your file. 
    > **Note:** The ROI filename must be identical to the image stack filename.
* **Loading via Manager:** Alternatively, load ROIs directly within the **ROI Manager** using the **Load** button.

---

## 5. Interacting with the ROI Manager

* **Explore and Modify:** The index number of the ROI is used in the Excel export. You can manually renumber these if necessary. 
* **Selection:** Specific ROIs can be selected or deselected for analysis in the ROI Manager; these appear interactively in the **Intensity** and **Thresholding/Mask** tabs. 
* **Deletion:** If an ROI is permanently deleted, the remaining regions are renumbered automatically. 
* **Data Persistence:** $I_{low}$ values and labels added and displayed in the ROI Manager are saved in the **.pyroi** file and in the final Excel file.

---

## 6. Analysis and Results

* **Configure Analysis:** Set your experimental parameters, variables to calculate, and output files as described in **Step 3 of Tutorial 1**. 
* **Individual ROI Results:** If results need to be displayed individually for each ROI, click **per ROI** in the **Options** tab to generate histograms and Excel reports for individual ROIs. 
* **Toggle View:** The **per ROI** feature is interactive; clicking it again will pool all ROI data into a single result.
* **Analyze:** Click the **Analysis** button in the left panel. Explore figures as described in **Step 4 of Tutorial 1**.