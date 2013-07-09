We currently implement two types of visual features on RGB-depth images (RGB-D) as captured by a Microsoft Kinect or an Asus Xtion PRO LIVE.

![Visualization of a visual feature.](https://github.com/deeplearningais/curfil/raw/master/doc/visual-feature.png)

For a given query pixel `q`, the image feature response is calculated as the difference of two rectangular offset regions on the image channel in the neighborhood around the query pixel.
Extent size `w_i`, `h_i` and relative offset `o_i` of the rectangular region in the image is normalized by the depth at the query pixel. This leads to the effect that the feature gets smaller if applied on pixels that have a larger distance (eg. background pixels).

Feature type `color` uses only color channels to calculate the sum of the rectangular region.
`Depth` features use only the depth channel of the image.