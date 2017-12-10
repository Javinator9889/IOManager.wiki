In Java, reading from keyboard is a bit *complicated*. Now, with this method, you can read **almost everything**:

`readKeyboard(String displayMessage, Object saveVar)` | `Any` (*int, char, String, etc*)

This method **requieres** `saveVar` in order to know *what type of var you want to read*. It gets this information from Object class, and compares to the different types you can read from keyboard:
* Integer
* Character
* String
* Byte
* Long
* Float
* Double
* Boolean
* Short
* Characters array

### Usage

![Read from keyboard](https://github.com/Javinator9889/IOManager/blob/master/pics/readKeyboard.png)