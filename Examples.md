# Text Input

In this tutorial you implement a text input with dynamic background using RSDL library.


### Steps:
1. At first create a window with window constructor:

       window win(WINDOW_WIDTH, WINDOW_HEIGHT);
2. Now write a `get_input` function to get text input and draw background and then returns the input. We pass _window_ to this function and print the input text in output.

       cout<<get_input(win)<<endl;
3. Now declare a struct which contains square details:

       struct Square
       {
         int x,y;
         int v_x,v_y;
         int width,height;
       };
 
4. Now we implement get_input function

        string get_input(window& win)
        {
	     string inputString = "";
         Square square;
         square.x = 50;
         square.y = 60;
         square.v_x = 1;
         square.v_y = -1;
         square.width = 40;
         square.height = 40;
         move_square(square);
         draw_in_window(win, "  Your name: "+inputString+getCursor(age), square);
         return inputString;
        }
* At first we have declared _inputString_ variable to store the string user entered and at the end of the function we have returned it.( we will implement user input string later).
Now we declare a _Square_ and initialize its fields. then we assume there is a _move_square_ function which moves the square in the window and a _draw_in_window_ function which draws the string and square in the window.
But this will move and draw the square once, so we have add an infinite loop to do these works continuously.

        string get_input(window& win)
        {
	     string inputString = "";
         Square square;
         square.x = 50;
         square.y = 60;
         square.v_x = 1;
         square.v_y = -1;
         square.width = 40;
         square.height = 40;
         while(true)
         {
          move_square(square);
          draw_in_window(win, "  Your name: "+inputString+getCursor(age), square);
         }
         return inputString;
        }

