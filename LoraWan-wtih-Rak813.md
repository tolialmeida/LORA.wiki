Rak813 board:
Create a file 
* git clone https://github.com/Ebiroll/RAK811_BreakBoard 
* this page had add all files necesary to compile via platformio: first he want to create new module to platformio:
rak811 with stm32 procesador, then there be a file to ststm32 in ~/.platformio/platforms/ if not:
pio platform install ststm32. After that make a rak811.json (similar other json into board from ststm32) and 
cp rak811.json ~/.platformio/platforms/ststm32/boards/rak811.json.
* Pio run to compile, the file binary is in .pioenvs/rak811/firmware.bin
* 
* Install stm32flash (the before clone there are with file with this program, intro and make, mak install).
* All conect is OK??? Conect rak811 uart vcc and gnd: picocom -b 115200 --echo /dev/ttyUSB0 and start on rak811---> can see information from Rak, at+version crtl+m ctr+j to send data.
* 
* Turn off, put boot pin (12) to vcc to program