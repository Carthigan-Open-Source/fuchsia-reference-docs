<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.input







## **ENUMS**

### Key [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Key}
Type: <code>uint32</code>

*Defined in [fuchsia.input/keys.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/keys.fidl;l=16)*

<p>A Fuchsia key represents a control that can be pressed or released such as a key or
a button on a keyboard or another input device.</p>
<p>The ordinal index for enum elements is derived from the USB HID Usage Tables at the
time of definition. It is a 32 bit unsigned integer representing the USB HID Usage
where the low 16 bits are the USB HID Usage ID and the high 16 bits are the
USB HID Usage Page.</p>
<p>The descriptions for each value in the enum assume a US English keyboard layout.
Actual behavior varies by layout.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="Key.A">
            <td><code>A</code></td>
            <td><code>458756</code></td>
            <td><p>Keyboard a and A</p>

</td>
        </tr><tr id="Key.B">
            <td><code>B</code></td>
            <td><code>458757</code></td>
            <td><p>Keyboard b and B</p>

</td>
        </tr><tr id="Key.C">
            <td><code>C</code></td>
            <td><code>458758</code></td>
            <td><p>Keyboard c and C</p>

</td>
        </tr><tr id="Key.D">
            <td><code>D</code></td>
            <td><code>458759</code></td>
            <td><p>Keyboard d and D</p>

</td>
        </tr><tr id="Key.E">
            <td><code>E</code></td>
            <td><code>458760</code></td>
            <td><p>Keyboard e and E</p>

</td>
        </tr><tr id="Key.F">
            <td><code>F</code></td>
            <td><code>458761</code></td>
            <td><p>Keyboard f and F</p>

</td>
        </tr><tr id="Key.G">
            <td><code>G</code></td>
            <td><code>458762</code></td>
            <td><p>Keyboard g and G</p>

</td>
        </tr><tr id="Key.H">
            <td><code>H</code></td>
            <td><code>458763</code></td>
            <td><p>Keyboard h and H</p>

</td>
        </tr><tr id="Key.I">
            <td><code>I</code></td>
            <td><code>458764</code></td>
            <td><p>Keyboard i and I</p>

</td>
        </tr><tr id="Key.J">
            <td><code>J</code></td>
            <td><code>458765</code></td>
            <td><p>Keyboard j and J</p>

</td>
        </tr><tr id="Key.K">
            <td><code>K</code></td>
            <td><code>458766</code></td>
            <td><p>Keyboard k and K</p>

</td>
        </tr><tr id="Key.L">
            <td><code>L</code></td>
            <td><code>458767</code></td>
            <td><p>Keyboard l and L</p>

</td>
        </tr><tr id="Key.M">
            <td><code>M</code></td>
            <td><code>458768</code></td>
            <td><p>Keyboard m and M</p>

</td>
        </tr><tr id="Key.N">
            <td><code>N</code></td>
            <td><code>458769</code></td>
            <td><p>Keyboard n and N</p>

</td>
        </tr><tr id="Key.O">
            <td><code>O</code></td>
            <td><code>458770</code></td>
            <td><p>Keyboard o and O</p>

</td>
        </tr><tr id="Key.P">
            <td><code>P</code></td>
            <td><code>458771</code></td>
            <td><p>Keyboard p and P</p>

</td>
        </tr><tr id="Key.Q">
            <td><code>Q</code></td>
            <td><code>458772</code></td>
            <td><p>Keyboard q and Q</p>

</td>
        </tr><tr id="Key.R">
            <td><code>R</code></td>
            <td><code>458773</code></td>
            <td><p>Keyboard r and R</p>

</td>
        </tr><tr id="Key.S">
            <td><code>S</code></td>
            <td><code>458774</code></td>
            <td><p>Keyboard s and S</p>

</td>
        </tr><tr id="Key.T">
            <td><code>T</code></td>
            <td><code>458775</code></td>
            <td><p>Keyboard t and T</p>

</td>
        </tr><tr id="Key.U">
            <td><code>U</code></td>
            <td><code>458776</code></td>
            <td><p>Keyboard u and U</p>

</td>
        </tr><tr id="Key.V">
            <td><code>V</code></td>
            <td><code>458777</code></td>
            <td><p>Keyboard v and V</p>

</td>
        </tr><tr id="Key.W">
            <td><code>W</code></td>
            <td><code>458778</code></td>
            <td><p>Keyboard w and W</p>

