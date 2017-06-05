## About this library ##
FVlib_OpenLog is a library for Arduino that allows you working with the OpenLog SD module of SparkFun. 
* [SparkFun OpenLog Module](https://learn.sparkfun.com/tutorials/openlog-hookup-guide?_ga=2.242176450.1512791388.1494231994-873906672.1487935701)
* [OpenLog Wiki](https://github.com/sparkfun/OpenLog/wiki/Command-Set)

Just giving a name of the file to record, it looks up for the last session, and adds the information you want to store there, being aware to do not pass de 3GB of file size (4GB) is the maximum. If 3GB are reached, a new logging file will be created. This library is meant to be robust and stable to avoid losing logging data. 
## Functions and constructor description ##
### Constructor openLog(HardwareSerial &_port, unsigned int __MBfileSizeLimit__) ###
#### Parameters ####
* HardwareSerial &_port: The name of your serial, e.g. "Serial", "Serial1", etc.
* unsigned int __MBfileSizeLimit__: The file size limit of your logging files. You should avoid getting to close to 4GB. e.g. 3500.
### Function byte appendToLastLoggingSession(String __loggingFileName__, String __textToAppend__) ###
#### Description ####
This function makes few checks before logging to ensure data will be recorded, and this takes up time. So it is not meant for use in continuous and fast logging.
#### Parameters ####
* String __loggingFileName__: The logging file name prefix. e.g. if you want to have logging session files with the prefix "GPS" + # + ".txt" you will need to pass "GPS". The suffix ".txt is not editable. 
    * GPS1.txt
    * GPS2.txt
    * GPS3.txt
    * so on...
*  String __textToAppend__: The new line that will be append at the bottom of the file. e.x. "5/6/2017,09:17,41.390205,2.154007"
#### Returns ####
* 0: if everything was Ok
* 1: if there was some Error (maybe disk full)




