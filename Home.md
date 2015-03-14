Welcome to the emulDSO wiki!

a simple UI tools for recording and displaying discrete signals inside control-type algorithm. it's like a software emulated DSO for virtual signal inside your algorithm.Similar to plot() function in MATLAB, with emulDSO, it's more easier to develop/debug control-type algorithm under VC environment.

# usage:
 just copy emulDSO.cpp/emulDSO.h into your MS VC project, and following the procedure listed below:
(make sure your project is using Multi-byte coding instead of Unicode)

1. add following code to any C/CPP file you want to do the recording:  
    `#define USE_EMUL_DSO`  
    `#include "emulDSO.h"`  

2. do initialization by calling:  
    '//name of the figure(not used), width(actually will fill parent window)/height of each plot, so only height is valid now'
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

# New features
  Like MATLAB's freqz function which is able to plot frequency responses of an FIR/IIR filter or signal, emulDSO also contain functions do the same, check this out:  
    	`float fb[]={0.008, -0.033, 0.05, -0.033, 0.008};`  
	`float fa[]={1, 2.37, 2.7, 1.6, 0.41};`  
	`emulDSO_freqz("filter1", fb, sizeof(fb)/sizeof(fb[0]), fa, sizeof(fa)/sizeof(fa[0]), 9, 0);`  
