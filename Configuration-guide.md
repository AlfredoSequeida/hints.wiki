Hints comes with sensible defaults, meaning you don't have to configure anything to start using it, but gives you the ability to customize as you wish.

To configure hints edit the file in `/home/$USER/.config/hints/config.json`. This file follows JSON syntax.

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
    "hint_background_r": 1,
    "hint_background_g": 1,
    "hint_background_b": 0.5,
    "hint_background_a": 0.6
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
- `hint_background_r`: The amount of red the background color of a hint has (0-1).
- `hint_background_g`: The amount of green the background color of a hint has (0-1).
- `hint_background_b`: The amount of blue the background color of a hint has (0-1).
- `hint_background_a`: The alpha/transparent amount to use for the hint background (0-1).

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