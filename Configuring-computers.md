# Computer timeout
ComputerCraft will try to terminate code which has been running for more than 7 seconds. However there may be occasions where you want to tweak this value (such as developing a program, or limiting resources that can be used).

This value can be changed through the `Computer.computerThreadTimeout` configuration option.

**Warning:** Making this value too small may result in computers being terminated when they first turn on.