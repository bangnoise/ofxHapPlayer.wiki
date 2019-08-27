1. Do, first, download RealSense SDK from https://github.com/IntelRealSense/librealsense
2. Following instructions on this page - https://github.com/IntelRealSense/librealsense/blob/master/doc/installation_osx.md
3. Installing homebrew in terminal using info from this link - https://brew.sh/
4. Installing libusb using homebrew.
5. Installing vulcan using homebrew - - - - - Error: Cask 'vulkan-sdk' is unavailable: No Cask with this name exists.
6. Found a solution here - https://github.com/IntelRealSense/librealsense/issues/3653 - Use the following command instead - brew cask install apenngrace/vulkan/vulkan-sdk. Seems to be working
7. Installing latest CMake - has to be >= 3.8 - - - https://cmake.org/download/ 
8. Following part 4 - “Generate Xcode files” -First 2 steps are fine. 3rd step - get error - - -bash: cmake: command not found
9. It seems cmake is not linked - Trying solution here - https://stackoverflow.com/questions/32185079/installing-cmake-with-home-brew - Got the following error: Error: Could not link: /usr/local/share/man/man1/brew.1   Please delete these paths and run `brew update`.    Error: Could not link: /usr/local/share/doc/homebrew     Please delete these paths and run `brew update`.       Warning: cmake 3.15.1 is already installed, it's just not linked     You can use `brew link cmake` to link this version.
10. Ignoring the errors and trying `brew link cmake` 
11. Trying cmake command from RealSense Mac install step 4.3 again - - - working!
12. Step 5 - make the project - 	•	make -j - Didn’t seem to work. Had to restart machine as mac as it froze (ran out of memory). It seemed to have finished though. Might be a libusb linkage error.