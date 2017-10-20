# Window

## Methods
### **draw_bmp(string filename, int x, int y, int width, int height)**  
Draws a bmp file with the specified width and height. Top left point of image will be at (x,y).  
Example:

      win.draw_bmp("myimage.bmp", 100, 100, 150, 150);

### **draw_png(string filename, int x, int y, int width, int height)**  
Draws a png file like **draw_bmp** method.  
Example:

      win.draw_png("myimage.bmp", 100, 100, 150, 150);

### **draw_png(string filename, int x, int y, int width, int height, int angle)**  
Draws a png file like **draw_png** method with specified angle.  
Example:

      win.draw_png("myimage.bmp", 100, 100, 150, 150, 45);

### **show_text(string input, int x, int y, RGB color, string fontAddress, int size)**  
Shows the _input_ string at (x,y) with specified color, font and size.  
Example:

      win.show_text("Hello", 100, 100, RED, "FreeSans.ttf", 14);

### **draw_bg(string input, int x, int y)**  
Draws background with image file form the (x,y) point
Example:

      win.draw_bg("background.jpg", 100, 100);

### **draw_point(int x, int y, RGB color)**  
Draws a point at (x,y) point with specified color.
Example:

      win.draw_point(100, 100, BLUE);

### **draw_line(int x1, int y1, int x2, int y2, RGB color)**  
Draws a line from point (x1,y1) to (x2,y2) with specified color.
Example:

      win.draw_line(0, 0, 100, 100, RED);

### **draw_rect(int x, int y, int width, int height, RGB color)**  
Draws a rectangle from point (x,y) with specified width, height, color.
Example:

      win.draw_rect(100, 100, 50, 100, BLUE);

### **fill_rect(int x, int y, int width, int height, RGB color)**  
Draws a rectangle from point (x,y) with specified width, height filled with color.
Example:

      win.fill_rect(100, 100, 50, 100, BLUE);

### **update_screen()**  
Updates the window to the drawings.(call this method after all of your calls to draw or fill methods to update the screen) 
Example:

      win.update_screen();

### **clear()**  
Clears the entire screen.
Example:

      win.clear();

### **pollForEvent()**  
Returns the last event happened in window

      Event event = win.pollForEvent();

# Event
Event objects are returned by window _pollForEvent_ method. You can get event data or event type from event.

### **type()**  
Returns type of event.  
It can be one the following types:  
* **NA**: Returned when no event has been happened in window.
* **LCLICK**: Returned when mouse left button clicked.
* **RCLICK**: Returned when mouse right button clicked.
* **LRELEASE**: Returned when mouse left button released.
* **RRELEASE**: Returned when mouse right button released.
* **MMOTION**: Returned mouse cursor moved.
* **KEY_PRESS**: Returned a keyboard key pressed.

### **mouseX()**  
Returns the recent mouse horizontal location in window.  
Returns -1 if event is a keyboard key press.

      int mouse_x_location;
      if(event.type() == LCLICK )
         mouse_x_location = event.mouseX();

### **mouseY()**  
Returns the recent mouse vertical location in window.  
Returns -1 if event is a keyboard key press.

      int mouse_y_location;
      if(event.type() == MMOTION )
         mouse_y_location = event.mouseX();

### **pressedKey()**  
Returns the character of pressed keyboard key.  
Returns -1 if event is not a keyboard key press.

      char pressedChar;
      if(event.type() == KEY_PRESS )
         pressedChar = event.pressedKey();

