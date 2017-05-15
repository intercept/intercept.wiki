## Plugins for Intercept

Plugins in Intercept are the way that you code functionality for the game. They are referred to as plugins, because they are clients (the use plugin or client is interchangeable in this context) to the host (or core) of Intercept. The clients interact with the host to manage a number of pieces of functionality, including responding to events, synchronizing threads, and managing some types of memory.

The nice thing about this setup is that clients are very disconnected, implementation wise, from Arma, and the host itself. This means that speed improvements and other things can be done in the host, and all plugins should benefit from the functionality, often without the need to even recompile and release a new plugin (we do implement a versioning system though that makes sure that if core functionality changes, your plugin will safely not load and not crash the game).

# INCOMPLETE

"intercept" callExtension "load_extension:the\relative\path\to\your.dll"