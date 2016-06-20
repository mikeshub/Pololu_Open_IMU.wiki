Welcome to the Pololu_Open_IMU wiki!

I highly recommend not using the arduino "IDE" any more. Instead, use eclipse and have access to modern programming technologies like auto completion and integrated code management. Though there are some speed bumps. 

http://eclipse.baeyens.it/

Follow the installation instructions on the website. Adding libraries is a little tricky. You have to put them in the right folder with the right format. 

To find the directory to add libraries go to the install directory (probably eclipseArduino) -> arduinoPlugin -> Libraries

For your libraries to be usable in eclipseArduino properly you need to follow the rules for the folders. That is to say the files with the c and h extension must be in a folder with some version number. For clarification check out how the libraries in your arduino "IDE" installation are in folders vs how the libraries in eclipseArduino are in folders. For this project to work with eclipseArduino you will need to add Pololu's drivers for the IMU:

https://github.com/pololu/lsm303-arduino

https://github.com/pololu/lsm303-arduino

https://github.com/pololu/lsm6-arduino

https://github.com/pololu/lis3mdl-arduino

The current state of the project uses the "Mahoney" filter. I am going to add to the project the "Madgwick" filter for use with the 32 bit boards. I will also add a basic attitude estimator for the 10dof units.

The future will bring code for the alti IMU.

To get the due to work with arduinoEclipse I had to add an environment variable that was A.TOOLS.BOSSAC.SERIAL.PORT.FILE with the value ${JANTJE.COM_PORT}