</td>
        </tr><tr id="Key.X">
            <td><code>X</code></td>
            <td><code>458779</code></td>
            <td><p>Keyboard x and X</p>

</td>
        </tr><tr id="Key.Y">
            <td><code>Y</code></td>
            <td><code>458780</code></td>
            <td><p>Keyboard y and Y</p>

</td>
        </tr><tr id="Key.Z">
            <td><code>Z</code></td>
            <td><code>458781</code></td>
            <td><p>Keyboard z and Z</p>

</td>
        </tr><tr id="Key.KEY_1">
            <td><code>KEY_1</code></td>
            <td><code>458782</code></td>
            <td><p>Keyboard 1 and !</p>

</td>
        </tr><tr id="Key.KEY_2">
            <td><code>KEY_2</code></td>
            <td><code>458783</code></td>
            <td><p>Keyboard 2 and @</p>

</td>
        </tr><tr id="Key.KEY_3">
            <td><code>KEY_3</code></td>
            <td><code>458784</code></td>
            <td><p>Keyboard 3 and #</p>

</td>
        </tr><tr id="Key.KEY_4">
            <td><code>KEY_4</code></td>
            <td><code>458785</code></td>
            <td><p>Keyboard 4 and $</p>

</td>
        </tr><tr id="Key.KEY_5">
            <td><code>KEY_5</code></td>
            <td><code>458786</code></td>
            <td><p>Keyboard 5 and %</p>

</td>
        </tr><tr id="Key.KEY_6">
            <td><code>KEY_6</code></td>
            <td><code>458787</code></td>
            <td><p>Keyboard 6 and ^</p>

</td>
        </tr><tr id="Key.KEY_7">
            <td><code>KEY_7</code></td>
            <td><code>458788</code></td>
            <td><p>Keyboard 7 and &amp;</p>

</td>
        </tr><tr id="Key.KEY_8">
            <td><code>KEY_8</code></td>
            <td><code>458789</code></td>
            <td><p>Keyboard 8 and *</p>

</td>
        </tr><tr id="Key.KEY_9">
            <td><code>KEY_9</code></td>
            <td><code>458790</code></td>
            <td><p>Keyboard 9 and (</p>

</td>
        </tr><tr id="Key.KEY_0">
            <td><code>KEY_0</code></td>
            <td><code>458791</code></td>
            <td><p>Keyboard 0 and )</p>

</td>
        </tr><tr id="Key.ENTER">
            <td><code>ENTER</code></td>
            <td><code>458792</code></td>
            <td><p>Keyboard Enter (Return)</p>

</td>
        </tr><tr id="Key.ESCAPE">
            <td><code>ESCAPE</code></td>
            <td><code>458793</code></td>
            <td><p>Keyboard Escape</p>

</td>
        </tr><tr id="Key.BACKSPACE">
            <td><code>BACKSPACE</code></td>
            <td><code>458794</code></td>
            <td><p>Keyboard Backspace (Backward Delete)</p>

</td>
        </tr><tr id="Key.TAB">
            <td><code>TAB</code></td>
            <td><code>458795</code></td>
            <td><p>Keyboard Tab</p>

</td>
        </tr><tr id="Key.SPACE">
            <td><code>SPACE</code></td>
            <td><code>458796</code></td>
            <td><p>Keyboard Spacebar</p>

</td>
        </tr><tr id="Key.MINUS">
            <td><code>MINUS</code></td>
            <td><code>458797</code></td>
            <td><p>Keyboard - and (underscore)</p>

</td>
        </tr><tr id="Key.EQUALS">
            <td><code>EQUALS</code></td>
            <td><code>458798</code></td>
            <td><p>Keyboard = and +</p>

</td>
        </tr><tr id="Key.LEFT_BRACE">
            <td><code>LEFT_BRACE</code></td>
            <td><code>458799</code></td>
            <td><p>Keyboard [ and {</p>

</td>
        </tr><tr id="Key.RIGHT_BRACE">
            <td><code>RIGHT_BRACE</code></td>
            <td><code>458800</code></td>
            <td><p>Keyboard ] and }</p>

</td>
        </tr><tr id="Key.BACKSLASH">
            <td><code>BACKSLASH</code></td>
            <td><code>458801</code></td>
            <td><p>Keyboard \ and |</p>

</td>
        </tr><tr id="Key.NON_US_HASH">
            <td><code>NON_US_HASH</code></td>
            <td><code>458802</code></td>
            <td><p>Keyboard Non-US # and ~</p>

