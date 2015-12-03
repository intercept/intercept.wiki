### Q: What is this?
A: Intercept is a C++ binding interface to the Real Virtuality's scripting engine. It provides a direct interface to SQF data and functions in native code.      

### Q: How will this improve performance?
A: Intercept provides many, many possibilities for mods to improve their performance. Native code, combined with game data being represented as more efficient native data types, offers potentially large performance improvements over SQF alone.
Additionally client DLLs can be entirely threaded.

### Q: Can this be used for malicious means?
A: In a word, yes, but no more than could already be done with existing means (namely callExtension).            
Intercept loads and runs client DLLs as native code, that is to say it gains all the access to your machine that any normal program would have.               
However, Intercept requires client DLLs be activated in SQF before they are even loaded; in addition to that all client DLLs (and Intercept it's self) must be signed and verified by BattlEye on BE enabled servers or they will be prevented from loading.               
Always keep in mind where your mods come from: only download mods from trustworthy sources, especially if they contain extensions.

### Q: Can this be used in missions?
A: While it is technically possible to allow DLL loading from missions, this will most likely not be implemented due to the chance of malicious code being distributed.

### Q: How can I use this?
A: Check out the link in the sidebar for building and installing Intercept.    
Mind, at the time of writing Intercept is not feature-complete (or even feature-started) and only 3 in-game commands have been implemented.