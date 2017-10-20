# Window

## Methods
* **draw_bmp(string filename, int x, int y, int width, int height)**  
Draws a bmp file with the specified width and height. Top left point of image will be at (x,y).  
Example:

      win.draw_bmp("myimage.bmp", 100, 100, 150, 150);

* **draw_png(string filename, int x, int y, int width, int height)**  
Draws a png file like **draw_bmp** method.  
Example:

      win.draw_png("myimage.bmp", 100, 100, 150, 150);