</td>
        </tr><tr id="Key.SEMICOLON">
            <td><code>SEMICOLON</code></td>
            <td><code>458803</code></td>
            <td><p>Keyboard ; and :</p>

</td>
        </tr><tr id="Key.APOSTROPHE">
            <td><code>APOSTROPHE</code></td>
            <td><code>458804</code></td>
            <td><p>Keyboard ' and &quot;</p>

</td>
        </tr><tr id="Key.GRAVE_ACCENT">
            <td><code>GRAVE_ACCENT</code></td>
            <td><code>458805</code></td>
            <td><p>Keyboard Grave Accent and Tilde</p>

</td>
        </tr><tr id="Key.COMMA">
            <td><code>COMMA</code></td>
            <td><code>458806</code></td>
            <td><p>Keyboard , and &lt;</p>

</td>
        </tr><tr id="Key.DOT">
            <td><code>DOT</code></td>
            <td><code>458807</code></td>
            <td><p>Keyboard . and &gt;</p>

</td>
        </tr><tr id="Key.SLASH">
            <td><code>SLASH</code></td>
            <td><code>458808</code></td>
            <td><p>Keyboard / and ?</p>

</td>
        </tr><tr id="Key.CAPS_LOCK">
            <td><code>CAPS_LOCK</code></td>
            <td><code>458809</code></td>
            <td><p>Keyboard Caps Lock</p>

</td>
        </tr><tr id="Key.F1">
            <td><code>F1</code></td>
            <td><code>458810</code></td>
            <td><p>Keyboard F1</p>

</td>
        </tr><tr id="Key.F2">
            <td><code>F2</code></td>
            <td><code>458811</code></td>
            <td><p>Keyboard F2</p>

</td>
        </tr><tr id="Key.F3">
            <td><code>F3</code></td>
            <td><code>458812</code></td>
            <td><p>Keyboard F3</p>

</td>
        </tr><tr id="Key.F4">
            <td><code>F4</code></td>
            <td><code>458813</code></td>
            <td><p>Keyboard F4</p>

</td>
        </tr><tr id="Key.F5">
            <td><code>F5</code></td>
            <td><code>458814</code></td>
            <td><p>Keyboard F5</p>

</td>
        </tr><tr id="Key.F6">
            <td><code>F6</code></td>
            <td><code>458815</code></td>
            <td><p>Keyboard F6</p>

</td>
        </tr><tr id="Key.F7">
            <td><code>F7</code></td>
            <td><code>458816</code></td>
            <td><p>Keyboard F7</p>

</td>
        </tr><tr id="Key.F8">
            <td><code>F8</code></td>
            <td><code>458817</code></td>
            <td><p>Keyboard F8</p>

</td>
        </tr><tr id="Key.F9">
            <td><code>F9</code></td>
            <td><code>458818</code></td>
            <td><p>Keyboard F9</p>

</td>
        </tr><tr id="Key.F10">
            <td><code>F10</code></td>
            <td><code>458819</code></td>
            <td><p>Keyboard F10</p>

</td>
        </tr><tr id="Key.F11">
            <td><code>F11</code></td>
            <td><code>458820</code></td>
            <td><p>Keyboard F11</p>

</td>
        </tr><tr id="Key.F12">
            <td><code>F12</code></td>
            <td><code>458821</code></td>
            <td><p>Keyboard F12</p>

</td>
        </tr><tr id="Key.PRINT_SCREEN">
            <td><code>PRINT_SCREEN</code></td>
            <td><code>458822</code></td>
            <td><p>Keyboard Print Screen</p>

</td>
        </tr><tr id="Key.SCROLL_LOCK">
            <td><code>SCROLL_LOCK</code></td>
            <td><code>458823</code></td>
            <td><p>Keyboard Scroll Lock</p>

</td>
        </tr><tr id="Key.PAUSE">
            <td><code>PAUSE</code></td>
            <td><code>458824</code></td>
            <td><p>Keyboard Pause</p>

</td>
        </tr><tr id="Key.INSERT">
            <td><code>INSERT</code></td>
            <td><code>458825</code></td>
            <td><p>Keyboard Insert</p>

</td>
        </tr><tr id="Key.HOME">
            <td><code>HOME</code></td>
            <td><code>458826</code></td>
            <td><p>Keyboard Home</p>

</td>
        </tr><tr id="Key.PAGE_UP">
            <td><code>PAGE_UP</code></td>
            <td><code>458827</code></td>
            <td><p>Keyboard Page Up</p>

