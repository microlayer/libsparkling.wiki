# Welcome to the libsparkling wiki! 

## Memory Management

Every function that returns an interface (ISpark*) – whether via return value or out parameter – delivers a new reference. 
The caller takes ownership of this reference and must free it using Release().

[Rendering-Pipeline](Rendering-Pipeline)
