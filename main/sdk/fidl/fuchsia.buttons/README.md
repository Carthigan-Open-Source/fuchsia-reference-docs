<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.buttons

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>




## **ENUMS**

### GpioButtonId [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GpioButtonId data-text="GpioButtonId"}
Type: <code>uint32</code>

*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=30)*
<p>All possible IDs of a button.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GpioButtonId.VOLUME_UP">
<td><h3 id="GpioButtonId.VOLUME_UP" class="add-link hide-from-toc">VOLUME_UP</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.VOLUME_DOWN">
<td><h3 id="GpioButtonId.VOLUME_DOWN" class="add-link hide-from-toc">VOLUME_DOWN</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.FDR">
<td><h3 id="GpioButtonId.FDR" class="add-link hide-from-toc">FDR</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.MIC_MUTE">
<td><h3 id="GpioButtonId.MIC_MUTE" class="add-link hide-from-toc">MIC_MUTE</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.PLAY_PAUSE">
<td><h3 id="GpioButtonId.PLAY_PAUSE" class="add-link hide-from-toc">PLAY_PAUSE</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.KEY_A">
<td><h3 id="GpioButtonId.KEY_A" class="add-link hide-from-toc">KEY_A</h3></td>
            <td><code>5</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.KEY_M">
<td><h3 id="GpioButtonId.KEY_M" class="add-link hide-from-toc">KEY_M</h3></td>
            <td><code>6</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.CAM_MUTE">
<td><h3 id="GpioButtonId.CAM_MUTE" class="add-link hide-from-toc">CAM_MUTE</h3></td>
            <td><code>7</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.MIC_AND_CAM_MUTE">
<td><h3 id="GpioButtonId.MIC_AND_CAM_MUTE" class="add-link hide-from-toc">MIC_AND_CAM_MUTE</h3></td>
            <td><code>8</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.FUNCTION">
<td><h3 id="GpioButtonId.FUNCTION" class="add-link hide-from-toc">FUNCTION</h3></td>
            <td><code>9</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.POWER">
<td><h3 id="GpioButtonId.POWER" class="add-link hide-from-toc">POWER</h3></td>
            <td><code>10</code></td>
            <td></td>
        </tr>
        <tr id="GpioButtonId.LID">
<td><h3 id="GpioButtonId.LID" class="add-link hide-from-toc">LID</h3></td>
            <td><code>11</code></td>
            <td><p>A lid switch (for example, a hall-effect sensor). Pressed while closed.</p>
</td>
        </tr>
</table>


## **TABLES**

### AdcButtonConfig  {#AdcButtonConfig data-text="AdcButtonConfig"}


*Defined in [fuchsia.buttons/adc_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/adc_buttons.fidl;l=10)*
<p>Analog-to-Digital Converter Buttons</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AdcButtonConfig.channel_idx">
<td><h3 id="AdcButtonConfig.channel_idx" class="add-link hide-from-toc">1</h3></td>
            <td><code>channel_idx</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>ADC Channel Index to read button value on.</p>
</td>
        </tr>
        <tr id="AdcButtonConfig.release_threshold">
<td><h3 id="AdcButtonConfig.release_threshold" class="add-link hide-from-toc">2</h3></td>
            <td><code>release_threshold</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>If press_threshold &lt;= value &lt;= release_threshold, button is pressed. Otherwise, not pressed.</p>
</td>
        </tr>
        <tr id="AdcButtonConfig.press_threshold">
<td><h3 id="AdcButtonConfig.press_threshold" class="add-link hide-from-toc">3</h3></td>
            <td><code>press_threshold</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
</table>

### AdcButtonsMetadata  {#AdcButtonsMetadata data-text="AdcButtonsMetadata"}


*Defined in [fuchsia.buttons/adc_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/adc_buttons.fidl;l=35)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AdcButtonsMetadata.polling_rate_usec">
<td><h3 id="AdcButtonsMetadata.polling_rate_usec" class="add-link hide-from-toc">1</h3></td>
            <td><code>polling_rate_usec</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Polling Rate in usec if exists.</p>
</td>
        </tr>
        <tr id="AdcButtonsMetadata.buttons">
<td><h3 id="AdcButtonsMetadata.buttons" class="add-link hide-from-toc">2</h3></td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Button'>Button</a>&gt;</code>
            </td>
            <td><p>Buttons.</p>
