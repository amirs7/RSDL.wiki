# Compile RSDL Library

RSDL library contains two files: [`rsdl.hpp`](https://github.com/amirs7/RSDL/blob/master/src/rsdl.hpp) and [`rsdl.cpp`](https://github.com/amirs7/RSDL/blob/master/src/rsdl.cpp).
In order to use this library you have to compile `rsdl.cpp` and include `rsdl.hpp` in your codes.  

## Mac OS users
At first you have to uncomment lines 9, 10 and 11 in `rsdl.hpp`. Also comment lines 13, 14 and 15.    
To compile `rsdl.cpp` on mac, you have to compile it with `-framework` option to include _SDL2_, _SDL2_image_ and _SDL2_ttf_ libraries.Run the following command:

      g++ [your cpp files] rsdl.cpp -framework SDL2 -framework SDL2_image -framework SDL2_ttf


## Linux users
At first you have to uncomment lines 13, 14 and 15 in `rsdl.hpp`. Also comment lines 9, 10 and 11.    
To compile `rsdl.cpp` on linux systems, you have to compile it with `-l` option to include _SDL2_, _SDL2_image_ and _SDL2_ttf_ libraries.Run the following command:

      g++ [your cpp files] rsdl.cpp -l SDL2 -l SDL2_image -l SDL2_ttf