First of all install bebugger:<br>
`sudo apt-get install gdb`<br>
Rebuild mmex in debug mode:<br>
`make clean`<br>
`make CXXFLAGS='-g3 -fno-inline -O0 -std=c++11' all`<br>

***

Then run mmex under debugger:<br>
`gdb mmex`<br>
`(gdb) run`<br>
`(gdb) bt`<br>
