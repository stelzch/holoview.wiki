# Writing scripts

The main functionality of HoloView are its *processing* features.
Because it is hard or nearly impossible to include the numerous parameters and algorithms the user might want to apply to the captured image, HoloView uses a scripting approach, where the user writes the analysis code himself.
However, there will be a standard boilerplate if you are either too lazy or unfamiliar with the python language. In this case: do not worry, it is easy to get started.

### Python?
Python is a programming language that lets you work quickly and integrate systems more effectively. No really, it is easy to learn for beginners, flexible during daily use and well-supported among the different OS.
If you still have not opened a google search for that exciting new thing, have a link: [https://www.python.org](python.org)

## Modules
Yes, the python standard library is pretty great for most users, but in our case, we need ways to manipulate, analyze and display images. Of course it is possible to write these tools yourself, but for convenience we won't reinvent the wheel today: Some smart python users out there have already written great libraries for our needs.
Here is a list with the modules you can use when writing scripts inside *HoloView*.

| Name | Python module | Description | Link |
|------------|------------------------|--------------------------------------------------------------|---------------------------------------------|
| Numpy | `np` | n-dimensional arrays and corresponding manipulation methods | [numpy.org](http://www.numpy.org) |
| Matplotlib | `matplotlib` and `plt` | 2D plotting library with all kinds of visualization routines | [matplotlib.org](http://www.matplotlib.org) |
| OpenCV | `cv2` | library for computer vision - plenty algorithms | [opencv.org](http://www.opencv.org) |
| Pillow | `PIL` | basic image manipulation routines | [python-pillow.org](https://python-pillow.org)|


## Variables
Of course, to be abled to output something cool, your little script needs some input as well. The following table lists and explains the variables you can use:

|Name|Purpose|
|----|-------|
|img|The image that you previously captured as np.ndarray (2d array of numbers)|
|width|The width of the captured image in pixels|
|height|The height of the captured image in pixels|
|output_vars|A python `dict` where you can store variables to present|
|output_figs|A python `dict` for matplotlib figures to be displayed in *HoloView*|

## Examples
### 1. Simple image display

```python
figure1 = plt.figure()  # Create new matplotlib figure
plt.imshow(image)

# Output the figure
output_figs["Image 1"] = figure1
```
And that's basically it! Copy this example into the script editor in *HoloView*, take a picture and hit that *Run* button and you're ready to go.
So what happens here? Well, first we create a figure using matplotlibs *pyplot* submodule. Its syntax might seem familiar to you if you have been working with Matlab or Octave before.
Then, we put the image the script receives inside the figure and output it to a tab called *Image 1*.

### 2. Desaturate image
In this example, we are going to desaturate the image first using OpenCV and putting the gray-version onto another tab.

```python
# Convert the image from the RGB colorspace to a single channel
gray_image = cv2.cvtColor(image, cv2.COLOR_RGB2GRAY)

figure1 = plt.figure()  # Create new matplotlib figure
plt.imshow(image)

figure2 = plt.figure()  # And another figure
plt.imshow(gray_image, cmp='gray')  # Try removing that cmp parameter and watch the colors go crazy!

# Output the figure
output_figs["Color Image"] = figure1
output_figs["Gray Image"] = figure2
```