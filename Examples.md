# Text Input

In this tutorial you implement a text input with dynamic background using RSDL library.
[The code](https://github.com/amirs7/RSDL/blob/master/examples/textInput.cpp) for this example is at _examples/textInput.cpp_.


### Steps:
1. At first create a window with window constructor:

       window win(WINDOW_WIDTH, WINDOW_HEIGHT, WINDOW_TITLE);
2. Now write a `run_input_capture_window` function to get user input and draw background and then returns the input. We pass window to this function and print the input text in output.  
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



* At first we created a square with `create_square` function which returns a _Square_ struct:  

      Square create_square(int x, int y, int v_x, int v_y, int width, int height) {
        Square square;
        square.x = x;
        square.y = y;
        square.v_x = v_x;
        square.v_y = v_y;
        square.width = width;
        square.height = height;
        return square;
      }

* Then we assume that there is a `move_square` function which moves the square in the window.  
After that we try to draw the square, background and string in window:
  * At first we clear the window:  

        win.clear();
  * Then we use `draw_square` and `draw_string` functions to draw them in window.

        draw_square(win, square);
        draw_string(win, prepare_output_text(input_string));  
  * Then we update the window using _update_screen_ method:

          win.update_screen();


* But this will move and draw the square once, so we add an infinite loop to do it continuously. So there should be a `quit_flag` to indicate when we have to break the loop.
Also we call  `process_rsdl_input` function to handle user input.
    void run_input_capture_window(window& win, string& input_string)
    {
      Square square = create_square(50, 60, 1, -1, 40, 40);
      bool quit_flag = false;

      while(!quit_flag) {
        //Input Section
        process_rsdl_input(win, quit_flag, input_string);

        //Simple Logic
        move_square(square);

        //Draw Section
        win.clear();
        draw_all_shapes(win, square);
        draw_string(win, prepare_output_text(input_string));
        //Update the current window.
        win.update_screen();

        //Delay your program for specific amount time.
        Delay(TICK_DURATION);
      }
    }
* Next, to have a control on drawings and window updates, we add a constant delay with `Delay` function.
We call delay constant **tick**.

      void run_input_capture_window(window& win, string& input_string)
      {
        Square square = create_square(50, 60, 1, -1, 40, 40);
        bool quit_flag = false;

        while(!quit_flag)
        {
         //Input Section
         process_rsdl_input(win, quit_flag, input_string);

         //Simple Logic
         move_square(square);

         //Draw Section
         win.clear();
         draw_all_shapes(win, square);
         draw_string(win, prepare_output_text(input_string));
         //Update the current window.
         win.update_screen();

         //Delay your program for specific amount time.
         Delay(TICK_DURATION);
      }
    }

5. Now define `move_square` function as follows:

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

        collide_with_horizontal_border(square);
        collide_with_vertical_border(square);
      }

6. Next define `collide_with_horizontal_border` function as follows:

        void collide_with_horizontal_border(Square& square)
        {
          if (square.y<= 0 || square.y > (WINDOW_HEIGHT - square.height) )
            square.v_y = -square.v_y;
        }

7. Now we define `collide_with_vertical_border` function as follows:

        void collide_with_vertical_border(Square& square)
        {
          if (square.x <= 0 || square.x > (WINDOW_WIDTH - square.width) )
            square.v_x = -square.v_x;
        }


8. Next we define `process_rsdl_input` function:

* At first we have to poll for events in window:

      Event event = win.pollForEvent();

* Then we check if the event's type is _KEY_PRESS_ or not:

      if(e.type() == KEY_PRESS)
* If a key has been pressed, depending on the pressed key, we have to add or remove a character from `input_string`:

      if(event.pressedKey() == BACK_SPACE)
        erase_last_char(input_string);
      else
      {
        if(event.pressedKey() == RETURN)
          quit_flag = true;
        else
          add_char(input_string, event.pressedKey());
      }

9. Define `add_char` as follows:

       void add_char(string& input_string, char c)
        {
          if(input_string.size() < MAX_STRING_LENGTH)
           input_string+= c;
        }

10. `erase_last_char` define as follows:

        void erase_last_char(string& input_string)
        {
          if(input_string.size() > 0)
              input_string.erase(input_string.size() - 1);
        }

11. Then we implement `draw_string` function:

        void draw_string(window& win, string text)
        {
          win.show_text(text, 100, 100, WHITE, FONT_FREESANS, 30);
        }

12. Next define `prepare_output_text`:

        string prepare_output_text(string input_string)
        {
          return "  Your name: " + input_string;
        }

13. Finally define `draw_dynamic_background` to draw background image and the square in window:

        void draw_dynamic_background(window& win, Square square)
        {
          win.draw_bg(IMG_BACKGROUND, 0, 0);
          win.draw_png(IMG_SQUARE, square.x, square.y, square.width, square.height, 45);
          win.fill_rect(100, 100, (400 - 1), (50 - 1), RED);
        }
