Welcome to the emulDSO wiki!

a simple UI tools for recording and displaying discrete signals inside control-type algorithm. it's like a software emulated DSO for virtual signal inside your algorithm.

# usage:
 just copy emulDSO.cpp/emulDSO.h into your MS VC project, and following the procedure listed below:
(make sure your project is using Multi-byte coding instead of Unicode)

1. add following code to any C/CPP file you want to do the recording:  
    `#define USE_EMUL_DSO`  
    `#include "emulDSO.h"`  

2. do initialize by calling:  
    `emulDSO_create("test", 600, 200);`

3. record your signal by:  
    `//the value of s.x is recorded under group raw/signal name x. with color index 0(red), pen width 2, point showed`  
    `emulDSO_record("raw.x", "c0w2p", s.x);`   
    `//s.y is under same group as s.x, so they are displayed in same figure, but with different color index 1(green);`   
    `emulDSO_record("raw.y", "c1w2p", s.y); `   

4. increase internal timer associated with the signals that will be recorded next.   
    `emulDSO_ticktock(NULL,1.0f / 25);`   

5. After your algorithm is over, call this function to give control to emulDSO for user to interact with UI and decide when to terminate.   
   `emulDSO_close(1);`
