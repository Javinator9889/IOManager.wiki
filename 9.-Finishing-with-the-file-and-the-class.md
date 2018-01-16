It is a good practise to **clean memory and buffers**, also it is very important to do this *with files*: a lot of problems happend when `tooManyOpenFiles` appears.

## Closing files

After *reading* or *writing* to a file, there is no need to keep it opened. There is a method for closing files in *IOManager*:
* `closeFile()` | `int` - *this method cleans buffers and closes files opened, and if it not fails, returns 0. Any other case, returns -1*
* `close()` | `void` - *when this method is called, cleans all buffers and closes files opened, also finalizes instance of IOManager class*

![Closing...](https://github.com/Javinator9889/IOManager/blob/master/pics/close.png)