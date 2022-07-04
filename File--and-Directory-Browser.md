Thanks to long filename support and alphabetically sorted file- and directory
listings, mounting a disk image, loading a ROM or similar tasks are
straightforward. Press MEGA65's <kbd>Help</kbd> key to open the on-screen-menu
and choose the appropriate menu item using the cursor keys and
<kbd>Return</kbd>.

Here is how the browser works:

* Navigate up/down using the <kbd>Cursor up</kbd> and
  <kbd>Cursor down</kbd> keys
* Page up and page down using the <kbd>Cursor left</kbd> and
  <kbd>Cursor right</kbd> keys
* <kbd>Return</kbd> mounts a disk image/ROM/etc.
* <kbd>Run/Stop</kbd> exits the file browser without mounting
* Remembers the browsing history, i.e. even while you climb directory trees,
  when you mount the next image, the file selection cursor is positioned where
  you left off. This is very convenient for mounting multiple subsequent
  disks of a demo in a row.
* Support for both SD card slots: The back slot has precedence over the bottom
  slot: As soon as you insert a card to the back slot, this card is being
  used. SD card changes are detected in real-time; also while the
  file browser is open.
* Within the file browser you can use <kbd>F1</kbd> to manually select
  the internal SD card (bottom tray) and <kbd>F3</kbd> to select the
  external SD card (back slot).
* An already mounted drive can be unmounted (i.e. "switch the drive off"), if
  you select it in the <kbd>Help</kbd> menu using the <kbd>Space</kbd> bar.
  If you select an already mounted drive with the <kbd>Return</kbd> key
  instead, then for the MiSTer core this is more like switching a diskette
  (or mounting a new hard drive) while leaving the drive on. Use the latter
  mechanism via <kbd>Return</kbd> when a game or a demo asks you to turn the
  disk or to insert another disk.
* The file browser defaults to the folder `DIR_START` that you can specify
  in `config.vhd` in case this folder exists. Otherwise it starts at the
  root folder.
* The file browser only shows files with a valid file extension. By default
  any file extension is valid but using custom code in `m2m-rom.asm` for
  example as shown in the
  [[Hello World Tutorial|3.-"Hello-World"-Tutorial.md]]
  you are able to specify search patterns that are a fit for the core that
  you are porting.
