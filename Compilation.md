## Dependencies
Whichever IDE you choose to build the code, all library dependencies list in [Prerequisites](Prerequisites) will need to be aligned for successful compilation. 

### PlatformIO
PlatformIO might be the simplest method to get this code built since all dependencies are already pre-declared in this projects' [platformio.ini file](https://github.com/jjssoftware/iD8266/blob/master/platformio.ini#L15). This means that PlatformIO should take care of automatically installing all dependent libraries.

### Eclipse
Library dependencies are configured in Eclipse as include directories via the Project Properties -> C/C++ General -> Paths and Symbols dialog

<img alt="Eclipse" src="https://github.com/jjssoftware/jjssoftware.github.io/blob/master/assets/img/Screenshot%202018-02-03%2010:46:55.png" width="350" />

### Arduino IDE
One way to get all of the dependent libraries aligned in the Arduino IDE is:
1. Download each library zip from github for all of the libraries listed in the dependencies list in [Prerequisites](Prerequisites) into a "zips" folder on local
2. Install each of these libraries into the Arduino IDE using the Sketch -> Include Library -> Add Zip Library option

<img alt="Arduino IDE" src="https://github.com/jjssoftware/jjssoftware.github.io/blob/master/assets/img/Screenshot%202018-02-03%2010:51:06.png" width="350" />
