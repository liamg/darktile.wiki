This page describes how to prepare `mosh` support files to distribute with the Aminal terminal on Windows.

1. Prepare a directory for the `mosh` support files, say, `c:\mosh-client`
2. Install MSys2 from there https://www.msys2.org (use `x86_64` archtecture)
3. Run MSys2 MinGW terminal application and run this command to install `mosh`:
```
$ pacman -S mosh
```
4. After successful installation, close the terminal application and go to the directory where MSys2 installed (usually `C:\msys64`). Then go down to `usr\bin` directory.
5. Find these files and copy them to the directory you prepared on step 1 above:
    * msys-2.0.dll
    * msys-crypto-1.1.dll
    * msys-gcc_s-seh-1.dll
    * msys-ncursesw6.dll
    * msys-protobuf-17.dll
    * msys-stdc++-6.dll
    * msys-z.dll
    * mosh-client.exe
6. Go to `usr\share\terminfo\78` in the MSys2 installation directory and find files with names beginning from `xterm`. Copy them to `terminfo\78` subdirectory in the directory prepared on step 1 above. This is quite excessive because most probably we'll not need all of those `terminfo` files, but this set will work for sure.
7. Download `ncurses` library from https://invisible-island.net/datafiles/release/mingw64.zip, and extract `libncursesw6.dll` from the archive. Rename the file to `msys-ncursesw6.dll` and place it to the directory prepared on the step 1 above. This step needed because `ncurses` library included in MSys2 does not have so-named `Win32 console driver` and will not work properly for our purposes.
8. Get and compile the custom `mosh` wrapper from there https://github.com/nikitar020/mosh.git (branch `run-on-windows`). Place the resulting executable, `mosh.exe`, to the same directory prepared on step 1 above.

Now you have a minimal set of files needed to run `mosh-client` under Aminal.
On Windows, these files must be placed in the same directory with the `aminal.exe` file. There is no need for these files on other OSes.
To provide common user experience it is possible include the custom `mosh` wrapper for other OSes as well - on non-Windows, it will just use system-provided `mosh-client`.