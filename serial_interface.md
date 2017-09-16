### Parameters

* **port**(string): serial port name
* **baudrate**(integer): serial port baudrate _(default: 9600)_



### Topics
* **serial_io/serial_interface/write_to_serial**(std_msgs/String): _Subscribed_ topic. Message data will be written to serial port.
* **serial_io/serial_interface/readline_from_serial**(std_msgs/String): _Publishing_ topic for incoming data from serial port separated by new line.