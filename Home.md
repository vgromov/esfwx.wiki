# ESFWX framework
Cross-platform framework for ECO-E projects.

## Core library
* Reflection, object serialization, 
* I18N stuff (custom gettext implementation) 
* string encoding conversion (embedded iconv) 
* custom locale implementation
* Regular expressions (embedded PCRE2 or C++ STL) 
* ZLIB (embedded or OS-specific). 
* XML processor (using PugiXML). 

## Communication library
Reflected Communication classes, including:
* UART 
* FTDI direct driver layer, including MPSSE IO, 
* Network sockets
* Bluetooth classic 
* BLE

## Math library
* Reflected Math classes (including embedded parts of alglib)

## Scripting library
* DSL scripting code
* Parser and compiler
* Virtual machine, binary serializer
