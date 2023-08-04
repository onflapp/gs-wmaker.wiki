WindowMaker includes initial support for D-BUS. The D-BUS allows you to control the window manager externally.

### enable D-BUS

Do ```./configure --enable-dbus``` before you compile. You must have dbus dev libraries installed for this to work.

### control WindowMaker from the command line

The easiest way to send commands to WindowMaker is to use ```dbus-send``` command.