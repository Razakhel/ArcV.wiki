You can apply any of the predefined filters available in ArcV. As of now, there are 4 at your disposal:

```cpp
ARCV_FILTER_TYPE_GAUSSIAN_BLUR
ARCV_FILTER_TYPE_SHARPEN
ARCV_FILTER_TYPE_EDGE_ENHANCEMENT
ARCV_FILTER_TYPE_EMBOSS
ARCV_FILTER_TYPE_SOBEL
```

You can call this feature with the following line:

```cpp
Arcv::Matrix<float> res = Arcv::Image::applyFilter<ARCV_FILTER_TYPE_XXX>(mat);
```

Original image:

![Lena](http://i.imgur.com/54T7648.png)

| Filter | Output image |
| :--------: | :----------: |
| **ARCV_FILTER_TYPE_GAUSSIAN_BLUR** | ![Blurred Lena](http://imgur.com/pEpyIz1.png) |
| **ARCV_FILTER_TYPE_SHARPEN** | ![Sharpened Lena](http://imgur.com/60JOVVv.png) |
| **ARCV_FILTER_TYPE_EDGE_ENHANCEMENT** | ![Edge-enhanced Lena](http://imgur.com/a0jAZLL.png) |
| **ARCV_FILTER_TYPE_EMBOSS** | ![Embossed Lena](http://imgur.com/60JOVVv.png) |
| **ARCV_FILTER_TYPE_SOBEL** | ![Sobeled Lena](http://imgur.com/q1BFO6f.png) |

This obviously works for any number of channels your image has. As such, an emboss filter applied onto a grayscale image would output:

![Gray embossed Lena](http://imgur.com/JE9jk9t.png)