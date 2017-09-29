You can apply a threshold over an image to find pixels that match the values you've chosen. As of now, thresholding is only available for images with 3 or 4 channels.

```cpp
Arcv::Matrix<float> res = Arcv::Image::threshold(mat, 0.f, 15.f, 50.f, 150.f, 50.f, 150.f);  // "mat" is an Arcv::Mat (or Arcv::Matrix<>)
```

The values passed as parameters are obviously yours to decide. You can apply this function on an RGB(A) image, but it makes more sense here to threshold over an HSV one.

HSV image:

![Lena HSV](http://imgur.com/7VU4NR5.png)

Thresholded image (with above values):

![Thresholded Lena](http://imgur.com/QXya2oC.png)