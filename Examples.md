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
 
4. Next we implement get_input function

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
         draw_in_window(win, inputString, square);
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
          draw_in_window(win, inputString, square);
         }
         return inputString;
        }
* Now in order to have a control on drawings and window updates, we add a constant delay with _Delay_ function.
We call delay constant **tick**.

        string get_input(window& win)
        {
	     string inputString = "";
         const int tickDuration = 10;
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
          draw_in_window(win, inputString, square);
          Delay(tickDuration);
         }
         return inputString;
        }
* We left _get_input_ function here to implement _move_square_ function.

5. We define _move_square_ function as follows:

        void move_square(Square& square)
        {
          square.x += square.v_x;
          square.y += square.v_y;
        }

* Now we change this function to handle reflection of square when colliding with window borders.

        void move_square(Square& square)
        {
          square.x += square.v_x;
          square.y += square.v_y;
          if(collision_with_horizontal_border(square))
            square.v_y = -square.v_y;
          if(collision_with_vertical_border(square))
            square.v_x = -square.v_x;
        }

6. Next we define _collision_with_horizontal_border_ function as follows:
        
        bool collision_with_horizontal_border(Square square)
        {
          return square.y<= 0 || square.y > WINDOW_HEIGHT-square.height;
        }

7. Now we define _collision_with_vertical_border_ function as follows:
        
        bool collision_with_vertical_border(Square square)
        {
          return square.x <= 0 || square.x > WINDOW_WIDTH-square.width;
        }

8. Next we handle keyboard inputs:
8.1. At first we have to poll for event form window:

        Event event = win.pollForEvent();
8.2. Then we check if the event's type is _KEY_PRESS_ or not:

        if(e.type() == KEY_PRESS) 