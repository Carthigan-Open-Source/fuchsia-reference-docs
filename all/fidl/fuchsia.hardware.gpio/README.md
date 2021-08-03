<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.gpio



## **PROTOCOLS**

## Gpio {#Gpio}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.gpio/gpio.fidl;l=22)*



### ConfigIn {#Gpio.ConfigIn}

<p>Configures a GPIO for input.</p>


#### Request {#Gpio.ConfigIn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Gpio.ConfigIn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigOut {#Gpio.ConfigOut}

<p>Configures a GPIO for output.</p>


#### Request {#Gpio.ConfigOut_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>initial_value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Gpio.ConfigOut_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetInterrupt {#Gpio.GetInterrupt}

<p>Gets an interrupt object pertaining to a particular GPIO pin.</p>


#### Request {#Gpio.GetInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Gpio.GetInterrupt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
        </tr></table>

### Read {#Gpio.Read}

<p>Reads the current value of a GPIO (0 or 1).</p>


#### Request {#Gpio.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Gpio.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>

### ReleaseInterrupt {#Gpio.ReleaseInterrupt}

<p>Release the interrupt.</p>


#### Request {#Gpio.ReleaseInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Gpio.ReleaseInterrupt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetAltFunction {#Gpio.SetAltFunction}

<p>Configures the GPIO pin for an alternate function (I2C, SPI, etc)
the interpretation of &quot;function&quot; is platform dependent.</p>


#### Request {#Gpio.SetAltFunction_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>function</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Gpio.SetAltFunction_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetDriveStrength {#Gpio.SetDriveStrength}

<p>Set GPIO drive strength.</p>


#### Request {#Gpio.SetDriveStrength_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ds_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Gpio.SetDriveStrength_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual_ds_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SetPolarity {#Gpio.SetPolarity}

<p>Set GPIO polarity.</p>


#### Request {#Gpio.SetPolarity_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>polarity</code></td>
            <td>
                <code><a class='link' href='#GpioPolarity'>GpioPolarity</a></code>
            </td>
        </tr></table>


#### Response {#Gpio.SetPolarity_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Write {#Gpio.Write}

<p>Sets the current value of the GPIO (any non-zero value maps to 1).</p>


#### Request {#Gpio.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Gpio.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

## Gpio {#Gpio}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=16)*



### ConfigIn {#Gpio.ConfigIn}

<p>Configures a GPIO for input.</p>


#### Request {#Gpio.ConfigIn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#GpioFlags'>GpioFlags</a></code>
            </td>
        </tr></table>


#### Response {#Gpio.ConfigIn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigIn_Result'>Gpio_ConfigIn_Result</a></code>
            </td>
        </tr></table>

### ConfigOut {#Gpio.ConfigOut}

<p>Configures a GPIO for output.</p>


#### Request {#Gpio.ConfigOut_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>initial_value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Gpio.ConfigOut_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigOut_Result'>Gpio_ConfigOut_Result</a></code>
            </td>
        </tr></table>

### Read {#Gpio.Read}

<p>Reads the current value of a GPIO (0 or 1).</p>


#### Request {#Gpio.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Gpio.Read_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_Read_Result'>Gpio_Read_Result</a></code>
            </td>
        </tr></table>

### SetDriveStrength {#Gpio.SetDriveStrength}

<p>Sets the drive strength of the GPIO.
actual_ds_ua is always &gt;= ds_ua. If ds_ua is larger than max value, the drive strength will be set to the max value.
Return error if unable to set drive strength. actual_ds_ua is not set in this case.</p>


#### Request {#Gpio.SetDriveStrength_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ds_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#Gpio.SetDriveStrength_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetDriveStrength_Result'>Gpio_SetDriveStrength_Result</a></code>
            </td>
        </tr></table>

### Write {#Gpio.Write}

<p>Sets the current value of the GPIO (any non-zero value maps to 1).</p>


#### Request {#Gpio.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#Gpio.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_Write_Result'>Gpio_Write_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Gpio_ConfigIn_Response  {#Gpio_ConfigIn_Response data-text="Gpio_ConfigIn_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=20)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Gpio_ConfigOut_Response  {#Gpio_ConfigOut_Response data-text="Gpio_ConfigOut_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=25)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Gpio_Read_Response  {#Gpio_Read_Response data-text="Gpio_Read_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=28)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Gpio_Read_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Gpio_SetDriveStrength_Response  {#Gpio_SetDriveStrength_Response data-text="Gpio_SetDriveStrength_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=42)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Gpio_SetDriveStrength_Response.actual_ds_ua">
            <td><code>actual_ds_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### Gpio_Write_Response  {#Gpio_Write_Response data-text="Gpio_Write_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=35)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### GpioFlags [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#GpioFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=9)*

<p>Flags for <code>ConfigIn</code>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GpioFlags.PULL_DOWN">
            <td><code>PULL_DOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="GpioFlags.PULL_UP">
            <td><code>PULL_UP</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="GpioFlags.NO_PULL">
            <td><code>NO_PULL</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="GpioFlags.PULL_MASK">
            <td><code>PULL_MASK</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr></table>

### GpioPolarity [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#GpioPolarity}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.gpio/gpio.fidl;l=15)*

<p>Values for <code>SetPolarity</code>.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GpioPolarity.LOW">
            <td><code>LOW</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="GpioPolarity.HIGH">
            <td><code>HIGH</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr></table>





## **UNIONS**

### Gpio_ConfigIn_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Gpio_ConfigIn_Result data-text="Gpio_ConfigIn_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=20)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_ConfigIn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigIn_Response'>Gpio_ConfigIn_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Gpio_ConfigIn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Gpio_ConfigOut_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Gpio_ConfigOut_Result data-text="Gpio_ConfigOut_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_ConfigOut_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigOut_Response'>Gpio_ConfigOut_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Gpio_ConfigOut_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Gpio_Read_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Gpio_Read_Result data-text="Gpio_Read_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_Read_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_Read_Response'>Gpio_Read_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Gpio_Read_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Gpio_SetDriveStrength_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Gpio_SetDriveStrength_Result data-text="Gpio_SetDriveStrength_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=42)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_SetDriveStrength_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetDriveStrength_Response'>Gpio_SetDriveStrength_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Gpio_SetDriveStrength_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>

### Gpio_Write_Result [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#Gpio_Write_Result data-text="Gpio_Write_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=35)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_Write_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_Write_Response'>Gpio_Write_Response</a></code>
            </td>
            <td>
</td>
        </tr><tr id="Gpio_Write_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td>
</td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="GPIO_NO_PULL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.gpio/gpio.fidl;l=11">GPIO_NO_PULL</a></td>
            <td>
                    <code>2</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="GPIO_PULL_DOWN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.gpio/gpio.fidl;l=9">GPIO_PULL_DOWN</a></td>
            <td>
                    <code>0</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Flags for <code>ConfigIn</code>.</p>

</td>
        </tr>
    <tr id="GPIO_PULL_MASK">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.gpio/gpio.fidl;l=12">GPIO_PULL_MASK</a></td>
            <td>
                    <code>3</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    <tr id="GPIO_PULL_UP">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.gpio/gpio.fidl;l=10">GPIO_PULL_UP</a></td>
            <td>
                    <code>1</code>
                </td>
                <td><code>uint32</code></td>
            <td>
</td>
        </tr>
    
</table>



