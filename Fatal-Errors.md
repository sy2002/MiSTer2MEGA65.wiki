### Heap corruption: Hint: MENU_HEAP_SIZE or OPTM_HEAP_SIZE

This error message indicates, that the size of your menu in [[config.vhd]] in grew beyond the size that can be managed using the current [[Shell memory layout]]. You can change this layout in [[m2m-rom.asm]]. The error code indicates the heap overrun in words. Use this value as an indication of how to change the [[Shell memory layout]].

@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

Help the user of the framework to understand and to resolve fatal errors.

Mention, that a lot of fatals and strange things around SD card handling can have their root in HDMI backpower; link to FAQ.

@TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO @TODO

