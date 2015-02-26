
# Mingw64 Bootstrapping #

* First, to bootstrap the Mingw64 Win64 build of Bigloo, you must have an existing bigloo compiler. It need not be for Windows. In fact, I have only done the bootstrapping process on linux and then copied the resulting sources to windows for compilation.

* Clone the WIN64 Branch with the command:
`git clone https://github.com/donaldsonjw/bigloo.git --branch WIN64`

* After cding into the newly created bigloo directory, run
`./configure --bootconfig`

* Followed by,
`make bigboot BGLBUILDBINDDIR=<path to directory containing bigloo compiler executable>`  
For example, on my personal linux machine `BGLBUILDBINDIR=/home/jwd/apps/bin`.

* Once this completes, cd into the bde directory and run:
`make`

* When all of the bde tools are built, cd back to the main bigloo directory and run:
`make`

* Next, cd into the comptime directory and run:
`make dist-bigloo.exe CSRCSUFFIX="%.c"`

* Once this completes, cd back to the main bigloo directory and run:
`make clean`

* Finally, run: `rm -r bin` This cleans up the binary executables resulting from the steps above. If left around, they interfere with the final Mingw64 build.

* The next step requires you to move the bigloo source directory to the windows machine. The easiest way to do this is to tar and gzip the bigloo directory with the command: `tar -czvf bigloo4.2a_alpha_win64.tar.gz bigloo` and copy the resulting file to your windows machine. 

* Once on your windows machine, select an appropriate directory and unpack the archive.

* Obtain and install MSYS2. Directions can be found at <http://sourceforge.net/p/msys2/wiki/MSYS2%20installation/> Make sure you install the native Mingw64 gcc tool chain and not the msys versions. You will likely want the matching libgmp and pcre packages.

* With MSYS2 and the necessary gcc tool chain installed, launch the Mingw64 Win64 shell and cd to where you unpacked the bootstrapped bigloo source directory.

* Now run: `./configure --prefix=<installation path prefix> --disable-libuv --disable-wav` It is currently necessary to disable libuv and wav support because the necessary Win64 changes have not been made.

* To complete the build, run: `make; make install`



