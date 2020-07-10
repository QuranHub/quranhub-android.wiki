This is just a brief overview of the way we display the Quran pages images in the app and how we do things like aya selection & highlighting.

## 1. Displaying Quran Pages
Quran images are lazy-loaded in a `ViewPager`. There’re two versions of images for the two popular recitations; Hafs & Warsh.  
Quran images are located at:
- For Hafs: http://quran.gplanet.tech/hafs/images/page_number.png
- For Warsh: http://quran.gplanet.tech/warsh/images/page_number.png  

Where _page_number_ ranges between 1 & 604, inclusive.

## 2. Quran Metadata DB
![Aya table image](https://github.com/QuranHub/quranhub-android/blob/master/docs/images/wiki/quran_metadata_db_aya_columns.png)  
_Aya table_

The important columns to talk about in the Aya table are `x`, `y`, `xw` & `yw`.
- `x` The x-coordinate of the end of the aya on the image.
- `y` The y-coordinate of the end of the aya on the image.
- `xw` Same as x, but for the Warsh images.
- `yw` Same as y, but for the Warsh images.

As a side note here, the coordinates of the beginning of the aya aren’t specified as they can be inferred by being the end of the previous aya or by being the beginning of the page (i.e. top-right corner of the image).  
![Quran aya coordinates image](https://github.com/QuranHub/quranhub-android/blob/master/docs/images/wiki/quran_aya_coordinates.png)  
_The coordinates of the aya number 2 as specified in Aya table for Hafs (Note the exact place of the small red dot)._

Also, an additional note is that the Quran metadata DB doesn’t accurately match the images used either for Hafs or Warsh. That is why we need offsets & margins in our calculations to make it fit as seen in the app code.

## 3. Page Scaling
The specified aya coordinates in the Quran metadata DB are for the original image dimensions. When you change the size & dimensions of the images, it’s important to track the scale factor used.  
The page scaling handles portrait & landscape orientations.

```java
if (screenWidth != imageWidth) {
    scaleFactor = screenWidth / originalImageWidth;
    imageWidth = screenWidth;
    imageHeight *= scaleFactor;
}

if (deviceOrientation == "portrait" && imageHeight > screenHeight) {
    scaleFactor = screenHeight / originalImageHeight;
    imageHeight = screenHeight;
    imageWidth *= scaleFactor;
}
```

## 4. Selecting Aya
Simplified algorithm:
```java
Aya [] pageAyas = getAyaAtPage(page_number);
for (Aya aya : pageAyas) {
    if (click.y within aya.height && click.x within aya.width) {
        currentAya = aya;
        prevAya = prevAya;
    }
}
```

## 5. Highlighting Aya
Simplified algorithm:
```java
x = currentAya.x * scaleFactor;
y = currentAya.y * scaleFactor;
prevX = isFirstAyaInPage? end : prevAya.x * someFactor;
prevY = isFirstAyaInPage? top : prevAya.y * someFactor;

/* note end & top above are fixed coordinates. They are the coordinates of the
Aya bounding box.

----start----------------top------------------end------
|                                                      |
|                                                      |
|                                                      |
|                                                      |
|                                                      |
-------------------------bottom------------------------
*/

while(y > prevY) {
    drawShadowOnLine();
    y -= ayaHeight;
}
```

![Aya highlighting image](https://github.com/QuranHub/quranhub-android/blob/master/docs/images/wiki/aya_highlighting.png)  
_Figure 3 Highlighting of aya number 2_
