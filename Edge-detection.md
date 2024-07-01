Edge detection aims at identifying edges, defined as curves in an image at which the image brightness changes sharply or has discontinuities. The purpose of detecting sharp changes in image brightness is to capture important events and changes in properties of the image, such as cell boundaries and contours.

<p> The activation of the edge detection creates a new tab `Edge detection` in the right panel of the PyPOLAR app, in which the <a href="#parameters" > parameters</a> of the edge detection can be tuned. The button <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/wiki/multiline_chart_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/multiline_chart.png"  alt=" " align="center" width="30">
  <img alt="" align="center" src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/multiline_chart.png">
</picture> becomes blue when activated. </p>

The edges are displayed as blue lines on the thresholded image. 

*** 

## Method

To compute the edges, the Canny edge detector `cv2.Canny` is used with two parameters `low threshold` and `high threshold` (see [Edge Detection](#parameters) tab) after a first Gaussian blur `cv2.GaussianBlur` of the image (with (5, 5) as width and height of the kernel - the standard deviations are calculated from the kernel size, see [OpenCV](https://docs.opencv.org/) for more details). The contours are determined from the edges using `cv2.findContours` (with the contour retrieval mode `cv2.RETR_TREE` and contour approximation algorithm `cv2.CHAIN_APPROX_NONE`). The contours shorter than `Length` defined in the [Edge Detection](#parameters) tab are discarded. 

The obtained contours are smoothed out using a Savitzky-Golay filter [`scipy.savgol_filter`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.savgol_filter.html) with third-order polynomials and a window length defined by `Smoothing window` (in pixels) in the [Edge Detection](#parameters) tab. 

From these smooth contours, the angles and the normal to the contours are computed. The angles &rho; with respect to the contours are computed in a layer around the contours defined by `Layer width` (in pixels) in the [Edge Detection](#parameters) tab. There is the possibility to slightly move away from the contour by changing `Distance from contour` in the [Edge Detection](#parameters) tab. All the selected figures involving &rho; are duplicated using the relative values of &rho; with respect to the contours.  

<p> To close the edge detection module, click the (blue) button <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/wiki/multiline_chart_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/multiline_chart.png"  alt=" " align="center" width="30">
  <img alt="" align="center" src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/multiline_chart.png">
</picture>. The button <picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/wiki/multiline_chart_w.png" alt=" " align="center" width="30">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/multiline_chart.png"  alt=" " align="center" width="30">
  <img alt="" align="center" src="https://github.com/cchandre/Polarimetry/blob/master/pypolar/icons/multiline_chart.png">
</picture> goes back to orange. </p>

For more information on the Canny edge detection, click [here](https://docs.opencv.org/4.x/da/d22/tutorial_py_canny.html) and [here](https://en.wikipedia.org/wiki/Canny_edge_detector)

*** 

## Parameters

* `Low threshold`: integer between 0 and 255 - hysteresis thresholding value used in the Canny edge detector: edges with intensity gradients below this value are not edges and discarded
* `High threshold`: integer between 0 and 255 - hysteresis thresholding value used in the Canny edge detector: edges with intensity gradients larger than this value are sure to be edges
* `Length`: minimum length of a contour (in pixels)
* `Smoothing window`: length in pixels of the window used for the smoothing (using a Savitzky-Golay filter [`scipy.savgol_filter`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.savgol_filter.html))

#### Layer

* `Distance from contour`: number of pixels separating the contour from the layer
* `Layer width`: width of the layer in the neighborhood of the contour (in pixels)