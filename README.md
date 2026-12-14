Here is the bulk of my work getting RetroBoot to recognize any OpenTabletDriver compatible drawing tablet compatible with Retroboot.

In OpenTabletDriver/QemuWacomPlugin, there is a Plugin that outputs to a .sock file, that gets created by a QEMU vm. this plugin compiles to a dll file that goes into (OpenTabletDriver's App Data Folder)/Plugins/QemuWacomPlugin/QemuWacomPlugin.dll. By default, OpenTabletDriver will crash if not in an X11 or Wayland session, but if configured via settings.json to use the plugin as it's output method. It will run headlessly.

In Retroboot/ there is QEMU patches to read this sock as a Wacom PenPartner tablet. /qemu-system-ppc is a script that launches qemu-system-ppc with the arguments needed for it to function.

This will work with the https://www.macintoshrepository.org/38574-wacom-tablet-driver-4-5-0- driver in Mac OS 9.
