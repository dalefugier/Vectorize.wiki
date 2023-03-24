Vectorize is a free, open source image tracing plug-in for Rhino 8.

<img width="128" height="128" src="https://github.com/dalefugier/Vectorize/raw/main/Bonus/Vectorize.png">

Vectorize uses the famous [Potrace](http://potrace.sourceforge.net/) by Peter Selinger, whose application transforms a bitmap into a soft, scalable image made up of vectors. 

Vectorize is released under the [GNU General Public License](https://github.com/dalefugier/Vectorize/blob/master/LICENSE) (GPL, or “free software”). 

Use Rhino's `PackageManager` command to download and install the latest version.

## Usage

1. Run the `Vectorize` command.

2. Select one of the supported image file types:

- Bitmap (.bmp)
- GIF (.gif)
- JPG (.jpg, .jpeg)
- PNG (.png)
- TIFF (.tif, .tiff)

3. Set the vectorize parameters.

4. Click `OK`.

## Vectorize parameters

<img src="https://github.com/dalefugier/Vectorize/raw/main/Bonus/Command.png">

### Threshold

Bitmap thresholding parameter, used to weight colors to either black or white.

The default value is 0.45. The range is from 0.0 to 1.0.

### Speckles

Used to de-speckle the bitmap to be traced by removing all curves whose enclosed area is below the given threshold.

The default for the parameter is 2, and the range is from 0 to 100.

### Smooth corners

The threshold for the detection of corners. It controls the smoothness of the traced curve. 

The default is 1.0, and the range is from 0.0 (polygon) to 1.34 (no corners).

### Optimize

Optimize paths by replacing sequences of Bézier segments with single segments. Larger values tend to decrease the number of segments, at the expense of less accuracy. For most purposes, the default value is a good tradeoff between space and accuracy.

The default is 0.2, and the range is from 0.0 to 1.0. 

### Include border

Include a rectangle curve that bounds the extends of the bitmap.

## Output

The image's horizontal and vertical pixel-per-inch and scale are determined, and the output curves based on these values and the active model’s unit system. The hope is to create curves of a reasonable size.

All output curves are closed, and therefore the endpoint of the final segment also coincides with the starting point of the first one. 

Output curves are grouped for easy selection and transformation.
