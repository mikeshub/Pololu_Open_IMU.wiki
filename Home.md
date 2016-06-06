Welcome to the Pololu_Open_IMU wiki!

I highly recommend not using the arduino "IDE" any more. Instead, use eclipse and have access to modern programming technologies like auto completion and integrated code management. 

http://eclipse.baeyens.it/

Follow the installation instructions on the website. Adding libraries is a little tricky. You have to put them in the right folder with the right format. 

To find the directory to add libraries go to the install directory (probably eclipseArduino) -> arduinoPlugin -> Libraries

For your libraries to be usable in eclipseArduino properly you need to follow the rules for the folders. That is to say the files with the c and h extension must be in a folder with some version number. For clarification check out how the libraries in your arduino "IDE" installation are in folders vs how the libraries in eclipseArduino are in folders. For this project to work with eclipseArduino you will need to add Pololu's drivers for the IMU:

https://github.com/pololu/lsm303-arduino

https://github.com/pololu/lsm303-arduino

//coming soon the drivers for the newer ICs


//Section describing the layout of the sketch

//Section explaining the theory behind the attitude estimators

The future will bring code for the alti IMU, support for the newer IMU boards, and output to use the python visualization software linked by pololu. 