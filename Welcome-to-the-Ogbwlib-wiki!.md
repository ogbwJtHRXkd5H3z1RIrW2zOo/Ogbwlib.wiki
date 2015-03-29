# Welcome to the Ogbwlib wiki! 
 
Ogbwlib is a library I made to make programming dsPIC easier for me. Its goal is to give an easier to use and higher-level interface for most dsPIC modules, compared to the direct programming using registers. It is not really high-level either because I wouldn't know how to make this without altering performances too much. 
 
Most of the time, functionality offered by my library will restrict the functionalities offered by the real module. This is because I mostly aim for basic usage, and some functionalities seemed really advanced to me. However Ogbwlib does not make any assumptions on how it will be used (of course, I may be biased, but at least I tried). 
 
Ultimately I'd like this library to be able to replace direct register use for any basic use of a dsPIC, making programming for a dsPIC much easier, and much more english-like. We are still pretty far from there. 
 
Additionally, I will make some even higher-level libraries for my project, based on this one, providing more complex functionality, but this time making some really big assumptions on how it will be used. For example, I intend to do a full communication protocol (with acknowledgment, message splitting, physical layer abstraction etc...), and motor controllers.