</td>
        </tr><tr id="Key.DELETE">
            <td><code>DELETE</code></td>
            <td><code>458828</code></td>
            <td><p>Keyboard Forward Delete</p>

</td>
        </tr><tr id="Key.END">
            <td><code>END</code></td>
            <td><code>458829</code></td>
            <td><p>Keyboard End</p>

</td>
        </tr><tr id="Key.PAGE_DOWN">
            <td><code>PAGE_DOWN</code></td>
            <td><code>458830</code></td>
            <td><p>Keyboard Page Down</p>

</td>
        </tr><tr id="Key.RIGHT">
            <td><code>RIGHT</code></td>
            <td><code>458831</code></td>
            <td><p>Keyboard Right Arrow</p>

</td>
        </tr><tr id="Key.LEFT">
            <td><code>LEFT</code></td>
            <td><code>458832</code></td>
            <td><p>Keyboard Left Arrow</p>

</td>
        </tr><tr id="Key.DOWN">
            <td><code>DOWN</code></td>
            <td><code>458833</code></td>
            <td><p>Keyboard Down Arrow</p>

</td>
        </tr><tr id="Key.UP">
            <td><code>UP</code></td>
            <td><code>458834</code></td>
            <td><p>Keyboard Up Arrow</p>

</td>
        </tr><tr id="Key.NUM_LOCK">
            <td><code>NUM_LOCK</code></td>
            <td><code>458835</code></td>
            <td><p>Keypad Num Lock and Clear</p>

</td>
        </tr><tr id="Key.KEYPAD_SLASH">
            <td><code>KEYPAD_SLASH</code></td>
            <td><code>458836</code></td>
            <td><p>Keypad /</p>

</td>
        </tr><tr id="Key.KEYPAD_ASTERISK">
            <td><code>KEYPAD_ASTERISK</code></td>
            <td><code>458837</code></td>
            <td><p>Keypad *</p>

</td>
        </tr><tr id="Key.KEYPAD_MINUS">
            <td><code>KEYPAD_MINUS</code></td>
            <td><code>458838</code></td>
            <td><p>Keypad -</p>

</td>
        </tr><tr id="Key.KEYPAD_PLUS">
            <td><code>KEYPAD_PLUS</code></td>
            <td><code>458839</code></td>
            <td><p>Keypad +</p>

</td>
        </tr><tr id="Key.KEYPAD_ENTER">
            <td><code>KEYPAD_ENTER</code></td>
            <td><code>458840</code></td>
            <td><p>Keypad ENTER</p>

</td>
        </tr><tr id="Key.KEYPAD_1">
            <td><code>KEYPAD_1</code></td>
            <td><code>458841</code></td>
            <td><p>Keypad 1 and End</p>

</td>
        </tr><tr id="Key.KEYPAD_2">
            <td><code>KEYPAD_2</code></td>
            <td><code>458842</code></td>
            <td><p>Keypad 2 and Down Arrow</p>

</td>
        </tr><tr id="Key.KEYPAD_3">
            <td><code>KEYPAD_3</code></td>
            <td><code>458843</code></td>
            <td><p>Keypad 3 and Page Down</p>

</td>
        </tr><tr id="Key.KEYPAD_4">
            <td><code>KEYPAD_4</code></td>
            <td><code>458844</code></td>
            <td><p>Keypad 4 and Left Arrow</p>

</td>
        </tr><tr id="Key.KEYPAD_5">
            <td><code>KEYPAD_5</code></td>
            <td><code>458845</code></td>
            <td><p>Keypad 5</p>

</td>
        </tr><tr id="Key.KEYPAD_6">
            <td><code>KEYPAD_6</code></td>
            <td><code>458846</code></td>
            <td><p>Keypad 6 and Right Arrow</p>

</td>
        </tr><tr id="Key.KEYPAD_7">
            <td><code>KEYPAD_7</code></td>
            <td><code>458847</code></td>
            <td><p>Keypad 7 and Home</p>

</td>
        </tr><tr id="Key.KEYPAD_8">
            <td><code>KEYPAD_8</code></td>
            <td><code>458848</code></td>
            <td><p>Keypad 8 and Up Arrow</p>

</td>
        </tr><tr id="Key.KEYPAD_9">
            <td><code>KEYPAD_9</code></td>
            <td><code>458849</code></td>
            <td><p>Keypad 9 and Page Up</p>

