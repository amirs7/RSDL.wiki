In order to use RSDL you have to install SDL2 library on your system.

## Mac OS users:

### Primary Method
1. Download the latest SDL2 development library dmg file from the [SDL website](http://www.libsdl.org/download-2.0.php#source)
(currently latest version is 2.0.6)

2. Download SDL2_image development library from this [page](https://www.libsdl.org/projects/SDL_image/)

3. Download SDL2_ttf development library from this [page](https://www.libsdl.org/projects/SDL_ttf/)

4. Now open these dmg files and copy **_SDL2.framework_**,**_SDL2_ttf.framework_** and **_SDL2_image.framework_** files to _/Library/Frameworks_

### Alternative Method

1. Install SDL2 library using [_Homebrew_](https://brew.sh)

       brew install sdl2

2. Install SDL2 Image library

       brew install sdl2_image

3. Install SDL2 TTF library 

       brew install sdl2_ttf


## Linux users:

1. Make sure you have the following _apt-get_ repo:‍ `http://us.archive.ubuntu.com/ubuntu` and your _apt-get_ packages list is up to date.

1.1. Open your repos list with the following command:
     
       sudo nano /etc/apt/sources.list

1.2. Ensure that following line exists in the file, if it does not exist, add it to the file:
   
       deb http://us.archive.ubuntu.com/ubuntu trusty main universe

1.3. Update your _apt-get_ packages list:

      sudo apt-get update

2. Run command below to install SDL2, SDL2_image and SDL2_ttf respectively  

       sudo apt-get install libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev 
 