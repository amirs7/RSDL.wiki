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

* **draw_png(string filename, int x, int y, int width, int height, int angle)**  
Draws a png file like **draw_png** method with specified angle.  
Example:

      win.draw_png("myimage.bmp", 100, 100, 150, 150, 45);

* **show_text(string input, int x, int y, RGB color, string fontAddress, int size)**  
Shows the _input_ string at (x,y) with specified color, font and size.  
Example:

      win.show_text("Hello", 100, 100, RED, "FreeSans.ttf", 14);