</td>
        </tr><tr id="Key.KEYPAD_0">
            <td><code>KEYPAD_0</code></td>
            <td><code>458850</code></td>
            <td><p>Keypad 0 and Insert</p>

</td>
        </tr><tr id="Key.KEYPAD_DOT">
            <td><code>KEYPAD_DOT</code></td>
            <td><code>458851</code></td>
            <td><p>Keypad . and Delete</p>

</td>
        </tr><tr id="Key.NON_US_BACKSLASH">
            <td><code>NON_US_BACKSLASH</code></td>
            <td><code>458852</code></td>
            <td><p>Keyboard Non-US \ and |</p>

</td>
        </tr><tr id="Key.KEYPAD_EQUALS">
            <td><code>KEYPAD_EQUALS</code></td>
            <td><code>458855</code></td>
            <td><p>Keypad =</p>

</td>
        </tr><tr id="Key.MENU">
            <td><code>MENU</code></td>
            <td><code>458870</code></td>
            <td><p>Keyboard Menu</p>

</td>
        </tr><tr id="Key.LEFT_CTRL">
            <td><code>LEFT_CTRL</code></td>
            <td><code>458976</code></td>
            <td><p>Keyboard Left Control</p>

</td>
        </tr><tr id="Key.LEFT_SHIFT">
            <td><code>LEFT_SHIFT</code></td>
            <td><code>458977</code></td>
            <td><p>Keyboard Left Shift</p>

</td>
        </tr><tr id="Key.LEFT_ALT">
            <td><code>LEFT_ALT</code></td>
            <td><code>458978</code></td>
            <td><p>Keyboard Left Alt</p>

</td>
        </tr><tr id="Key.LEFT_META">
            <td><code>LEFT_META</code></td>
            <td><code>458979</code></td>
            <td><p>Keyboard Left GUI (Meta, Windows)</p>

</td>
        </tr><tr id="Key.RIGHT_CTRL">
            <td><code>RIGHT_CTRL</code></td>
            <td><code>458980</code></td>
            <td><p>Keyboard Right Control</p>

</td>
        </tr><tr id="Key.RIGHT_SHIFT">
            <td><code>RIGHT_SHIFT</code></td>
            <td><code>458981</code></td>
            <td><p>Keyboard Right Shift</p>

</td>
        </tr><tr id="Key.RIGHT_ALT">
            <td><code>RIGHT_ALT</code></td>
            <td><code>458982</code></td>
            <td><p>Keyboard Right Alt</p>

</td>
        </tr><tr id="Key.RIGHT_META">
            <td><code>RIGHT_META</code></td>
            <td><code>458983</code></td>
            <td><p>Keyboard Right GUI (Meta, Windows)</p>

</td>
        </tr><tr id="Key.MEDIA_MUTE">
            <td><code>MEDIA_MUTE</code></td>
            <td><code>786658</code></td>
            <td><p>Mute</p>

</td>
        </tr><tr id="Key.MEDIA_VOLUME_INCREMENT">
            <td><code>MEDIA_VOLUME_INCREMENT</code></td>
            <td><code>786665</code></td>
            <td><p>Volume Increment</p>

</td>
        </tr><tr id="Key.MEDIA_VOLUME_DECREMENT">
            <td><code>MEDIA_VOLUME_DECREMENT</code></td>
            <td><code>786666</code></td>
            <td><p>Volume Decrement</p>

</td>
        </tr></table>

### KeymapId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#KeymapId}
Type: <code>uint32</code>

*Defined in [fuchsia.input/keymap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/keymap.fidl;l=10)*

<p>Keymaps that should always be present and selectable.  The fallback keymaps
may be useful on their own but are mainly here to ensure that at least some
keymap is present if no other custom keymaps have been defined or in use.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="KeymapId.US_QWERTY">
            <td><code>US_QWERTY</code></td>
            <td><code>0</code></td>
            <td><p>The US_QWERTY keymap.  This is also the default if no settings are
ever applied.</p>

</td>
        </tr><tr id="KeymapId.FR_AZERTY">
            <td><code>FR_AZERTY</code></td>
            <td><code>1</code></td>
            <td><p>The FR AZERTY keymap.</p>

</td>
        </tr><tr id="KeymapId.US_DVORAK">
            <td><code>US_DVORAK</code></td>
            <td><code>2</code></td>
            <td><p>The US Dvorak keymap.</p>

</td>
        </tr></table>











