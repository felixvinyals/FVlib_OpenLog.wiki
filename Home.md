## About this library ##
This library allows you working with the OpenLog SD module of SparkFun. 
* [SparkFun OpenLog Module](https://learn.sparkfun.com/tutorials/openlog-hookup-guide?_ga=2.242176450.1512791388.1494231994-873906672.1487935701)
* [OpenLog Wiki](https://github.com/sparkfun/OpenLog/wiki/Command-Set)

Just giving a name of the file to record, it looks up for the last session, and adds the information you want to store there, being aware to do not pass de 3GB of file size (4GB) is the maximum. If 3GB are reached, a new logging file will be created. This library is meant to be robust and stable to avoid losing logging data. 
## Functions and constructor description ##
### Constructor openLog(HardwareSerial &_port, unsigned int MBfileSizeLimit) ###
* HardwareSerial &_port: The name of your serial, e.g. "Serial", "Serial1", etc.
* unsigned int MBfileSizeLimit: The file size limit of your logging files. You should avoid getting to close to 4GB. e.g. 3500.



