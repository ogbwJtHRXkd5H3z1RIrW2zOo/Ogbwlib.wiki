# Welcome to the Ogbwlib wiki!

Ogbwlib is a librarie I made to make programming dsPIC easier for me. Its goal is to give an easier to use and higher-level interface for most dsPIC modules, compared to the direct programming using registers. It is not really high-level either because it would need to alter performances quite a lot.

Most of the time, functionnality offered by my library will restrict the functionnalities offered by the real module. This is because I don't see any use of these ignored functionnalities, and implementing them would make Ogbwlib more complicated to use. However Ogbwlib does not make any assuptions on how it will be used (of course, i may be biaised, but at least I tried).

Ultimatly I'd like this librarie to be able to replace direct register use for any basic use of a dsPIC, making programming for a dsPIC much easier, and much more english-like. We are still pretty far from there.

Additionnaly, I will make some even higher-level libraries for my project, based on this one, providing more complex functionnality, but this time making some really big assumptions on how it will be used. For example, I intend to do a full communication protocol (with acknoloegment, message spliting, physical layer abstraction etc...), and motor controllers.