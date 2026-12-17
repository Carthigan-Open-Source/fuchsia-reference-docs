<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.input

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>



## **STRUCTS**

### Axis  {#Axis data-text="Axis"}
*Defined in [fuchsia.input/units.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/units.fidl;l=71)*
<p>An <code>Axis</code> is defined as a <code>range</code> and a <code>unit</code>.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Axis.range">
            <td><code>range</code></td>
            <td>
                <code><a class='link' href='#Range'>Range</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Axis.unit">
            <td><code>unit</code></td>
            <td>
                <code><a class='link' href='#Unit'>Unit</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Range  {#Range data-text="Range"}
*Defined in [fuchsia.input/units.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/units.fidl;l=64)*
<p>Describe a <code>Range</code> of values.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Range.min">
            <td><code>min</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Range.max">
            <td><code>max</code></td>
            <td>
                <code>int64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Unit  {#Unit data-text="Unit"}
*Defined in [fuchsia.input/units.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/units.fidl;l=57)*
<p>Describes a given unit by giving the unit and the unit's exponent.
E.g: Nanometers would have type METERS and exponent -9.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Unit.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#UnitType'>UnitType</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Unit.exponent">
            <td><code>exponent</code></td>
            <td>
                <code>int32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### BusType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BusType data-text="BusType"}
Type: <code>uint16</code>

*Defined in [fuchsia.input/bus.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/bus.fidl;l=8)*
<p>Bus type of an input device, matching <code>&lt;linux/input.h&gt;</code> <code>BUS_&#42;</code> constants.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BusType.PCI">
<td><h3 id="BusType.PCI" class="add-link hide-from-toc">PCI</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="BusType.ISAPNP">
<td><h3 id="BusType.ISAPNP" class="add-link hide-from-toc">ISAPNP</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="BusType.USB">
<td><h3 id="BusType.USB" class="add-link hide-from-toc">USB</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="BusType.HIL">
<td><h3 id="BusType.HIL" class="add-link hide-from-toc">HIL</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="BusType.BLUETOOTH">
<td><h3 id="BusType.BLUETOOTH" class="add-link hide-from-toc">BLUETOOTH</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="BusType.VIRTUAL">
<td><h3 id="BusType.VIRTUAL" class="add-link hide-from-toc">VIRTUAL</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="BusType.ISA">
<td><h3 id="BusType.ISA" class="add-link hide-from-toc">ISA</h3></td>
            <td><code>16</code></td>
            <td></td>
        </tr>
        <tr id="BusType.I8042">
<td><h3 id="BusType.I8042" class="add-link hide-from-toc">I8042</h3></td>
            <td><code>17</code></td>
            <td></td>
        </tr>
        <tr id="BusType.XTKBD">
<td><h3 id="BusType.XTKBD" class="add-link hide-from-toc">XTKBD</h3></td>
            <td><code>18</code></td>
            <td></td>
        </tr>
        <tr id="BusType.RS232">
<td><h3 id="BusType.RS232" class="add-link hide-from-toc">RS232</h3></td>
            <td><code>19</code></td>
            <td></td>
        </tr>
        <tr id="BusType.GAMEPORT">
<td><h3 id="BusType.GAMEPORT" class="add-link hide-from-toc">GAMEPORT</h3></td>
            <td><code>20</code></td>
            <td></td>
        </tr>
        <tr id="BusType.PARPORT">
<td><h3 id="BusType.PARPORT" class="add-link hide-from-toc">PARPORT</h3></td>
            <td><code>21</code></td>
            <td></td>
        </tr>
        <tr id="BusType.AMIGA">
<td><h3 id="BusType.AMIGA" class="add-link hide-from-toc">AMIGA</h3></td>
            <td><code>22</code></td>
            <td></td>
        </tr>
        <tr id="BusType.ADB">
<td><h3 id="BusType.ADB" class="add-link hide-from-toc">ADB</h3></td>
            <td><code>23</code></td>
            <td></td>
        </tr>
        <tr id="BusType.I2C">
<td><h3 id="BusType.I2C" class="add-link hide-from-toc">I2C</h3></td>
            <td><code>24</code></td>
            <td></td>
        </tr>
        <tr id="BusType.HOST">
<td><h3 id="BusType.HOST" class="add-link hide-from-toc">HOST</h3></td>
            <td><code>25</code></td>
            <td></td>
        </tr>
        <tr id="BusType.GSC">
<td><h3 id="BusType.GSC" class="add-link hide-from-toc">GSC</h3></td>
            <td><code>26</code></td>
            <td></td>
        </tr>
        <tr id="BusType.ATARI">
<td><h3 id="BusType.ATARI" class="add-link hide-from-toc">ATARI</h3></td>
            <td><code>27</code></td>
            <td></td>
        </tr>
        <tr id="BusType.SPI">
<td><h3 id="BusType.SPI" class="add-link hide-from-toc">SPI</h3></td>
            <td><code>28</code></td>
            <td></td>
        </tr>
        <tr id="BusType.RMI">
<td><h3 id="BusType.RMI" class="add-link hide-from-toc">RMI</h3></td>
            <td><code>29</code></td>
            <td></td>
        </tr>
        <tr id="BusType.CEC">
<td><h3 id="BusType.CEC" class="add-link hide-from-toc">CEC</h3></td>
            <td><code>30</code></td>
            <td></td>
        </tr>
        <tr id="BusType.INTEL_ISHTP">
<td><h3 id="BusType.INTEL_ISHTP" class="add-link hide-from-toc">INTEL_ISHTP</h3></td>
            <td><code>31</code></td>
            <td></td>
        </tr>
        <tr id="BusType.AMD_SFH">
<td><h3 id="BusType.AMD_SFH" class="add-link hide-from-toc">AMD_SFH</h3></td>
            <td><code>32</code></td>
            <td></td>
        </tr>
</table>

### ConsumerControlButton [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#ConsumerControlButton data-text="ConsumerControlButton"}
Type: <code>uint32</code>

*Defined in [fuchsia.input/button.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/button.fidl;l=14)*
<p>These ControlButtons represent on/off buttons whose purpose is to change
the host's configuration.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ConsumerControlButton.VOLUME_UP">
<td><h3 id="ConsumerControlButton.VOLUME_UP" class="add-link hide-from-toc">VOLUME_UP</h3></td>
            <td><code>1</code></td>
            <td><p>This button represents increasing volume.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.VOLUME_DOWN">
<td><h3 id="ConsumerControlButton.VOLUME_DOWN" class="add-link hide-from-toc">VOLUME_DOWN</h3></td>
            <td><code>2</code></td>
            <td><p>This button represents decreasing volume.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.PAUSE">
<td><h3 id="ConsumerControlButton.PAUSE" class="add-link hide-from-toc">PAUSE</h3></td>
            <td><code>3</code></td>
            <td><p>This button represents pausing.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.FACTORY_RESET">
<td><h3 id="ConsumerControlButton.FACTORY_RESET" class="add-link hide-from-toc">FACTORY_RESET</h3></td>
            <td><code>4</code></td>
            <td><p>This button represents factory resetting the host.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.MIC_MUTE">
<td><h3 id="ConsumerControlButton.MIC_MUTE" class="add-link hide-from-toc">MIC_MUTE</h3></td>
            <td><code>5</code></td>
            <td><p>This button represents muting the microphone on the host.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.REBOOT">
<td><h3 id="ConsumerControlButton.REBOOT" class="add-link hide-from-toc">REBOOT</h3></td>
            <td><code>6</code></td>
            <td><p>This button represents rebooting the host.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.CAMERA_DISABLE">
<td><h3 id="ConsumerControlButton.CAMERA_DISABLE" class="add-link hide-from-toc">CAMERA_DISABLE</h3></td>
            <td><code>7</code></td>
            <td><p>This button represents disabling the camera on the host.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.FUNCTION">
<td><h3 id="ConsumerControlButton.FUNCTION" class="add-link hide-from-toc">FUNCTION</h3></td>
            <td><code>8</code></td>
            <td><p>This button represents a function.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.POWER">
<td><h3 id="ConsumerControlButton.POWER" class="add-link hide-from-toc">POWER</h3></td>
            <td><code>9</code></td>
            <td><p>This button represents a power button.</p>
</td>
        </tr>
        <tr id="ConsumerControlButton.LID">
<td><h3 id="ConsumerControlButton.LID" class="add-link hide-from-toc">LID</h3></td>
            <td><code>10</code></td>
            <td><p>This button represents a lid switch, such as a hall-effect sensor that
detects when a device lid is closed. It is pressed while the lid is closed.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### Key [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#Key data-text="Key"}
Type: <code>uint32</code>

*Defined in [fuchsia.input/keys.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/keys.fidl;l=21)*
<p>A Fuchsia key represents a control that can be pressed or released such as a key or
a button on a keyboard or another input device.</p>
<p>The ordinal index for enum elements is derived from the USB HID Usage Tables at the
time of definition. It is a 32 bit unsigned integer representing the USB HID Usage
where the low 16 bits are the USB HID Usage ID and the high 16 bits are the
USB HID Usage Page.</p>
<p>The descriptions for each value in the enum assume a US English keyboard layout.
Actual behavior varies by layout.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="Key.UNKNOWN">
<td><h3 id="Key.UNKNOWN" class="add-link hide-from-toc">UNKNOWN</h3></td>
            <td><code>0</code></td>
            <td><p>Used when the value of Key is not known.</p>
</td>
        </tr>
        <tr id="Key.A">
<td><h3 id="Key.A" class="add-link hide-from-toc">A</h3></td>
            <td><code>458756</code></td>
            <td><p>Keyboard a and A</p>
</td>
        </tr>
        <tr id="Key.B">
<td><h3 id="Key.B" class="add-link hide-from-toc">B</h3></td>
            <td><code>458757</code></td>
            <td><p>Keyboard b and B</p>
</td>
        </tr>
        <tr id="Key.C">
<td><h3 id="Key.C" class="add-link hide-from-toc">C</h3></td>
            <td><code>458758</code></td>
            <td><p>Keyboard c and C</p>
</td>
        </tr>
        <tr id="Key.D">
<td><h3 id="Key.D" class="add-link hide-from-toc">D</h3></td>
            <td><code>458759</code></td>
            <td><p>Keyboard d and D</p>
</td>
        </tr>
        <tr id="Key.E">
<td><h3 id="Key.E" class="add-link hide-from-toc">E</h3></td>
            <td><code>458760</code></td>
            <td><p>Keyboard e and E</p>
</td>
        </tr>
        <tr id="Key.F">
<td><h3 id="Key.F" class="add-link hide-from-toc">F</h3></td>
            <td><code>458761</code></td>
            <td><p>Keyboard f and F</p>
</td>
        </tr>
        <tr id="Key.G">
<td><h3 id="Key.G" class="add-link hide-from-toc">G</h3></td>
            <td><code>458762</code></td>
            <td><p>Keyboard g and G</p>
</td>
        </tr>
        <tr id="Key.H">
<td><h3 id="Key.H" class="add-link hide-from-toc">H</h3></td>
            <td><code>458763</code></td>
            <td><p>Keyboard h and H</p>
</td>
        </tr>
        <tr id="Key.I">
<td><h3 id="Key.I" class="add-link hide-from-toc">I</h3></td>
            <td><code>458764</code></td>
            <td><p>Keyboard i and I</p>
</td>
        </tr>
        <tr id="Key.J">
<td><h3 id="Key.J" class="add-link hide-from-toc">J</h3></td>
            <td><code>458765</code></td>
            <td><p>Keyboard j and J</p>
</td>
        </tr>
        <tr id="Key.K">
<td><h3 id="Key.K" class="add-link hide-from-toc">K</h3></td>
            <td><code>458766</code></td>
            <td><p>Keyboard k and K</p>
</td>
        </tr>
        <tr id="Key.L">
<td><h3 id="Key.L" class="add-link hide-from-toc">L</h3></td>
            <td><code>458767</code></td>
            <td><p>Keyboard l and L</p>
</td>
        </tr>
        <tr id="Key.M">
<td><h3 id="Key.M" class="add-link hide-from-toc">M</h3></td>
            <td><code>458768</code></td>
            <td><p>Keyboard m and M</p>
</td>
        </tr>
        <tr id="Key.N">
<td><h3 id="Key.N" class="add-link hide-from-toc">N</h3></td>
            <td><code>458769</code></td>
            <td><p>Keyboard n and N</p>
</td>
        </tr>
        <tr id="Key.O">
<td><h3 id="Key.O" class="add-link hide-from-toc">O</h3></td>
            <td><code>458770</code></td>
            <td><p>Keyboard o and O</p>
</td>
        </tr>
        <tr id="Key.P">
<td><h3 id="Key.P" class="add-link hide-from-toc">P</h3></td>
            <td><code>458771</code></td>
            <td><p>Keyboard p and P</p>
</td>
        </tr>
        <tr id="Key.Q">
<td><h3 id="Key.Q" class="add-link hide-from-toc">Q</h3></td>
            <td><code>458772</code></td>
            <td><p>Keyboard q and Q</p>
</td>
        </tr>
        <tr id="Key.R">
<td><h3 id="Key.R" class="add-link hide-from-toc">R</h3></td>
            <td><code>458773</code></td>
            <td><p>Keyboard r and R</p>
</td>
        </tr>
        <tr id="Key.S">
<td><h3 id="Key.S" class="add-link hide-from-toc">S</h3></td>
            <td><code>458774</code></td>
            <td><p>Keyboard s and S</p>
</td>
        </tr>
        <tr id="Key.T">
<td><h3 id="Key.T" class="add-link hide-from-toc">T</h3></td>
            <td><code>458775</code></td>
            <td><p>Keyboard t and T</p>
</td>
        </tr>
        <tr id="Key.U">
<td><h3 id="Key.U" class="add-link hide-from-toc">U</h3></td>
            <td><code>458776</code></td>
            <td><p>Keyboard u and U</p>
</td>
        </tr>
        <tr id="Key.V">
<td><h3 id="Key.V" class="add-link hide-from-toc">V</h3></td>
            <td><code>458777</code></td>
            <td><p>Keyboard v and V</p>
</td>
        </tr>
        <tr id="Key.W">
<td><h3 id="Key.W" class="add-link hide-from-toc">W</h3></td>
            <td><code>458778</code></td>
            <td><p>Keyboard w and W</p>
</td>
        </tr>
        <tr id="Key.X">
<td><h3 id="Key.X" class="add-link hide-from-toc">X</h3></td>
            <td><code>458779</code></td>
            <td><p>Keyboard x and X</p>
</td>
        </tr>
        <tr id="Key.Y">
<td><h3 id="Key.Y" class="add-link hide-from-toc">Y</h3></td>
            <td><code>458780</code></td>
            <td><p>Keyboard y and Y</p>
</td>
        </tr>
        <tr id="Key.Z">
<td><h3 id="Key.Z" class="add-link hide-from-toc">Z</h3></td>
            <td><code>458781</code></td>
            <td><p>Keyboard z and Z</p>
</td>
        </tr>
        <tr id="Key.KEY_1">
<td><h3 id="Key.KEY_1" class="add-link hide-from-toc">KEY_1</h3></td>
            <td><code>458782</code></td>
            <td><p>Keyboard 1 and !</p>
</td>
        </tr>
        <tr id="Key.KEY_2">
<td><h3 id="Key.KEY_2" class="add-link hide-from-toc">KEY_2</h3></td>
            <td><code>458783</code></td>
            <td><p>Keyboard 2 and @</p>
</td>
        </tr>
        <tr id="Key.KEY_3">
<td><h3 id="Key.KEY_3" class="add-link hide-from-toc">KEY_3</h3></td>
            <td><code>458784</code></td>
            <td><p>Keyboard 3 and #</p>
</td>
        </tr>
        <tr id="Key.KEY_4">
<td><h3 id="Key.KEY_4" class="add-link hide-from-toc">KEY_4</h3></td>
            <td><code>458785</code></td>
            <td><p>Keyboard 4 and $</p>
</td>
        </tr>
        <tr id="Key.KEY_5">
<td><h3 id="Key.KEY_5" class="add-link hide-from-toc">KEY_5</h3></td>
            <td><code>458786</code></td>
            <td><p>Keyboard 5 and %</p>
</td>
        </tr>
        <tr id="Key.KEY_6">
<td><h3 id="Key.KEY_6" class="add-link hide-from-toc">KEY_6</h3></td>
            <td><code>458787</code></td>
            <td><p>Keyboard 6 and ^</p>
</td>
        </tr>
        <tr id="Key.KEY_7">
<td><h3 id="Key.KEY_7" class="add-link hide-from-toc">KEY_7</h3></td>
            <td><code>458788</code></td>
            <td><p>Keyboard 7 and &amp;</p>
</td>
        </tr>
        <tr id="Key.KEY_8">
<td><h3 id="Key.KEY_8" class="add-link hide-from-toc">KEY_8</h3></td>
            <td><code>458789</code></td>
            <td><p>Keyboard 8 and &#42;</p>
</td>
        </tr>
        <tr id="Key.KEY_9">
<td><h3 id="Key.KEY_9" class="add-link hide-from-toc">KEY_9</h3></td>
            <td><code>458790</code></td>
            <td><p>Keyboard 9 and (</p>
</td>
        </tr>
        <tr id="Key.KEY_0">
<td><h3 id="Key.KEY_0" class="add-link hide-from-toc">KEY_0</h3></td>
            <td><code>458791</code></td>
            <td><p>Keyboard 0 and )</p>
</td>
        </tr>
        <tr id="Key.ENTER">
<td><h3 id="Key.ENTER" class="add-link hide-from-toc">ENTER</h3></td>
            <td><code>458792</code></td>
            <td><p>Keyboard Enter (Return)</p>
</td>
        </tr>
        <tr id="Key.ESCAPE">
<td><h3 id="Key.ESCAPE" class="add-link hide-from-toc">ESCAPE</h3></td>
            <td><code>458793</code></td>
            <td><p>Keyboard Escape</p>
</td>
        </tr>
        <tr id="Key.BACKSPACE">
<td><h3 id="Key.BACKSPACE" class="add-link hide-from-toc">BACKSPACE</h3></td>
            <td><code>458794</code></td>
            <td><p>Keyboard Backspace (Backward Delete)</p>
</td>
        </tr>
        <tr id="Key.TAB">
<td><h3 id="Key.TAB" class="add-link hide-from-toc">TAB</h3></td>
            <td><code>458795</code></td>
            <td><p>Keyboard Tab</p>
</td>
        </tr>
        <tr id="Key.SPACE">
<td><h3 id="Key.SPACE" class="add-link hide-from-toc">SPACE</h3></td>
            <td><code>458796</code></td>
            <td><p>Keyboard Spacebar</p>
</td>
        </tr>
        <tr id="Key.MINUS">
<td><h3 id="Key.MINUS" class="add-link hide-from-toc">MINUS</h3></td>
            <td><code>458797</code></td>
            <td><p>Keyboard - and (underscore)</p>
</td>
        </tr>
        <tr id="Key.EQUALS">
<td><h3 id="Key.EQUALS" class="add-link hide-from-toc">EQUALS</h3></td>
            <td><code>458798</code></td>
            <td><p>Keyboard = and +</p>
</td>
        </tr>
        <tr id="Key.LEFT_BRACE">
<td><h3 id="Key.LEFT_BRACE" class="add-link hide-from-toc">LEFT_BRACE</h3></td>
            <td><code>458799</code></td>
            <td><p>Keyboard [ and {</p>
</td>
        </tr>
        <tr id="Key.RIGHT_BRACE">
<td><h3 id="Key.RIGHT_BRACE" class="add-link hide-from-toc">RIGHT_BRACE</h3></td>
            <td><code>458800</code></td>
            <td><p>Keyboard ] and }</p>
</td>
        </tr>
        <tr id="Key.BACKSLASH">
<td><h3 id="Key.BACKSLASH" class="add-link hide-from-toc">BACKSLASH</h3></td>
            <td><code>458801</code></td>
            <td><p>Keyboard \ and |</p>
</td>
        </tr>
        <tr id="Key.NON_US_HASH">
<td><h3 id="Key.NON_US_HASH" class="add-link hide-from-toc">NON_US_HASH</h3></td>
            <td><code>458802</code></td>
            <td><p>Keyboard Non-US # and ~</p>
</td>
        </tr>
        <tr id="Key.SEMICOLON">
<td><h3 id="Key.SEMICOLON" class="add-link hide-from-toc">SEMICOLON</h3></td>
            <td><code>458803</code></td>
            <td><p>Keyboard ; and :</p>
</td>
        </tr>
        <tr id="Key.APOSTROPHE">
<td><h3 id="Key.APOSTROPHE" class="add-link hide-from-toc">APOSTROPHE</h3></td>
            <td><code>458804</code></td>
            <td><p>Keyboard ' and "</p>
</td>
        </tr>
        <tr id="Key.GRAVE_ACCENT">
<td><h3 id="Key.GRAVE_ACCENT" class="add-link hide-from-toc">GRAVE_ACCENT</h3></td>
            <td><code>458805</code></td>
            <td><p>Keyboard Grave Accent and Tilde</p>
</td>
        </tr>
        <tr id="Key.COMMA">
<td><h3 id="Key.COMMA" class="add-link hide-from-toc">COMMA</h3></td>
            <td><code>458806</code></td>
            <td><p>Keyboard , and &lt;</p>
</td>
        </tr>
        <tr id="Key.DOT">
<td><h3 id="Key.DOT" class="add-link hide-from-toc">DOT</h3></td>
            <td><code>458807</code></td>
            <td><p>Keyboard . and &gt;</p>
</td>
        </tr>
        <tr id="Key.SLASH">
<td><h3 id="Key.SLASH" class="add-link hide-from-toc">SLASH</h3></td>
            <td><code>458808</code></td>
            <td><p>Keyboard / and ?</p>
</td>
        </tr>
        <tr id="Key.CAPS_LOCK">
<td><h3 id="Key.CAPS_LOCK" class="add-link hide-from-toc">CAPS_LOCK</h3></td>
            <td><code>458809</code></td>
            <td><p>Keyboard Caps Lock</p>
</td>
        </tr>
        <tr id="Key.F1">
<td><h3 id="Key.F1" class="add-link hide-from-toc">F1</h3></td>
            <td><code>458810</code></td>
            <td><p>Keyboard F1</p>
</td>
        </tr>
        <tr id="Key.F2">
<td><h3 id="Key.F2" class="add-link hide-from-toc">F2</h3></td>
            <td><code>458811</code></td>
            <td><p>Keyboard F2</p>
</td>
        </tr>
        <tr id="Key.F3">
<td><h3 id="Key.F3" class="add-link hide-from-toc">F3</h3></td>
            <td><code>458812</code></td>
            <td><p>Keyboard F3</p>
</td>
        </tr>
        <tr id="Key.F4">
<td><h3 id="Key.F4" class="add-link hide-from-toc">F4</h3></td>
            <td><code>458813</code></td>
            <td><p>Keyboard F4</p>
</td>
        </tr>
        <tr id="Key.F5">
<td><h3 id="Key.F5" class="add-link hide-from-toc">F5</h3></td>
            <td><code>458814</code></td>
            <td><p>Keyboard F5</p>
</td>
        </tr>
        <tr id="Key.F6">
<td><h3 id="Key.F6" class="add-link hide-from-toc">F6</h3></td>
            <td><code>458815</code></td>
            <td><p>Keyboard F6</p>
</td>
        </tr>
        <tr id="Key.F7">
<td><h3 id="Key.F7" class="add-link hide-from-toc">F7</h3></td>
            <td><code>458816</code></td>
            <td><p>Keyboard F7</p>
</td>
        </tr>
        <tr id="Key.F8">
<td><h3 id="Key.F8" class="add-link hide-from-toc">F8</h3></td>
            <td><code>458817</code></td>
            <td><p>Keyboard F8</p>
</td>
        </tr>
        <tr id="Key.F9">
<td><h3 id="Key.F9" class="add-link hide-from-toc">F9</h3></td>
            <td><code>458818</code></td>
            <td><p>Keyboard F9</p>
</td>
        </tr>
        <tr id="Key.F10">
<td><h3 id="Key.F10" class="add-link hide-from-toc">F10</h3></td>
            <td><code>458819</code></td>
            <td><p>Keyboard F10</p>
</td>
        </tr>
        <tr id="Key.F11">
<td><h3 id="Key.F11" class="add-link hide-from-toc">F11</h3></td>
            <td><code>458820</code></td>
            <td><p>Keyboard F11</p>
</td>
        </tr>
        <tr id="Key.F12">
<td><h3 id="Key.F12" class="add-link hide-from-toc">F12</h3></td>
            <td><code>458821</code></td>
            <td><p>Keyboard F12</p>
</td>
        </tr>
        <tr id="Key.PRINT_SCREEN">
<td><h3 id="Key.PRINT_SCREEN" class="add-link hide-from-toc">PRINT_SCREEN</h3></td>
            <td><code>458822</code></td>
            <td><p>Keyboard Print Screen</p>
</td>
        </tr>
        <tr id="Key.SCROLL_LOCK">
<td><h3 id="Key.SCROLL_LOCK" class="add-link hide-from-toc">SCROLL_LOCK</h3></td>
            <td><code>458823</code></td>
            <td><p>Keyboard Scroll Lock</p>
</td>
        </tr>
        <tr id="Key.PAUSE">
<td><h3 id="Key.PAUSE" class="add-link hide-from-toc">PAUSE</h3></td>
            <td><code>458824</code></td>
            <td><p>Keyboard Pause</p>
</td>
        </tr>
        <tr id="Key.INSERT">
<td><h3 id="Key.INSERT" class="add-link hide-from-toc">INSERT</h3></td>
            <td><code>458825</code></td>
            <td><p>Keyboard Insert</p>
</td>
        </tr>
        <tr id="Key.HOME">
<td><h3 id="Key.HOME" class="add-link hide-from-toc">HOME</h3></td>
            <td><code>458826</code></td>
            <td><p>Keyboard Home</p>
</td>
        </tr>
        <tr id="Key.PAGE_UP">
<td><h3 id="Key.PAGE_UP" class="add-link hide-from-toc">PAGE_UP</h3></td>
            <td><code>458827</code></td>
            <td><p>Keyboard Page Up</p>
</td>
        </tr>
        <tr id="Key.DELETE">
<td><h3 id="Key.DELETE" class="add-link hide-from-toc">DELETE</h3></td>
            <td><code>458828</code></td>
            <td><p>Keyboard Forward Delete</p>
</td>
        </tr>
        <tr id="Key.END">
<td><h3 id="Key.END" class="add-link hide-from-toc">END</h3></td>
            <td><code>458829</code></td>
            <td><p>Keyboard End</p>
</td>
        </tr>
        <tr id="Key.PAGE_DOWN">
<td><h3 id="Key.PAGE_DOWN" class="add-link hide-from-toc">PAGE_DOWN</h3></td>
            <td><code>458830</code></td>
            <td><p>Keyboard Page Down</p>
</td>
        </tr>
        <tr id="Key.RIGHT">
<td><h3 id="Key.RIGHT" class="add-link hide-from-toc">RIGHT</h3></td>
            <td><code>458831</code></td>
            <td><p>Keyboard Right Arrow</p>
</td>
        </tr>
        <tr id="Key.LEFT">
<td><h3 id="Key.LEFT" class="add-link hide-from-toc">LEFT</h3></td>
            <td><code>458832</code></td>
            <td><p>Keyboard Left Arrow</p>
</td>
        </tr>
        <tr id="Key.DOWN">
<td><h3 id="Key.DOWN" class="add-link hide-from-toc">DOWN</h3></td>
            <td><code>458833</code></td>
            <td><p>Keyboard Down Arrow</p>
</td>
        </tr>
        <tr id="Key.UP">
<td><h3 id="Key.UP" class="add-link hide-from-toc">UP</h3></td>
            <td><code>458834</code></td>
            <td><p>Keyboard Up Arrow</p>
</td>
        </tr>
        <tr id="Key.NUM_LOCK">
<td><h3 id="Key.NUM_LOCK" class="add-link hide-from-toc">NUM_LOCK</h3></td>
            <td><code>458835</code></td>
            <td><p>Keypad Num Lock and Clear</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_SLASH">
<td><h3 id="Key.KEYPAD_SLASH" class="add-link hide-from-toc">KEYPAD_SLASH</h3></td>
            <td><code>458836</code></td>
            <td><p>Keypad /</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_ASTERISK">
<td><h3 id="Key.KEYPAD_ASTERISK" class="add-link hide-from-toc">KEYPAD_ASTERISK</h3></td>
            <td><code>458837</code></td>
            <td><p>Keypad &#42;</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_MINUS">
<td><h3 id="Key.KEYPAD_MINUS" class="add-link hide-from-toc">KEYPAD_MINUS</h3></td>
            <td><code>458838</code></td>
            <td><p>Keypad -</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_PLUS">
<td><h3 id="Key.KEYPAD_PLUS" class="add-link hide-from-toc">KEYPAD_PLUS</h3></td>
            <td><code>458839</code></td>
            <td><p>Keypad +</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_ENTER">
<td><h3 id="Key.KEYPAD_ENTER" class="add-link hide-from-toc">KEYPAD_ENTER</h3></td>
            <td><code>458840</code></td>
            <td><p>Keypad ENTER</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_1">
<td><h3 id="Key.KEYPAD_1" class="add-link hide-from-toc">KEYPAD_1</h3></td>
            <td><code>458841</code></td>
            <td><p>Keypad 1 and End</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_2">
<td><h3 id="Key.KEYPAD_2" class="add-link hide-from-toc">KEYPAD_2</h3></td>
            <td><code>458842</code></td>
            <td><p>Keypad 2 and Down Arrow</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_3">
<td><h3 id="Key.KEYPAD_3" class="add-link hide-from-toc">KEYPAD_3</h3></td>
            <td><code>458843</code></td>
            <td><p>Keypad 3 and Page Down</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_4">
<td><h3 id="Key.KEYPAD_4" class="add-link hide-from-toc">KEYPAD_4</h3></td>
            <td><code>458844</code></td>
            <td><p>Keypad 4 and Left Arrow</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_5">
<td><h3 id="Key.KEYPAD_5" class="add-link hide-from-toc">KEYPAD_5</h3></td>
            <td><code>458845</code></td>
            <td><p>Keypad 5</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_6">
<td><h3 id="Key.KEYPAD_6" class="add-link hide-from-toc">KEYPAD_6</h3></td>
            <td><code>458846</code></td>
            <td><p>Keypad 6 and Right Arrow</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_7">
<td><h3 id="Key.KEYPAD_7" class="add-link hide-from-toc">KEYPAD_7</h3></td>
            <td><code>458847</code></td>
            <td><p>Keypad 7 and Home</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_8">
<td><h3 id="Key.KEYPAD_8" class="add-link hide-from-toc">KEYPAD_8</h3></td>
            <td><code>458848</code></td>
            <td><p>Keypad 8 and Up Arrow</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_9">
<td><h3 id="Key.KEYPAD_9" class="add-link hide-from-toc">KEYPAD_9</h3></td>
            <td><code>458849</code></td>
            <td><p>Keypad 9 and Page Up</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_0">
<td><h3 id="Key.KEYPAD_0" class="add-link hide-from-toc">KEYPAD_0</h3></td>
            <td><code>458850</code></td>
            <td><p>Keypad 0 and Insert</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_DOT">
<td><h3 id="Key.KEYPAD_DOT" class="add-link hide-from-toc">KEYPAD_DOT</h3></td>
            <td><code>458851</code></td>
            <td><p>Keypad . and Delete</p>
</td>
        </tr>
        <tr id="Key.NON_US_BACKSLASH">
<td><h3 id="Key.NON_US_BACKSLASH" class="add-link hide-from-toc">NON_US_BACKSLASH</h3></td>
            <td><code>458852</code></td>
            <td><p>Keyboard Non-US \ and |</p>
</td>
        </tr>
        <tr id="Key.KEYPAD_EQUALS">
<td><h3 id="Key.KEYPAD_EQUALS" class="add-link hide-from-toc">KEYPAD_EQUALS</h3></td>
            <td><code>458855</code></td>
            <td><p>Keypad =</p>
</td>
        </tr>
        <tr id="Key.MENU">
<td><h3 id="Key.MENU" class="add-link hide-from-toc">MENU</h3></td>
            <td><code>458870</code></td>
            <td><p>Keyboard Menu</p>
</td>
        </tr>
        <tr id="Key.LEFT_CTRL">
<td><h3 id="Key.LEFT_CTRL" class="add-link hide-from-toc">LEFT_CTRL</h3></td>
            <td><code>458976</code></td>
            <td><p>Keyboard Left Control</p>
</td>
        </tr>
        <tr id="Key.LEFT_SHIFT">
<td><h3 id="Key.LEFT_SHIFT" class="add-link hide-from-toc">LEFT_SHIFT</h3></td>
            <td><code>458977</code></td>
            <td><p>Keyboard Left Shift</p>
</td>
        </tr>
        <tr id="Key.LEFT_ALT">
<td><h3 id="Key.LEFT_ALT" class="add-link hide-from-toc">LEFT_ALT</h3></td>
            <td><code>458978</code></td>
            <td><p>Keyboard Left Alt</p>
</td>
        </tr>
        <tr id="Key.LEFT_META">
<td><h3 id="Key.LEFT_META" class="add-link hide-from-toc">LEFT_META</h3></td>
            <td><code>458979</code></td>
            <td><p>Keyboard Left GUI (Meta, Windows)</p>
</td>
        </tr>
        <tr id="Key.RIGHT_CTRL">
<td><h3 id="Key.RIGHT_CTRL" class="add-link hide-from-toc">RIGHT_CTRL</h3></td>
            <td><code>458980</code></td>
            <td><p>Keyboard Right Control</p>
</td>
        </tr>
        <tr id="Key.RIGHT_SHIFT">
<td><h3 id="Key.RIGHT_SHIFT" class="add-link hide-from-toc">RIGHT_SHIFT</h3></td>
            <td><code>458981</code></td>
            <td><p>Keyboard Right Shift</p>
</td>
        </tr>
        <tr id="Key.RIGHT_ALT">
<td><h3 id="Key.RIGHT_ALT" class="add-link hide-from-toc">RIGHT_ALT</h3></td>
            <td><code>458982</code></td>
            <td><p>Keyboard Right Alt</p>
</td>
        </tr>
        <tr id="Key.RIGHT_META">
<td><h3 id="Key.RIGHT_META" class="add-link hide-from-toc">RIGHT_META</h3></td>
            <td><code>458983</code></td>
            <td><p>Keyboard Right GUI (Meta, Windows)</p>
</td>
        </tr>
        <tr id="Key.MUTE">
<td><h3 id="Key.MUTE" class="add-link hide-from-toc">MUTE</h3></td>
            <td><code>458879</code></td>
            <td><p>Mute</p>
<p>Silences played sounds.</p>
</td>
        </tr>
        <tr id="Key.VOLUME_DOWN">
<td><h3 id="Key.VOLUME_DOWN" class="add-link hide-from-toc">VOLUME_DOWN</h3></td>
            <td><code>458881</code></td>
            <td><p>Turn volume down</p>
</td>
        </tr>
        <tr id="Key.VOLUME_UP">
<td><h3 id="Key.VOLUME_UP" class="add-link hide-from-toc">VOLUME_UP</h3></td>
            <td><code>458880</code></td>
            <td><p>Turn volume up</p>
</td>
        </tr>
        <tr id="Key.PLAY_PAUSE">
<td><h3 id="Key.PLAY_PAUSE" class="add-link hide-from-toc">PLAY_PAUSE</h3></td>
            <td><code>786637</code></td>
            <td><p>Play media, or pause media if playing</p>
</td>
        </tr>
        <tr id="Key.MEDIA_MUTE">
<td><h3 id="Key.MEDIA_MUTE" class="add-link hide-from-toc">MEDIA_MUTE</h3></td>
            <td><code>786658</code></td>
            <td><p>Media mute</p>
<p>Silences media playback. Other sounds may still be heard, e.g. system
notification sounds.</p>
</td>
        </tr>
        <tr id="Key.MEDIA_VOLUME_INCREMENT">
<td><h3 id="Key.MEDIA_VOLUME_INCREMENT" class="add-link hide-from-toc">MEDIA_VOLUME_INCREMENT</h3></td>
            <td><code>786665</code></td>
            <td><p>Volume Increment</p>
</td>
        </tr>
        <tr id="Key.MEDIA_VOLUME_DECREMENT">
<td><h3 id="Key.MEDIA_VOLUME_DECREMENT" class="add-link hide-from-toc">MEDIA_VOLUME_DECREMENT</h3></td>
            <td><code>786666</code></td>
            <td><p>Volume Decrement</p>
</td>
        </tr>
        <tr id="Key.AC_BACK">
<td><h3 id="Key.AC_BACK" class="add-link hide-from-toc">AC_BACK</h3></td>
            <td><code>786980</code></td>
            <td><p>Back</p>
<p>Go back to the previous page in the browser.
This, and other action keys are <a href="https://source.chromium.org/chromium/chromium/src/+/main:ui/events/keycodes/dom/dom_code_data.inc">defined in Chromium</a>.</p>
</td>
        </tr>
        <tr id="Key.AC_REFRESH">
<td><h3 id="Key.AC_REFRESH" class="add-link hide-from-toc">AC_REFRESH</h3></td>
            <td><code>786983</code></td>
            <td><p>Refresh</p>
<p>Refresh the current page in the browser.</p>
</td>
        </tr>
        <tr id="Key.AC_FULL_SCREEN_VIEW">
<td><h3 id="Key.AC_FULL_SCREEN_VIEW" class="add-link hide-from-toc">AC_FULL_SCREEN_VIEW</h3></td>
            <td><code>786992</code></td>
            <td><p>Full screen view</p>
<p>Zooms the focused window to full screen.</p>
</td>
        </tr>
        <tr id="Key.AC_SELECT_TASK_APPLICATION">
<td><h3 id="Key.AC_SELECT_TASK_APPLICATION" class="add-link hide-from-toc">AC_SELECT_TASK_APPLICATION</h3></td>
            <td><code>786850</code></td>
            <td><p>Select task/application</p>
<p>Shows the task selection window</p>
</td>
        </tr>
        <tr id="Key.BRIGHTNESS_DOWN">
<td><h3 id="Key.BRIGHTNESS_DOWN" class="add-link hide-from-toc">BRIGHTNESS_DOWN</h3></td>
            <td><code>786543</code></td>
            <td><p>Reduce screen brightness</p>
</td>
        </tr>
        <tr id="Key.BRIGHTNESS_UP">
<td><h3 id="Key.BRIGHTNESS_UP" class="add-link hide-from-toc">BRIGHTNESS_UP</h3></td>
            <td><code>786544</code></td>
            <td><p>Increase screen brightness</p>
</td>
        </tr>
        <tr id="Key.ASSISTANT">
<td><h3 id="Key.ASSISTANT" class="add-link hide-from-toc">ASSISTANT</h3></td>
            <td><code>4294901761</code></td>
            <td><p>NOTE: the following are self-defined and do not have to follow the HID usage pages.
We use HID-Vendor-Specific page 0xFFFF to represent Fuchsia defined keys.
Assistant Key.</p>
</td>
        </tr>
        <tr id="Key.POWER">
<td><h3 id="Key.POWER" class="add-link hide-from-toc">POWER</h3></td>
            <td><code>4294901762</code></td>
            <td><p>Power Button.</p>
</td>
        </tr>
        <tr id="Key.SLEEP">
<td><h3 id="Key.SLEEP" class="add-link hide-from-toc">SLEEP</h3></td>
            <td><code>4294901763</code></td>
            <td><p>Sleep Button.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="Key.UNKNOWN_0055">
<td><h3 id="Key.UNKNOWN_0055" class="add-link hide-from-toc">UNKNOWN_0055</h3></td>
            <td><code>4294901845</code></td>
            <td><p>Warning: following keycodes maybe changed in the future, please don't use!!!
We use following keycodes in starnix tests. Most of them are keycodes in non-US keyboard
layouts, we may move them to meaning enum once we support those keyboard layouts.
See b/311425670 for details.</p>
</td>
        </tr>
        <tr id="Key.UNKNOWN_0056">
<td><h3 id="Key.UNKNOWN_0056" class="add-link hide-from-toc">UNKNOWN_0056</h3></td>
            <td><code>4294901846</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0059">
<td><h3 id="Key.UNKNOWN_0059" class="add-link hide-from-toc">UNKNOWN_0059</h3></td>
            <td><code>4294901849</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_005C">
<td><h3 id="Key.UNKNOWN_005C" class="add-link hide-from-toc">UNKNOWN_005C</h3></td>
            <td><code>4294901852</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_005D">
<td><h3 id="Key.UNKNOWN_005D" class="add-link hide-from-toc">UNKNOWN_005D</h3></td>
            <td><code>4294901853</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_005E">
<td><h3 id="Key.UNKNOWN_005E" class="add-link hide-from-toc">UNKNOWN_005E</h3></td>
            <td><code>4294901854</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0079">
<td><h3 id="Key.UNKNOWN_0079" class="add-link hide-from-toc">UNKNOWN_0079</h3></td>
            <td><code>4294901881</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_007A">
<td><h3 id="Key.UNKNOWN_007A" class="add-link hide-from-toc">UNKNOWN_007A</h3></td>
            <td><code>4294901882</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_007B">
<td><h3 id="Key.UNKNOWN_007B" class="add-link hide-from-toc">UNKNOWN_007B</h3></td>
            <td><code>4294901883</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_007C">
<td><h3 id="Key.UNKNOWN_007C" class="add-link hide-from-toc">UNKNOWN_007C</h3></td>
            <td><code>4294901884</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0085">
<td><h3 id="Key.UNKNOWN_0085" class="add-link hide-from-toc">UNKNOWN_0085</h3></td>
            <td><code>4294901893</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0087">
<td><h3 id="Key.UNKNOWN_0087" class="add-link hide-from-toc">UNKNOWN_0087</h3></td>
            <td><code>4294901895</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0089">
<td><h3 id="Key.UNKNOWN_0089" class="add-link hide-from-toc">UNKNOWN_0089</h3></td>
            <td><code>4294901897</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_009C">
<td><h3 id="Key.UNKNOWN_009C" class="add-link hide-from-toc">UNKNOWN_009C</h3></td>
            <td><code>4294901916</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_009F">
<td><h3 id="Key.UNKNOWN_009F" class="add-link hide-from-toc">UNKNOWN_009F</h3></td>
            <td><code>4294901919</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00A0">
<td><h3 id="Key.UNKNOWN_00A0" class="add-link hide-from-toc">UNKNOWN_00A0</h3></td>
            <td><code>4294901920</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00A2">
<td><h3 id="Key.UNKNOWN_00A2" class="add-link hide-from-toc">UNKNOWN_00A2</h3></td>
            <td><code>4294901922</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00A3">
<td><h3 id="Key.UNKNOWN_00A3" class="add-link hide-from-toc">UNKNOWN_00A3</h3></td>
            <td><code>4294901923</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00A5">
<td><h3 id="Key.UNKNOWN_00A5" class="add-link hide-from-toc">UNKNOWN_00A5</h3></td>
            <td><code>4294901925</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00A6">
<td><h3 id="Key.UNKNOWN_00A6" class="add-link hide-from-toc">UNKNOWN_00A6</h3></td>
            <td><code>4294901926</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00A7">
<td><h3 id="Key.UNKNOWN_00A7" class="add-link hide-from-toc">UNKNOWN_00A7</h3></td>
            <td><code>4294901927</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00A8">
<td><h3 id="Key.UNKNOWN_00A8" class="add-link hide-from-toc">UNKNOWN_00A8</h3></td>
            <td><code>4294901928</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00A9">
<td><h3 id="Key.UNKNOWN_00A9" class="add-link hide-from-toc">UNKNOWN_00A9</h3></td>
            <td><code>4294901929</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00AD">
<td><h3 id="Key.UNKNOWN_00AD" class="add-link hide-from-toc">UNKNOWN_00AD</h3></td>
            <td><code>4294901933</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00B1">
<td><h3 id="Key.UNKNOWN_00B1" class="add-link hide-from-toc">UNKNOWN_00B1</h3></td>
            <td><code>4294901937</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00B2">
<td><h3 id="Key.UNKNOWN_00B2" class="add-link hide-from-toc">UNKNOWN_00B2</h3></td>
            <td><code>4294901938</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00B3">
<td><h3 id="Key.UNKNOWN_00B3" class="add-link hide-from-toc">UNKNOWN_00B3</h3></td>
            <td><code>4294901939</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00B4">
<td><h3 id="Key.UNKNOWN_00B4" class="add-link hide-from-toc">UNKNOWN_00B4</h3></td>
            <td><code>4294901940</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00C9">
<td><h3 id="Key.UNKNOWN_00C9" class="add-link hide-from-toc">UNKNOWN_00C9</h3></td>
            <td><code>4294901961</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00CF">
<td><h3 id="Key.UNKNOWN_00CF" class="add-link hide-from-toc">UNKNOWN_00CF</h3></td>
            <td><code>4294901967</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00D0">
<td><h3 id="Key.UNKNOWN_00D0" class="add-link hide-from-toc">UNKNOWN_00D0</h3></td>
            <td><code>4294901968</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00D4">
<td><h3 id="Key.UNKNOWN_00D4" class="add-link hide-from-toc">UNKNOWN_00D4</h3></td>
            <td><code>4294901972</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_00E2">
<td><h3 id="Key.UNKNOWN_00E2" class="add-link hide-from-toc">UNKNOWN_00E2</h3></td>
            <td><code>4294901986</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0120">
<td><h3 id="Key.UNKNOWN_0120" class="add-link hide-from-toc">UNKNOWN_0120</h3></td>
            <td><code>4294902048</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0121">
<td><h3 id="Key.UNKNOWN_0121" class="add-link hide-from-toc">UNKNOWN_0121</h3></td>
            <td><code>4294902049</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0122">
<td><h3 id="Key.UNKNOWN_0122" class="add-link hide-from-toc">UNKNOWN_0122</h3></td>
            <td><code>4294902050</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0123">
<td><h3 id="Key.UNKNOWN_0123" class="add-link hide-from-toc">UNKNOWN_0123</h3></td>
            <td><code>4294902051</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0124">
<td><h3 id="Key.UNKNOWN_0124" class="add-link hide-from-toc">UNKNOWN_0124</h3></td>
            <td><code>4294902052</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0125">
<td><h3 id="Key.UNKNOWN_0125" class="add-link hide-from-toc">UNKNOWN_0125</h3></td>
            <td><code>4294902053</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0126">
<td><h3 id="Key.UNKNOWN_0126" class="add-link hide-from-toc">UNKNOWN_0126</h3></td>
            <td><code>4294902054</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0127">
<td><h3 id="Key.UNKNOWN_0127" class="add-link hide-from-toc">UNKNOWN_0127</h3></td>
            <td><code>4294902055</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0128">
<td><h3 id="Key.UNKNOWN_0128" class="add-link hide-from-toc">UNKNOWN_0128</h3></td>
            <td><code>4294902056</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0129">
<td><h3 id="Key.UNKNOWN_0129" class="add-link hide-from-toc">UNKNOWN_0129</h3></td>
            <td><code>4294902057</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_012A">
<td><h3 id="Key.UNKNOWN_012A" class="add-link hide-from-toc">UNKNOWN_012A</h3></td>
            <td><code>4294902058</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_012B">
<td><h3 id="Key.UNKNOWN_012B" class="add-link hide-from-toc">UNKNOWN_012B</h3></td>
            <td><code>4294902059</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_012C">
<td><h3 id="Key.UNKNOWN_012C" class="add-link hide-from-toc">UNKNOWN_012C</h3></td>
            <td><code>4294902060</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_012D">
<td><h3 id="Key.UNKNOWN_012D" class="add-link hide-from-toc">UNKNOWN_012D</h3></td>
            <td><code>4294902061</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_012E">
<td><h3 id="Key.UNKNOWN_012E" class="add-link hide-from-toc">UNKNOWN_012E</h3></td>
            <td><code>4294902062</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_012F">
<td><h3 id="Key.UNKNOWN_012F" class="add-link hide-from-toc">UNKNOWN_012F</h3></td>
            <td><code>4294902063</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0130">
<td><h3 id="Key.UNKNOWN_0130" class="add-link hide-from-toc">UNKNOWN_0130</h3></td>
            <td><code>4294902064</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0131">
<td><h3 id="Key.UNKNOWN_0131" class="add-link hide-from-toc">UNKNOWN_0131</h3></td>
            <td><code>4294902065</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0132">
<td><h3 id="Key.UNKNOWN_0132" class="add-link hide-from-toc">UNKNOWN_0132</h3></td>
            <td><code>4294902066</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0133">
<td><h3 id="Key.UNKNOWN_0133" class="add-link hide-from-toc">UNKNOWN_0133</h3></td>
            <td><code>4294902067</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0134">
<td><h3 id="Key.UNKNOWN_0134" class="add-link hide-from-toc">UNKNOWN_0134</h3></td>
            <td><code>4294902068</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0135">
<td><h3 id="Key.UNKNOWN_0135" class="add-link hide-from-toc">UNKNOWN_0135</h3></td>
            <td><code>4294902069</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0136">
<td><h3 id="Key.UNKNOWN_0136" class="add-link hide-from-toc">UNKNOWN_0136</h3></td>
            <td><code>4294902070</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0137">
<td><h3 id="Key.UNKNOWN_0137" class="add-link hide-from-toc">UNKNOWN_0137</h3></td>
            <td><code>4294902071</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0138">
<td><h3 id="Key.UNKNOWN_0138" class="add-link hide-from-toc">UNKNOWN_0138</h3></td>
            <td><code>4294902072</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0139">
<td><h3 id="Key.UNKNOWN_0139" class="add-link hide-from-toc">UNKNOWN_0139</h3></td>
            <td><code>4294902073</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_013A">
<td><h3 id="Key.UNKNOWN_013A" class="add-link hide-from-toc">UNKNOWN_013A</h3></td>
            <td><code>4294902074</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_013B">
<td><h3 id="Key.UNKNOWN_013B" class="add-link hide-from-toc">UNKNOWN_013B</h3></td>
            <td><code>4294902075</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_013C">
<td><h3 id="Key.UNKNOWN_013C" class="add-link hide-from-toc">UNKNOWN_013C</h3></td>
            <td><code>4294902076</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_013D">
<td><h3 id="Key.UNKNOWN_013D" class="add-link hide-from-toc">UNKNOWN_013D</h3></td>
            <td><code>4294902077</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_013E">
<td><h3 id="Key.UNKNOWN_013E" class="add-link hide-from-toc">UNKNOWN_013E</h3></td>
            <td><code>4294902078</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0161">
<td><h3 id="Key.UNKNOWN_0161" class="add-link hide-from-toc">UNKNOWN_0161</h3></td>
            <td><code>4294902113</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_016A">
<td><h3 id="Key.UNKNOWN_016A" class="add-link hide-from-toc">UNKNOWN_016A</h3></td>
            <td><code>4294902122</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_016E">
<td><h3 id="Key.UNKNOWN_016E" class="add-link hide-from-toc">UNKNOWN_016E</h3></td>
            <td><code>4294902126</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0172">
<td><h3 id="Key.UNKNOWN_0172" class="add-link hide-from-toc">UNKNOWN_0172</h3></td>
            <td><code>4294902130</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0179">
<td><h3 id="Key.UNKNOWN_0179" class="add-link hide-from-toc">UNKNOWN_0179</h3></td>
            <td><code>4294902137</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_018E">
<td><h3 id="Key.UNKNOWN_018E" class="add-link hide-from-toc">UNKNOWN_018E</h3></td>
            <td><code>4294902158</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_018F">
<td><h3 id="Key.UNKNOWN_018F" class="add-link hide-from-toc">UNKNOWN_018F</h3></td>
            <td><code>4294902159</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0190">
<td><h3 id="Key.UNKNOWN_0190" class="add-link hide-from-toc">UNKNOWN_0190</h3></td>
            <td><code>4294902160</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0191">
<td><h3 id="Key.UNKNOWN_0191" class="add-link hide-from-toc">UNKNOWN_0191</h3></td>
            <td><code>4294902161</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0192">
<td><h3 id="Key.UNKNOWN_0192" class="add-link hide-from-toc">UNKNOWN_0192</h3></td>
            <td><code>4294902162</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0193">
<td><h3 id="Key.UNKNOWN_0193" class="add-link hide-from-toc">UNKNOWN_0193</h3></td>
            <td><code>4294902163</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_0195">
<td><h3 id="Key.UNKNOWN_0195" class="add-link hide-from-toc">UNKNOWN_0195</h3></td>
            <td><code>4294902165</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_01D0">
<td><h3 id="Key.UNKNOWN_01D0" class="add-link hide-from-toc">UNKNOWN_01D0</h3></td>
            <td><code>4294902224</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_020A">
<td><h3 id="Key.UNKNOWN_020A" class="add-link hide-from-toc">UNKNOWN_020A</h3></td>
            <td><code>4294902282</code></td>
            <td></td>
        </tr>
        <tr id="Key.UNKNOWN_020B">
<td><h3 id="Key.UNKNOWN_020B" class="add-link hide-from-toc">UNKNOWN_020B</h3></td>
            <td><code>4294902283</code></td>
            <td></td>
        </tr>
</table>

### KeymapId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#KeymapId data-text="KeymapId"}
Type: <code>uint32</code>

*Defined in [fuchsia.input/keymap.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/keymap.fidl;l=10)*
<p>Keymaps that should always be present and selectable.  The fallback keymaps
may be useful on their own but are mainly here to ensure that at least some
keymap is present if no other custom keymaps have been defined or in use.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="KeymapId.US_QWERTY">
<td><h3 id="KeymapId.US_QWERTY" class="add-link hide-from-toc">US_QWERTY</h3></td>
            <td><code>0</code></td>
            <td><p>The US_QWERTY keymap.  This is also the default if no settings are
ever applied.</p>
</td>
        </tr>
        <tr id="KeymapId.FR_AZERTY">
<td><h3 id="KeymapId.FR_AZERTY" class="add-link hide-from-toc">FR_AZERTY</h3></td>
            <td><code>1</code></td>
            <td><p>The FR AZERTY keymap.</p>
</td>
        </tr>
        <tr id="KeymapId.US_DVORAK">
<td><h3 id="KeymapId.US_DVORAK" class="add-link hide-from-toc">US_DVORAK</h3></td>
            <td><code>2</code></td>
            <td><p>The US Dvorak keymap.</p>
</td>
        </tr>
        <tr id="KeymapId.US_COLEMAK">
<td><h3 id="KeymapId.US_COLEMAK" class="add-link hide-from-toc">US_COLEMAK</h3></td>
            <td><code>3</code></td>
            <td><p>The US Colemak keymap.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 10</span></div>
</td>
        </tr>
</table>

### UnitType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#UnitType data-text="UnitType"}
Type: <code>uint32</code>

*Defined in [fuchsia.input/units.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/units.fidl;l=13)*
<p>This provides an easy, standardized way to specify units. New units can
be added as needed. Each UnitType should be named after a specific unit that
should be fully distinguished by the name (E.g: Use METERS instead of
DISTANCE). More complicated units that need to be differentiated should
begin with SI_ (for Internation System of Units) or ENGLISH_ (for English
System of Units).</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="UnitType.NONE">
<td><h3 id="UnitType.NONE" class="add-link hide-from-toc">NONE</h3></td>
            <td><code>0</code></td>
            <td><p>The device did not specify units.</p>
</td>
        </tr>
        <tr id="UnitType.OTHER">
<td><h3 id="UnitType.OTHER" class="add-link hide-from-toc">OTHER</h3></td>
            <td><code>1</code></td>
            <td><p>The device specified units that are not convertible to any of the other units.</p>
</td>
        </tr>
        <tr id="UnitType.METERS">
<td><h3 id="UnitType.METERS" class="add-link hide-from-toc">METERS</h3></td>
            <td><code>2</code></td>
            <td><p>A measurement of distance in meters.</p>
</td>
        </tr>
        <tr id="UnitType.GRAMS">
<td><h3 id="UnitType.GRAMS" class="add-link hide-from-toc">GRAMS</h3></td>
            <td><code>3</code></td>
            <td><p>A measurement of mass in grams.</p>
</td>
        </tr>
        <tr id="UnitType.DEGREES">
<td><h3 id="UnitType.DEGREES" class="add-link hide-from-toc">DEGREES</h3></td>
            <td><code>4</code></td>
            <td><p>A measurement of rotation in degrees.</p>
</td>
        </tr>
        <tr id="UnitType.ENGLISH_ANGULAR_VELOCITY">
<td><h3 id="UnitType.ENGLISH_ANGULAR_VELOCITY" class="add-link hide-from-toc">ENGLISH_ANGULAR_VELOCITY</h3></td>
            <td><code>5</code></td>
            <td><p>A measurement of angular velocity in degrees per second.</p>
</td>
        </tr>
        <tr id="UnitType.SI_LINEAR_VELOCITY">
<td><h3 id="UnitType.SI_LINEAR_VELOCITY" class="add-link hide-from-toc">SI_LINEAR_VELOCITY</h3></td>
            <td><code>6</code></td>
            <td><p>A measurement of linear velocity in meters per second.</p>
</td>
        </tr>
        <tr id="UnitType.SI_LINEAR_ACCELERATION">
<td><h3 id="UnitType.SI_LINEAR_ACCELERATION" class="add-link hide-from-toc">SI_LINEAR_ACCELERATION</h3></td>
            <td><code>7</code></td>
            <td><p>A measurement of acceleration in meters per second squared.</p>
</td>
        </tr>
        <tr id="UnitType.WEBERS">
<td><h3 id="UnitType.WEBERS" class="add-link hide-from-toc">WEBERS</h3></td>
            <td><code>8</code></td>
            <td><p>A measure of magnetic flux in webers.</p>
</td>
        </tr>
        <tr id="UnitType.CANDELAS">
<td><h3 id="UnitType.CANDELAS" class="add-link hide-from-toc">CANDELAS</h3></td>
            <td><code>9</code></td>
            <td><p>A measurement of luminous intensity in candelas.</p>
</td>
        </tr>
        <tr id="UnitType.PASCALS">
<td><h3 id="UnitType.PASCALS" class="add-link hide-from-toc">PASCALS</h3></td>
            <td><code>10</code></td>
            <td><p>A measurement of pressure in pascals.</p>
</td>
        </tr>
        <tr id="UnitType.LUX">
<td><h3 id="UnitType.LUX" class="add-link hide-from-toc">LUX</h3></td>
            <td><code>11</code></td>
            <td><p>A measurement of luminous flux in lumens per meter squared.</p>
</td>
        </tr>
        <tr id="UnitType.SECONDS">
<td><h3 id="UnitType.SECONDS" class="add-link hide-from-toc">SECONDS</h3></td>
            <td><code>12</code></td>
            <td><p>A measurement of seconds.</p>
</td>
        </tr>
</table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="CONSUMER_CONTROL_MAX_NUM_BUTTONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/button.fidl;l=9">CONSUMER_CONTROL_MAX_NUM_BUTTONS</a></td>
                <td>
                    <code>255</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Hardcoded max sizes for ConsumerControl vectors. These sizes should be increased
if we ever see a device with more objects than can be represented.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="KEYBOARD_MAX_NUM_KEYS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/keys.fidl;l=9">KEYBOARD_MAX_NUM_KEYS</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A hardcoded number of max keys per report. This should be increased in the future if
we see devices with more than the max amount.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="MOUSE_MAX_NUM_BUTTONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/mouse.fidl;l=9">MOUSE_MAX_NUM_BUTTONS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A hardcoded number of max mouse buttons. This should be increased in the future
if we ever see mice with more buttons.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="TOUCH_MAX_CONTACTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/touch.fidl;l=9">TOUCH_MAX_CONTACTS</a></td>
                <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>A hardcoded number of max contacts per report. This should be increased in the future if
we see devices with more than the max amount.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
        <tr id="TOUCH_MAX_NUM_BUTTONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.input/touch.fidl;l=13">TOUCH_MAX_NUM_BUTTONS</a></td>
                <td>
                    <code>10</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maximum number of touch buttons per report.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 32</span></div>
</td>
        </tr>
</table>
