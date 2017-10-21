# Text Input

In this tutorial you implement a text input with dynamic background using RSDL library.
[The code](https://github.com/amirs7/RSDL/blob/master/examples/textInput.cpp) for this example is at _examples/textInput.cpp_.


### Steps:
1. At first create a window with window constructor:

       window win(WINDOW_WIDTH, WINDOW_HEIGHT, WINDOW_TITLE);
2. Now write a `run_input_capture_window` function to get user input and draw background and then returns the input. We pass _window_ to this function and print the input text in output.  
So the main will look like this:

       int main()
       {
         window win(WINDOW_WIDTH, WINDOW_HEIGHT, WINDOW_TITLE);

         string input_string;
         run_input_capture_window(win, input_string);

         cout<<input_string<<endl;
       }

3. Now declare a struct which contains square details:

       struct Square
       {
         int x,y;
         int v_x,v_y;
         int width,height;
       };

4. Next we implement `run_input_capture_window` function

       string run_input_capture_window(window& win, string& input_string)
       {
          Square square = create_square(50, 60, 1, -1, 40, 40);

          move_square(square);

          win.clear();
          draw_square(win, square);
          draw_string(win, prepare_output_text(input_string));
          win.update_screen();
          
          Delay(TICK_DURATION);
        }

        return input_string;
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
8.3. If a key has been pressed, depending on the pressed key, we have to add or remove a character from _inputString_ variable

    if(event.type() == KEY_PRESS)
	{
	  if(event.pressedKey() == BACK_SPACE)
          erase_char(inputString);
	  else if(event.pressedKey() == RETURN)
	     break;
	  else
          add_char(inputString, event.pressedKey());
	}
9. Define _add_char_ as follows:

       void add_char(string& inputString, char c)
        {
          if(inputString.size() < 10)
           inputString+= c;
        }

10. _erase_last_char_ define as follows:

        if(inputString.size() > 0)
          inputString.erase(inputString.size()-1);

11. Now we implement _draw_in_window_ function:

        void draw_in_window(window& win, string inputStringWithCursor, Square square)

11.1. First we have to draw the background:

       win.draw_bg("examples/assets/background.jpg",0,0);

11.2. Then we draw the square using _draw_rect_ method:

       win.draw_png("examples/assets/square.png", square.x, square.y, square.width, square.height,45);

11.3. Next we draw the input placeholder and string:

       win.fill_rect(100, 100, 400 - 1, 50 - 1, RED);
       win.show_text(inputStringWithCursor, 100, 100, WHITE, "examples/assets/FreeSans.ttf",30);

11.4 Finally we call _update_screen_, and _clear_ methods:
(Note that you only need to call _clear_ when string you pass to _show_text_ is changing)

         void draw_in_window(window& win, string inputStringWithCursor, Square square)
         {
          win.draw_bg("examples/assets/background.jpg",0,0);
          win.draw_png("examples/assets/square.png", square.x, square.y, square.width, square.height,45);
          win.fill_rect(100, 100, 400 - 1, 50 - 1, RED);
          win.show_text(inputStringWithCursor, 100, 100, WHITE, "examples/assets/FreeSans.ttf",30);
          win.update_screen();
          win.clear();
        }

12. Finally _get_input_ look like this:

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
              Event event = win.pollForEvent();
              if(event.type() == KEY_PRESS)
	      {
         	  if(event.pressedKey() == BACK_SPACE)
                    erase_char(inputString);
         	  else if(event.pressedKey() == RETURN)
	          break;
        	  else
                 add_char(inputString, event.pressedKey());
	     }
          move_square(square);
          draw_in_window(win, inputString, square);
          Delay(tickDuration);
         }
         return inputString;
        }
