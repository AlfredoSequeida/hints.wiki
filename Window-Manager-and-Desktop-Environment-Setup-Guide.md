On Linux we have a lot of different window managers and desktop environments, which is great for choice, but can make setting up hints a little difficult to newcomers. The goal of this page is to give you a guide that is specific to your window manager or desktop environment so that you can get setup as quickly as possible. Start with the [README](https://github.com/AlfredoSequeida/hints/) for install instructions and then look at [X11 (General)](#x11-general) or [Wayland (General)](#wayland-general) followed by the guide specific to your window system if one is available below.

# X11 (General)

## Setup Ydotool

### Enable and Start Ydotool

Enable the ydotool service so that it starts on boot and start the service for the current session:

```
systemctl --user enable ydotool.service
systemctl --user start ydotool.service
```

Note, on some installations of ydotool, the service might be called `ydotoold.service`, so if the above does not work, try this:

```
systemctl --user enable ydotoold.service
systemctl --user start ydotoold.service
```

You can check the status of the service with:

```
systemctl --user status ydotool.service
```

or if your ydotool service is called `ydotoold`:

```
systemctl --user status ydotoold.service
```

In the output, you should see a line like the following which indicates the service is running:

```
Active: active (running) since Thu 2025-01-16 19:55:47 PST; 2s ago
```

### Disable mouse acceleration for the virtual Ydotool device

In order for the absolute mouse position coordinates to work reliably with ydotool, mouse acceleration for the ydoool virtual service needs to be disabled. This is window system specific.

## Setup a keyboard shortcuts

Hints are only drawn for the currently focused window. So make using hints easy, you need to bind a keyboard shortcut so that hints are drawn on demand for the currently focused window. You can also bind other functionality like scrolling. This is window system specific.

# Wayland (General)

## Setup Ydotool

### Enable and Start Ydotool

[See this](#x11-general)

### Disable mouse acceleration for the virtual Ydotool device

In order for the absolute mouse position coordinates to work reliably with ydotool, mouse acceleration for the ydoool virtual service needs to be disabled. This is window system specific.

## Setup keyboard shortcuts

Hints are only drawn for the currently focused window. So make using hints easy, you need to bind a keyboard shortcut so that hints are drawn on demand for the currently focused window. You can also bind other functionality like scrolling. This is window system specific.

# i3

## Setup Ydotool

### Disable mouse acceleration for the virtual Ydotool device

Add the following to your i3 config

```
exec_always for id in $(xinput list | grep "ydotool.*pointer" | cut -d '=' -f 2 | cut -f 1); do xinput --set-prop $id 'libinput Accel Profile Enabled' 0, 1; done
```

## Setup keyboard shortcuts

Add the following to your i3 config to bind <kbd>mod</kbd>+<kbd>i</kbd> to draw hints and <kbd>mod</kbd>+<kbd>y</kbd> to start hints in scroll mode. These shortcuts can of course be changed to your liking.

```
bindsym $mod+i exec hints
bindsym $mod+y exec hints --mode scroll
```

Depending on how your PATH is setup, you might need to provide the full path to the hints binary. If the above does not work for you try this:

Get the full path to hints: 
```
whereis hints
``` 

Then use that path to setup your keybind:

```
bindsym $mod+i exec /full/path/to/hints
bindsym $mod+y exec /full/path/to/hints --mode scroll
```

# Sway

## Setup Ydotool

### Disable mouse acceleration for the virtual Ydotool device

Add the following to your sway config

```
input 9011:26214:ydotoold_virtual_device {
    accel_profile "flat"
}
```

Note, this is the name that has been seen across different sway installations for the ydotool virtual mouse device. However, if this does not work for you, you can check if the name of the ydotool virtual mouse device is different for you by running:

```
swaymsg -t get_inputs
```

and finding the name of the virtual mouse device in the list.

## Setup keyboard shortcuts

[Follow the i3 guide but add the changes to your sway config](#setup-keyboard-shortcuts-1)

## Configuring Gaps

The sway implementation uses `swaymsg` to get window positions. Unfortunately, the output of `swaymsg` does not take gaps into account when returning the position of windows. So if you have gaps, you will notice that hints are offset.

To correct this offset you can use the `overlay_x_offset` and `overlay_y_offset` options to offset the x and y positions of the overlay window (the window that displays hints over other windows). To use these values, add them to your [hints config](https://github.com/AlfredoSequeida/hints/wiki/Configuration-guide):

```json
{ "overlay_x_offset": 0, "overlay_y_offset": 30 }
```

You might not need to use both x and y offsets, but both options exist for flexibility.

# Hyprland

## Setup Ydotool

### Disable mouse acceleration for the virtual Ydotool device

Use `hyperctl devices` to find the name of the ydotool virtual device under the `mice` section of the output. You should see something like this:

```
mice:
	Mouse at 56491614d1a0:
		ydotoold-virtual-device-1
			default speed: 0.000001
```

Then using the device name, add the following rule to your hyprland config:

```
device {
	name = ydotoold-virtual-device-1
	accel_profile = flat
}
```

## Setup keyboard shortcuts

Add the following to your hyprland config.

```
bind = SUPER, I, exec, hints
bind = SUPER, Y, exec, hints --mode scroll
```

