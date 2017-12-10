When you *open a file*, its content is saved in **IOManager** class (as internal params). So, for *reading/writing*, you need these implemented methods:
* `readLine()` | `String` - *reads current line in file*
* `countLines()` | `long` - *returns the amount of lines of the file*
* `resetFile()` | `void` - *reopen the file for viewing new changes in it*
* `fWrite(Object message)` | `void` - *writes `message` inside the file buffer*
* `fWriteln()` | `void` - *writes new line into the file buffer*
* `fWriteln(Object message)` | `void` - *writes `message` inside the file buffer and add a new line at the end*
* `fWriteb(String message)` | `void` - *writes a bytes-object inside the file buffer*
* `fWriteb(byte[] message)` | `void` - *writes a bytes-object inside the file buffer*

## Applying changes

When you have used the methods above, *there is no change made* in the file. To apply these changes, just run `appendChanges()`: it will write the content of the buffer inside the file and *load it* for reading again.

![Edit & append changes](https://github.com/Javinator9889/IOManager/blob/master/pics/appendChanges.png)