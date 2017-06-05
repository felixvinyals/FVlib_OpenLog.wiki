## About this library ##
FVlib_OpenLog is a library for Arduino that allows you working with the OpenLog SD module of SparkFun. 
* [SparkFun OpenLog Module](https://learn.sparkfun.com/tutorials/openlog-hookup-guide?_ga=2.242176450.1512791388.1494231994-873906672.1487935701)
* [OpenLog Wiki](https://github.com/sparkfun/OpenLog/wiki/Command-Set)

Just giving a name of the file to record, it looks up for the last session, and adds the information you want to store there, being aware to do not pass de 3GB of file size (4GB) is the maximum. If 3GB are reached, a new logging file will be created. This library is meant to be robust and stable to avoid losing logging data. 

## SD Configuration ##
The SD card must contain a "config.txt" file with the following lines:
> 9600,26,3,2,0,0,0

> baud,escape,esc#,mode,verb,echo,ignoreRX

Check Sparkfun OpenLog Wiki for more details. [OpenLog Wiki](https://github.com/sparkfun/OpenLog/wiki/Command-Set)

## Hardware Configuration ##
The maximum amount of current consumption of the module is 6mA (while actively writing on the SD), due this low consumption we'll power the Vcc pin with the arduino. This will allow the library restart (power down and up) the module if it stops responding. Check the wiring e.g.:
![](https://preview.ibb.co/mXrrqv/fvlib_Open_Log.jpg)


## Functions and constructor description ##
### Constructor openLog(HardwareSerial &_port, byte _openLogVCCpin, boolean _verboseMode) ###
#### Parameters ####
* HardwareSerial **&_port**: The name of your serial, e.g. "Serial", "Serial1", etc.
* byte **_openLogVCCpin**: You can connect the OpenLog to some digital pin of the Arduino. So the library can restart the module if it does not respond. 
* boolean _verboseMode:
    * True: verbose enabled, useful for debugging the library
    * False: verbose disabled

### Function byte appendToLastLoggingSession(String __loggingFileName__, String __textToAppend__, unsigned int __MBfileSizeLimit__) ###
#### Description ####
This function makes few checks before logging to ensure data will be recorded, and this takes up time. So it is not meant for use in continuous and fast logging.
#### Parameters ####
* String __loggingFileName__: The logging file name prefix. e.g. if you want to have logging session files with the prefix "GPS" + # + ".txt" you will need to pass "GPS". The suffix ".txt is not editable. Sessions go from 1 to 9.
    * GPS1.txt
    * GPS2.txt
    * GPS3.txt
    * so on...
*  String __textToAppend__: The new line that will be append at the bottom of the file. e.x. "5/6/2017,09:17,41.390205,2.154007"
* unsigned int __MBfileSizeLimit__: The file size limit of your logging files. You should avoid getting to closed to 4GB. e.g. 3500.
#### Returns ####
* 0: if everything was Ok
* 1: if there was some Error
* 2: No available space. Delete some logging sessions




