# Text Input

In this tutorial you implement a text input with dynamic background using RSDL library.


### Steps:
1. At first create a window with window constructor:

       window win(WINDOW_WIDTH, WINDOW_HEIGHT);
2. Now write a `get_input` function to get text input and draw the background the returns the input, then pass the 
window to it and print out its return value:

       cout<<get_input(win)<<endl;
3. Declare a string to store user input:

       string inputString = "";

4. 
