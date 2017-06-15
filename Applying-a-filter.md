You can apply any of the predefined filters available in ArcV. As of now, there are 4 at your disposal:

```cpp
ARCV_FILTER_TYPE_GAUSSIAN_BLUR
ARCV_FILTER_TYPE_SHARPEN
ARCV_FILTER_TYPE_EDGE_DETECTION
ARCV_FILTER_TYPE_EMBOSS
ARCV_FILTER_TYPE_SOBEL
```

You can call this feature with the following line:

```cpp
Arcv::Matrix<> res = Arcv::Image::applyFilter<ARCV_FILTER_TYPE_XXX>(mat);
```

Original image:

![Lena](http://i.imgur.com/54T7648.png)

| Filter | Output image |
| :--------: | :----------: |
| **ARCV_FILTER_TYPE_GAUSSIAN_BLUR** | ![Blurred Lena](http://imgur.com/V8saZEr.png) |
| **ARCV_FILTER_TYPE_SHARPEN** | ![Sharpened Lena](http://imgur.com/qqTuNgT.png) |
| **ARCV_FILTER_TYPE_EDGE_DETECTION** | ![Edge-detected Lena](http://imgur.com/GnapwmP.png) |
| **ARCV_FILTER_TYPE_EMBOSS** | ![Embossed Lena](http://imgur.com/UpNRv6f.png) |
| **ARCV_FILTER_TYPE_SOBEL** | ![Sobeled Lena](http://imgur.com/1eKSoFj.png) |

This obviously works for any number of channels your image has. As such, an emboss filter applied onto a grayscale image would output:

![Gray embossed Lena](http://imgur.com/OCNLhZK.png)