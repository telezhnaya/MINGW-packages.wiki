## How do I need to build the `mingw-w64-git` project
Please build it with the Git SDK Bash, e.g. `C:\git-sdk-64\git-bash.exe` after [installing the Git for Windows SDK](https://gitforwindows.org/#download-sdk). It is required because you need to have something like "developer mode" to be switched on. In this terminal, you need to write `makepkg-mingw -s` from any directory, and then wait for a while.

## How to build it faster 
If you want to improve the code and you need to rebuild it frequently, you may want to have more efficient way. Please note that you need to repeat main way of build on the final stage.

By default, source code is stored in `/usr/src/MINGW-packages/mingw-w64-git`. After changing them, you need to write `updpkgsums` in the terminal to update the checksums.

Then, change the directory by saying `cd src/git`. You need to create `mingw-w64-git.mak` file in this directory, you can download it [here](https://github.com/telezhnaya/MINGW-packages/blob/6212e2a427e9c78009605599013eed9c846add51/mingw-w64-git/mingw-w64-git.mak) - it's just a piece of `PKGBUILD` file that is used for a whole build.

From that directory, `make -f mingw-w64-git.mak git-wrapper.exe` is used to build git-wrapper. Create other needed commands in the same way.

Finally, you may want to test your own version. It's convenient to make a copy of your new exe file with your preferred name.

`make -f mingw-w64-git.mak git-cmd.exe`

`cp git-cmd.exe /g.exe` (copy it to the root. Actually, it's not real root, for me it's `C:\git-sdk-64`. Check this moment for your configuration)

Finally, we can press `Win + R` and put there `C:\git-sdk-64\g.exe`.

That's the way how you could test and try new solutions.