</td>
        </tr>
</table>

### Button  {#Button data-text="Button"}


*Defined in [fuchsia.buttons/adc_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/adc_buttons.fidl;l=24)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Button.types">
<td><h3 id="Button.types" class="add-link hide-from-toc">1</h3></td>
            <td><code>types</code></td>
            <td>
                <code>vector&lt;<a class='link' href='../fuchsia.input/'>fuchsia.input</a>/<a class='link' href='../fuchsia.input/#ConsumerControlButton'>ConsumerControlButton</a>&gt;</code>
            </td>
            <td><p>Button Types. A single button may affect multiple things and thus have multiple
functionalities. For example, a privacy switch that mutes both the camera and mic may map to
the combination of fuchsia.input.report.ConsumerControlButton.MIC_MUTE and CAMERA_DISABLE.</p>
</td>
        </tr>
        <tr id="Button.button_config">
<td><h3 id="Button.button_config" class="add-link hide-from-toc">2</h3></td>
            <td><code>button_config</code></td>
            <td>
                <code><a class='link' href='#ButtonConfig'>ButtonConfig</a></code>
            </td>
            <td><p>Button Config.</p>
</td>
        </tr>
</table>

### DirectGpioButton  {#DirectGpioButton data-text="DirectGpioButton"}


*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=10)*
<p>Configuration for a direct gpio button where the state of the button is represented by the value
of a gpio.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### GpioButtonConfig  {#GpioButtonConfig data-text="GpioButtonConfig"}


*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=77)*
<p>Configuration information of a button that uses gpios to function.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioButtonConfig.type">
<td><h3 id="GpioButtonConfig.type" class="add-link hide-from-toc">1</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#GpioButtonType'>GpioButtonType</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioButtonConfig.gpio_a_index">
<td><h3 id="GpioButtonConfig.gpio_a_index" class="add-link hide-from-toc">2</h3></td>
            <td><code>gpio_a_index</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Index of gpio A used.</p>
</td>
        </tr>
        <tr id="GpioButtonConfig.gpio_delay">
<td><h3 id="GpioButtonConfig.gpio_delay" class="add-link hide-from-toc">3</h3></td>
            <td><code>gpio_delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>For settling during matrix scan.</p>
</td>
        </tr>
        <tr id="GpioButtonConfig.id">
<td><h3 id="GpioButtonConfig.id" class="add-link hide-from-toc">4</h3></td>
            <td><code>id</code></td>
            <td>
                <code><a class='link' href='#GpioButtonId'>GpioButtonId</a></code>
            </td>
            <td><p>ID of the button.</p>
</td>
        </tr>
</table>

### GpioButtonsMetadata  {#GpioButtonsMetadata data-text="GpioButtonsMetadata"}


*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=100)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioButtonsMetadata.buttons">
<td><h3 id="GpioButtonsMetadata.buttons" class="add-link hide-from-toc">1</h3></td>
            <td><code>buttons</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#GpioButtonConfig'>GpioButtonConfig</a>&gt;</code>
            </td>
            <td><p>Configuration information for buttons that require gpio to function.</p>
</td>
        </tr>
        <tr id="GpioButtonsMetadata.gpios">
<td><h3 id="GpioButtonsMetadata.gpios" class="add-link hide-from-toc">2</h3></td>
            <td><code>gpios</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#GpioConfig'>GpioConfig</a>&gt;</code>
            </td>
            <td><p>Configuration information for the gpios used by |buttons|.</p>
</td>
        </tr>
</table>

### GpioConfig  {#GpioConfig data-text="GpioConfig"}


*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=91)*
<p>Configuration information of a gpio used by a button.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioConfig.type">
<td><h3 id="GpioConfig.type" class="add-link hide-from-toc">1</h3></td>
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#GpioType'>GpioType</a></code>
            </td>
            <td><p>The type of the gpio pin.</p>
</td>
        </tr>
        <tr id="GpioConfig.flags">
<td><h3 id="GpioConfig.flags" class="add-link hide-from-toc">2</h3></td>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#GpioFlag'>GpioFlag</a></code>
            </td>
            <td><p>The flags of the gpio pin.</p>
</td>
        </tr>
</table>

### InterruptGpio  {#InterruptGpio data-text="InterruptGpio"}


*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=47)*
<p>Gpio pin will trigger an interrupt when its value has changed.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
</table>

