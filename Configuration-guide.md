hints comes with sensible defaults, so you don't have to configure anything to start using it. If you want to change something, create the file `~/.config/hints/config.json` and add **only the options you want to change**. Everything you leave out keeps its default value, and you'll keep getting improvements to those defaults when you update.

For example, this makes the hints larger and only uses letters from the home row:

```json
{
  "hints": {
    "hint_height": 40,
    "hint_font_size": 20
  },
  "alphabet": "asdfghjkl"
}
```

The sections below show each option with its default value, so you can copy just the lines you need. The file uses the [JSON](https://www.json.org) format, so when you combine options from several sections, follow the usual JSON rules:

- Put them all inside one pair of outer `{ }`, as in the example.
- Separate options with commas, but don't add one after the last option.

Most changes apply the next time you open hints. Changes to the [mouse](#mouse) options and `preload` need a restart of the daemon: `systemctl --user restart hintsd`.

All of the defaults are in [constants.py](https://github.com/AlfredoSequeida/hints/blob/main/hints/constants.py), under `DEFAULT_CONFIG`.

# Hint options

To edit the style of a hint, edit the `hints` object. For example:

```json
{
  "hints": {
    "hint_height": 30,
    "hint_width_padding": 10,
    "hint_font_size": 15,
    "hint_font_face": "Sans",
    "hint_font_r": 0,
    "hint_font_g": 0,
    "hint_font_b": 0,
    "hint_font_a": 1,
    "hint_pressed_font_r": 0.7,
    "hint_pressed_font_g": 0.7,
    "hint_pressed_font_b": 0.4,
    "hint_pressed_font_a": 1,
    "hint_upercase": true,
    "hint_background_r": 1,
    "hint_background_g": 1,
    "hint_background_b": 0.5,
    "hint_background_a": 0.8,
    "hint_inactive_layer_opacity": 0.7,
    "hint_overlap_margin": 0
  }
}
```

All of the options are documented below.

- `hint_height`: The height of the hint shown
- `hint_width_padding`: The width of a hint is set automatically to fit the characters in a hint. If you want to add extra padding so that the edges of a hint are not touching the characters in the hint, this option lets you do that.
- `hint_font_size`: The size of the font for the hints. A combination of this option and the `hint_height` let you customize the size of the hint.
- `hint_font_face`: The font face for the hint. You can use this option to set a custom font
- `hint_font_r`: The amount of red the font color has (0-1).
- `hint_font_g`: The amount of green the font color has (0-1).
- `hint_font_b`: The amount of blue the font color has (0-1).
- `hint_font_a`: The alpha/transparent amount to use for the font (0-1).
- `hint_pressed_font_r`: The amount of red the font color has for every letter pressed in a hit (0-1).
- `hint_pressed_font_g`: The amount of green the font color has every letter pressed in a hit (0-1).
- `hint_pressed_font_b`: The amount of blue the font color has every letter pressed in a hit (0-1).
- `hint_pressed_font_a`: The alpha/transparent amount to use for the font every letter pressed in a hit (0-1). Note that because pressed letters are written over the original hint, anything less than 1, will also show the original hint underneath.
- `hint_upercase`: If the hints text should be uppercase or not.
- `hint_background_r`: The amount of red the background color of a hint has (0-1).
- `hint_background_g`: The amount of green the background color of a hint has (0-1).
- `hint_background_b`: The amount of blue the background color of a hint has (0-1).
- `hint_background_a`: The alpha/transparent amount to use for the hint background (0-1).
- `hint_inactive_layer_opacity`: When overlapping hints are split into layers, this is the opacity multiplier (0-1) applied to hints that are not on the currently raised layer, so the raised layer stands out. A value of 1 means inactive layers are not dimmed at all. See [Overlapping hints (layers)](#overlapping-hints-layers).
- `hint_overlap_margin`: Extra spacing (in pixels) added around each hint when deciding whether two hints overlap for layering. Increase this to treat hints that are close but not quite touching as overlapping (pushing them onto separate layers). See [Overlapping hints (layers)](#overlapping-hints-layers).

# Overlapping hints (layers)

Sometimes hints land on top of each other (for example, a container element and the elements inside it), making the hints underneath hard to read. To handle this, hints groups overlapping hints into *layers* such that no two hints in the same layer overlap. All hints stay on screen and remain typeable at all times; the layer that is currently raised is drawn at full opacity while the other layers are dimmed (controlled by `hint_inactive_layer_opacity`).

Press the `layer_toggle_key` (<kbd>Space</kbd> by default) to cycle which layer is raised to the top. This only changes which hints are drawn on top — you can always type any hint's label, even one that is currently dimmed underneath another. When only one layer is needed (no hints overlap), pressing the key does nothing.

The relevant options are `hint_inactive_layer_opacity` and `hint_overlap_margin` (see [Hint options](#hint-options)) and `layer_toggle_key` (see [Keys](#keys)).

# Alphabet

By default, hints comes optimized for QWERTY keyboard layouts, however if you are rocking something more exotic, you can configure the 'alphabet' used so that you stay on home row as much as possible (or not if you prefer that.).

```json
{
  "alphabet": "asdfgqwertzxcvbhjklyuiopnm"
}
```

The order matters here and the alphabet you choose must follow the following rules:

- Must not use numbers, because numbers are used for multi-clicks.
- Must not repeat characters.

For your sanity, any invalid characters will be removed for you automatically, but if you don't see them in hints; this is why.

By grouping characters in a specific way, you can make hints that are made up of a specific group of characters more often. You can use this to your advantage by making sure the characters you want to type the most are in those left-most positions (as hints are created from the alphabet from left to right).

With the default setting, this means that the keys on the left half of the keyboard come first prioritizing the home row. To help you create your own alphabets, below is the breakdown of how the default alphabet is structured:

- left home row: asdfg
- then above the left home row: qwert
- then below the left home row: zxcvb
- now we do the right home row: hjkl
- then above the right home row: yiuiop
- and finally, below the right home row: nm

# Keyboard layouts

If you use more than one keyboard layout, hints works no matter which one is active. For example, if you have English and Ukrainian configured, you can type hints and use the mouse move/scroll keys without switching back to English first.

```json
{
  "match_keys_in_any_layout": true
}
```

- `match_keys_in_any_layout`: When a key doesn't match anything in the active layout, look for a match in your other configured layouts. The active layout is always tried first. Set this to `false` to only use the active layout.

The layout that has your `alphabet` characters must be one of the layouts configured on your system.

If you use multiple Latin layouts, some additional keys can match. For example, with QWERTY active and Dvorak also configured, <kbd>c</kbd>, <kbd>v</kbd>, and <kbd>p</kbd> also scroll, because those keys are <kbd>j</kbd>, <kbd>k</kbd>, and <kbd>l</kbd> on Dvorak.

# Mouse

For mouse navigation, the following options are available:

```json
{
  "mouse_move_left": "h",
  "mouse_move_right": "l",
  "mouse_move_up": "k",
  "mouse_move_down": "j",
  "mouse_scroll_left": "h",
  "mouse_scroll_right": "l",
  "mouse_scroll_up": "k",
  "mouse_scroll_down": "j",
  "mouse_repeat_delay": 0.15,
  "mouse_repeat_interval": 0.04,
  "mouse_move_pixel": 10,
  "mouse_move_pixel_sensitivity": 10,
  "mouse_move_rampup_time": 0.5,
  "mouse_scroll_pixel": 5,
  "mouse_scroll_pixel_sensitivity": 5,
  "mouse_scroll_rampup_time": 0.5
}
```

- `mouse_move_left`: Key used to move the mouse left while dragging.
- `mouse_move_right`: Key used to move the mouse right while dragging.
- `mouse_move_up`: Key used to move the mouse up while dragging.
- `mouse_move_down`: Key used to move the mouse down while dragging.
- `mouse_scroll_left`: Key used to scroll left in scroll mode.
- `mouse_scroll_right`: Key used to scroll right in scroll mode.
- `mouse_scroll_up`: Key used to scroll up in scroll mode.
- `mouse_scroll_down`: Key used to scroll down in scroll mode.
- `mouse_repeat_delay`: The amount of time (in seconds) to hold a move or scroll key before it repeats. A lower value makes the movement start sooner, but a slow tap may then count as more than one step.
- `mouse_repeat_interval`: The amount of time (in seconds) between repeats while a move or scroll key is held. A lower value moves and scrolls faster.
- `mouse_move_pixel`: The amount of pixels to move when moving the mouse.
- `mouse_move_pixel_sensitivity`: The amount of pixels to increase moving by after `mouse_move_rampup_time`. This helps move the mouse faster after `mouse_move_rampup_time` has been reached.
- `mouse_move_rampup_time`: The amount of time (in seconds) to wait before increasing the pixels to move the mouse set by `mouse_move_pixel_sensitivity`.
- `mouse_scroll_pixel`: The amount to scroll, in mouse wheel steps.
- `mouse_scroll_pixel_sensitivity`: The amount of mouse wheel steps to increase scrolling by after `mouse_scroll_rampup_time`. This helps scroll faster after `mouse_scroll_rampup_time` has been reached.
- `mouse_scroll_rampup_time`: The amount of time (in seconds) to wait before increasing the amount to scroll by.

# Keys

```json
{
  "exit_key": 65307,
  "layer_toggle_key": 32,
  "hover_modifier": 4,
  "grab_modifier": 8
}
```

The key constants are available [here](https://docs.gtk.org/gdk3/flags.ModifierType.html?q=GDK_KEY). You will need to click on the constant you are interested in to see the numerical value.
The modifier values are available [here](https://docs.gtk.org/gdk3/flags.ModifierType.html).

- `exit_key`: The key used to quit hints. This stops showing hints/moving the mouse/scrolling/etc. The default value is the <kbd>ESC</kbd> key.
- `layer_toggle_key`: The key used to cycle through layers of overlapping hints, bringing each layer to the top in turn. The default value is the <kbd>Space</kbd> key. See [Overlapping hints (layers)](#overlapping-hints-layers).
- `hover_modifier`: The modifier to use for hovering on a hint (without clicking). The default value is the <kbd>Ctrl</kbd> key.
- `grab_modifier`: The modifier to use for grabbing an element on a hint. After the element has been grabbed, it can be moved with the values for `mouse_move_[left/right/up/down]`. See the [Mouse](#Mouse) configuration for more information. The default value is the <kbd>Alt</kbd> key.

# Overlay position

```json
{
  "overlay_x_offset": 0,
  "overlay_y_offset": 0
}
```

If the hints don't line up with the elements they belong to, you can use these options to move them.

- `overlay_x_offset`: The amount of pixels to move the hints to the right. Use a negative number to move them to the left.
- `overlay_y_offset`: The amount of pixels to move the hints down. Use a negative number to move them up.

These options only change where the hints are drawn, not where the mouse clicks.

# Window system

```json
{
  "window_system": ""
}
```

- `window_system`: The window system to use. By default, this is empty and hints detects it automatically. If hints picks the wrong one, you can set it to `x11`, `sway`, `hyprland`, `plasmashell`, `gnome-shell`, `niri`, or `mango`.

# Backends

Hints uses different backends to gather hints for GUI elements (buttons, text, images ,etc).

```json
{
  "backends": {
    "enable": ["atspi", "opencv"]
  }
}
```

To enable a backend, you can add it to the `enable` array under `backends`. The order matters here. The leftmost backend in the array will be used first. If that backend does not yield any results, the following backend will be used until all backends have been exhausted. If you want to see which backend is being used, you can run hints in a shell like `sleep 1; hints -v`. The sleep will allow you time to move to the window you want to draw hints for. In the debug statements you can see what the current backend being used is:

```
2024-12-26 22:41:20,313 - hints.hints - DEBUG - Attempting to get accessible children using the 'atspi' backend.
```

Below are descriptions of how the backends work:

- `atspi` - Uses [Atspi](https://docs.gtk.org/atspi2) to gather accessible elements using assistive technology functionality. To use this backend, you must [enable accessibility](https://github.com/AlfredoSequeida/hints#system-requirements) as well as setup any [application specific requirements](https://github.com/AlfredoSequeida/hints/wiki/Help,-hints-doesn't-work-with-X-application).
- `opencv` - Uses [OpenCV](https://opencv.org) to screenshot the active window and uses computer vision to find elements. Note that unlike the atspi backend, opencv cannot filter out what it gathers. This is why you might see an application crowded with hints (when previous backends fail to get hints). As such, this should be used as a fallback backend towards the end of the array.

## Atspi Backend

```json
{
  "backends": {
    "atspi": {
      "application_rules": {
        "default": {
          "states": [24, 25],
          "states_match_type": 1,
          "attributes": {},
          "attributes_match_type": 1,
          "roles": [
            39, 85, 25, 23, 34, 63, 31, 38, 121, 49, 55, 99, 116, 83, 73, 123, 110,
            20, 122
          ],
          "roles_match_type": 3
        }
      }
    }
  }
}
```

The Atspi backend can be configured to only gather hints for a specific combination of States and Roles. These values must be entered in their constant form (as numbers). Here is where you can find those values:

- [States](https://docs.gtk.org/atspi2/enum.StateType.html)
- [Roles](https://docs.gtk.org/atspi2/enum.Role.html)
- [MatchTypes](https://docs.gtk.org/atspi2/enum.CollectionMatchType.html)
- Attributes are objects with key value pair mappings. For example, if the application you are configuring is a web application, an element might have html attributes, so you could for example exclude h1 elements:

```json
{
  "backends": {
    "atspi": {
      "application_rules": {
        "default": {
          "attributes": { "tag": "h1" },
          "attributes_match_type": 3
        }
      }
    }
  }
}
```

### How do I know what states/roles/attributes to use?

Hints comes with a way to see what states/roles are available if you launch the application from a terminal with the `-v` flag like this `sleep 1; hints -v`. Notice the `sleep 1`. This allows you to wait for 1 second after running the command to switch to the window you want to see information for. You will see something like this (starting from the bottom of the output):

```
2024-12-26 22:53:32,789 - hints.backends.atspi - DEBUG - Accessible element matched. Name: , ID: 156
2024-12-26 22:53:32,789 - hints.backends.atspi - DEBUG - role: <enum ATSPI_ROLE_CANVAS of type Atspi.Role>
2024-12-26 22:53:32,789 - hints.backends.atspi - DEBUG - states: [<enum ATSPI_STATE_ENABLED of type Atspi.StateType>, <enum ATSPI_STATE_SENSITIVE of type Atspi.StateType>, <enum ATSPI_STATE_SHOWING of type Atspi.StateType>, <enum ATSPI_STATE_VISIBLE of type Atspi.StateType>]
2024-12-26 22:53:32,789 - hints.backends.atspi - DEBUG - Finished gathering hints for 'discord'. Toolkit: Chromium v:1.0
2024-12-26 22:53:32,789 - hints.hints - DEBUG - Gathering hints took 0.057098 seconds
2024-12-26 22:53:32,789 - hints.hints - DEBUG - Gathered 12 hints
```

Notice the name of the application in the third line from the bottom (`discord` in this case). This name must match the name used when creating the rule in your JSON config file.

This feature is meant for a quick glance at what is happening. For more complicated applications/configurations, install [accerciser](https://help.gnome.org/users/accerciser/stable/introduction.html.en). Accerciser gives you a view into the accessible elements of an application showing you a nice tree view of the entire application with State, Role, and attribute information.

### Scale factor:

If you are using a custom scale factor within the application or have a [HiDPI](https://wiki.archlinux.org/title/HiDPI) display with a dpi value that is not the default, you can set the scale factor.

```json
{
  "backends": {
    "atspi": {
      "application_rules": {
        "default": {
          "scale_factor": 1
        }
      }
    }
  }
}
```

So if your dpi or scale factor is doubled, you can set scale_factor to 2.

## How Do I set rules on a per-application basis?

The hope is that the defaults give you good hint coverage so that you don't get too many unnecessary hints while still getting the hints that are relevant for GUI interactions. However, not all applications are built the same and sometimes you might want to change the rules for a specific application. To do this, edit your config file; adding an entry for the application you want to add a rule for.

For example, lets say you notice that you are not getting hints for some specific elements in `discord`. A good place to start might be to just remove all rules for `discord` specifically:

```json
{
  "backends": {
    "atspi": {
      "application_rules": {
        "discord": {
          "states": [],
          "states_match_type": 1,
          "attributes": {},
          "attributes_match_type": 1,
          "roles": [],
          "roles_match_type": 1
        }
      }
    },
    "opencv": {
      "application_rules": {
        "nheko": {
          "kernel_size": 5
        }
      }
    }
  }
}
```

Note: You can also set application rules for other backends like the [openvc backend](#opencv-backend) as shown above.

Notice how the `discord` application name [(see here to find out what the application name is)](#how-do-i-know-what-statesrolesattributes-to-use) is mentioned and there are no states, roles, or attributes set and all match types are set to 1, which is represents [ATSPI_Collection_MATCH_ALL](https://docs.gtk.org/atspi2/enum.CollectionMatchType.html#all). This will show hints for all possible elements (which might be too many depending on the application and could get overwhelming).

You can then start adding states, roles, or attributes depending on what elements you want hints to exist for.

## How do I change the rules for all applications?

To change the rules for all applications override the `default` match rule in your config for the backend you want to change the defaults for. This allows you to set your own rules or none at all if that's what you prefer.

## OpenCV Backend

The opencv backend has some options to control the number of hints you get on your screen. These options are as follow:
- kernel_size: This is the option you will want to use the most to change the number of hints you get. This is a positive integer that controls the size of the Kernel used for [edge dilation](https://docs.opencv.org/4.x/d9/d61/tutorial_py_morphological_ops.html). Essentially, it controls how thick edges are. So a larger number will lead to thicker edges increasing the possibility of elements joining together and giving you less hints. A smaller number will lead to thinner edges causing elements to separate more and giving you more hints. Here is a table to explain the same thing with less words:

| Kernel Number | Elements Are            | Number of Hints |
| ------------- | ----------------------- | --------------- |
| Larger        | grouped closer together | Less            |
| Smaller       | further apart           | More            |
 
- canny_min_val: The min value for the ranges of acceptable edges in [Canny edge] detection(https://docs.opencv.org/3.4/da/d22/tutorial_py_canny.html)
- canny_max_val: The max value for the ranges of acceptable edges in [Canny edge] detection(https://docs.opencv.org/3.4/da/d22/tutorial_py_canny.html)

This can be done for all applications:

```json
{
  "backends": {
    "opencv": {
      "application_rules": {
        "default": { "kernel_size": 6 }
      }
    }
  }
}
```

or on a per application basis:

```json
{
  "backends": {
    "opencv": {
      "application_rules": {
        "org.gnome.Nautilus": { "kernel_size": 6 },
        "baobab": { "kernel_size": 5 }
      }
    }
  }
}
```

[(see here to find out what the application name is)](#how-do-i-know-what-statesrolesattributes-to-use)

### Preloading the OpenCV backend

```json
{
  "backends": {
    "opencv": {
      "preload": false
    }
  }
}
```

- `preload`: Whether the `hintsd` daemon should load the OpenCV backend (and its `cv2`/`numpy` dependencies) at startup. Defaults to `false`.

OpenCV's dependencies are large and slow to import (roughly a second on a cold start). Because OpenCV is normally a fallback backend, hints loads it lazily — only the first time it is actually needed. In the long-running `hintsd` daemon, that means the very first OpenCV-backed hint of your session is slightly slower, after which it stays loaded and fast for the rest of the daemon's lifetime.

If you rely on OpenCV as your primary backend (for example, your applications don't support accessibility), you can set `preload` to `true` so the daemon imports it at startup instead. The trade-off is that this adds the import cost to daemon startup and keeps those libraries resident in memory even if OpenCV is never used. If you only use OpenCV occasionally, leave this off — lazy loading already keeps it warm after first use.

Note: `preload` is read once when `hintsd` starts, so changing it requires restarting the daemon (for example `systemctl --user restart hintsd`).
