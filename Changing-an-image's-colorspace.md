With ArcV, it is extremely easy to modify an image's colorspace. It just requires one function call, where the parameter `mat` is an image:

```cpp
Arcv::Matrix<float> res = Arcv::Image::changeColorspace<ARCV_COLORSPACE_XXXXX>(mat);  // "mat" is an Arcv::Mat (or Arcv::Matrix<>)
```

The template `ARCV_COLORSPACE_XXXXX` is to be subsituted with any of the following values:

```cpp
ARCV_COLORSPACE_GRAY        // Grayscale
ARCV_COLORSPACE_GRAY_ALPHA  // Grayscale with alpha channel
ARCV_COLORSPACE_RGB         // Red/Green/Blue, standard colorspace
ARCV_COLORSPACE_RGBA        // RGB with alpha channel
ARCV_COLORSPACE_HSV         // Hue/Saturation/Value, useful in case of color thresholding
```

And here goes! Just write your image to a file if you want to see the result:

```cpp
Arcv::Image::write("output.png", res);
```

Original image (simple RGB colorspace):

![Lena](http://i.imgur.com/54T7648.png)

| Colorspace | Output image |
| :--------: | :----------: |
| **ARCV_COLORSPACE_GRAY** | ![Lena Grayscale](http://i.imgur.com/XKsYARW.png) |
| **ARCV_COLORSPACE_HSV** | ![Lena HSV](http://imgur.com/7VU4NR5.png) |

_Note: HSV's output is not meant to be shown, this is why the result is nonsense._