### MatrixGpioButton  {#MatrixGpioButton data-text="MatrixGpioButton"}


*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=13)*
<p>Configuration for a matrix gpio button.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MatrixGpioButton.gpio_b_index">
<td><h3 id="MatrixGpioButton.gpio_b_index" class="add-link hide-from-toc">1</h3></td>
            <td><code>gpio_b_index</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Index of gpio B (column) used. Gpio type must be <code>GpioType::matrix_output</code> (is driven most
of the time) and gpio A (row) must be <code>GpioType::interrupt</code> (triggers an interrupt most of
the time). During matrix scans columns are floated and rows are read.</p>
</td>
        </tr>
</table>

### MatrixOutputGpio  {#MatrixOutputGpio data-text="MatrixOutputGpio"}


*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=51)*
<p>Gpio pin's value continuously cycles through a row or column of a matrix of values that usually
represent a matrix of the states of buttons/components.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="MatrixOutputGpio.output_value">
<td><h3 id="MatrixOutputGpio.output_value" class="add-link hide-from-toc">1</h3></td>
            <td><code>output_value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Determines the buffer mode of the gpio. A value of 0 is output-low and anything else is
output-high.</p>
</td>
        </tr>
</table>

### PollGpio  {#PollGpio data-text="PollGpio"}


*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=58)*
<p>Gpio pin is constantly polled for its value.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PollGpio.period">
<td><h3 id="PollGpio.period" class="add-link hide-from-toc">1</h3></td>
            <td><code>period</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>Time between each poll.</p>
</td>
        </tr>
</table>


## **UNIONS**

### ButtonConfig [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ButtonConfig data-text="ButtonConfig"}
*Defined in [fuchsia.buttons/adc_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/adc_buttons.fidl;l=19)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ButtonConfig.adc">
<td><h3 id="ButtonConfig.adc" class="add-link hide-from-toc">1</h3></td>
            <td><code>adc</code></td>
            <td>
                <code><a class='link' href='#AdcButtonConfig'>AdcButtonConfig</a></code>
            </td>
            <td><p>ADC Buttons.</p>
</td>
        </tr>
</table>

### GpioButtonType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioButtonType data-text="GpioButtonType"}
*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=21)*
<p>Type of button.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioButtonType.direct">
<td><h3 id="GpioButtonType.direct" class="add-link hide-from-toc">1</h3></td>
            <td><code>direct</code></td>
            <td>
                <code><a class='link' href='#DirectGpioButton'>DirectGpioButton</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioButtonType.matrix">
<td><h3 id="GpioButtonType.matrix" class="add-link hide-from-toc">2</h3></td>
            <td><code>matrix</code></td>
            <td>
                <code><a class='link' href='#MatrixGpioButton'>MatrixGpioButton</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioType data-text="GpioType"}
*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=64)*
<p>The type of gpio.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioType.interrupt">
<td><h3 id="GpioType.interrupt" class="add-link hide-from-toc">1</h3></td>
            <td><code>interrupt</code></td>
            <td>
                <code><a class='link' href='#InterruptGpio'>InterruptGpio</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioType.matrix_output">
<td><h3 id="GpioType.matrix_output" class="add-link hide-from-toc">2</h3></td>
            <td><code>matrix_output</code></td>
            <td>
                <code><a class='link' href='#MatrixOutputGpio'>MatrixOutputGpio</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioType.poll">
<td><h3 id="GpioType.poll" class="add-link hide-from-toc">3</h3></td>
            <td><code>poll</code></td>
            <td>
                <code><a class='link' href='#PollGpio'>PollGpio</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### GpioFlag [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GpioFlag data-text="GpioFlag"}
Type: <code>uint32</code>

*Defined in [fuchsia.buttons/gpio_buttons.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=71)*
<p>Flags for configuriung gpio pin.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GpioFlag.INVERTED">
<td><h3 id="GpioFlag.INVERTED" class="add-link hide-from-toc">INVERTED</h3></td>
            <td>128</td>
            <td><p>Invert the gpio's signal.</p>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_GPIO_BUTTON_ID_ORD">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.buttons/gpio_buttons.fidl;l=27">MAX_GPIO_BUTTON_ID_ORD</a></td>
                <td>
                    <code>12</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum ordinal that GpioButtonId can be.</p>
</td>
        </tr>
</table>
