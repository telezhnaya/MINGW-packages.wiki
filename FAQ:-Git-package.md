## How do I need to build the project
Please build it with `C:\git-sdk-64\git-bash.exe`. It is required because you need to have smth like "developer mode" to be switched on. In this terminal, you need to write `makepkg-mingw -s` from any directory, and then wait for a while.

## How to build it faster 
If you want to improve the code and you need to rebuild it frequently, you may want to have more efficient way. 

`make -f mingw-w64-git.mak git-wrapper.exe` is used to build git-wrapper. Create other needed commands in the same way.