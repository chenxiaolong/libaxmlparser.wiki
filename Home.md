# Compiling:

also checkout https://github.com/zeux/pugixml ; 
then copy or link it's files (src/pugiconfig.hpp src/pugixml.cpp src/pugixml.hpp) to external/pugixml/

## compile:

gcc -DOS_PATH_SEPARATOR="'/'" -std=c++11 -Iinclude -Iexternal/pugixml -oaxml2xml ./ResourceTypes.cpp ./external/pugixml/pugixml.cpp ./axml2xml.cpp ./libutils/Timers.cpp ./libutils/Static.cpp ./libutils/String8.cpp ./libutils/Unicode.cpp ./libutils/String16.cpp ./libutils/SharedBuffer.cpp -lstdc++