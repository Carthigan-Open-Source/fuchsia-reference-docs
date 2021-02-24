[TOC]

# fuchsia.hardware.gpio


## **PROTOCOLS**

## Gpio {#Gpio}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=17)*


### ConfigIn {#fuchsia.hardware.gpio/Gpio.ConfigIn}

<p>Configures a GPIO for input.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='#GpioFlags'>GpioFlags</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigIn_Result'>Gpio_ConfigIn_Result</a></code>
            </td>
        </tr></table>

### ConfigOut {#fuchsia.hardware.gpio/Gpio.ConfigOut}

<p>Configures a GPIO for output.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>initial_value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigOut_Result'>Gpio_ConfigOut_Result</a></code>
            </td>
        </tr></table>

### Read {#fuchsia.hardware.gpio/Gpio.Read}

<p>Reads the current value of a GPIO (0 or 1).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_Read_Result'>Gpio_Read_Result</a></code>
            </td>
        </tr></table>

### SetDriveStrength {#fuchsia.hardware.gpio/Gpio.SetDriveStrength}

<p>Sets the drive strength of the GPIO.
actual_ds_ua is always &gt;= ds_ua. If ds_ua is larger than max value, the drive strength will be set to the max value.
Return error if unable to set drive strength. actual_ds_ua is not set in this case.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>ds_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetDriveStrength_Result'>Gpio_SetDriveStrength_Result</a></code>
            </td>
        </tr></table>

### Write {#fuchsia.hardware.gpio/Gpio.Write}

<p>Sets the current value of the GPIO (any non-zero value maps to 1).</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Gpio_Write_Result'>Gpio_Write_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Gpio_ConfigIn_Response {#Gpio_ConfigIn_Response}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=19)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Gpio_ConfigOut_Response {#Gpio_ConfigOut_Response}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=22)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Gpio_Read_Response {#Gpio_Read_Response}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=25)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Gpio_Read_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_SetDriveStrength_Response {#Gpio_SetDriveStrength_Response}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=33)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Gpio_SetDriveStrength_Response.actual_ds_ua">
            <td><code>actual_ds_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_Write_Response {#Gpio_Write_Response}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=28)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### GpioFlags {#GpioFlags}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=10)*

<p>Flags for <code>ConfigIn</code>.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="GpioFlags.PULL_DOWN">
            <td><code>PULL_DOWN</code></td>
            <td><code>0</code></td>
            <td></td>
        </tr><tr id="GpioFlags.PULL_UP">
            <td><code>PULL_UP</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="GpioFlags.NO_PULL">
            <td><code>NO_PULL</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr id="GpioFlags.PULL_MASK">
            <td><code>PULL_MASK</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>





## **UNIONS**

### Gpio_ConfigIn_Result {#Gpio_ConfigIn_Result}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=19)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_ConfigIn_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigIn_Response'>Gpio_ConfigIn_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Gpio_ConfigIn_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Gpio_ConfigOut_Result {#Gpio_ConfigOut_Result}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=22)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_ConfigOut_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigOut_Response'>Gpio_ConfigOut_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Gpio_ConfigOut_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Gpio_Read_Result {#Gpio_Read_Result}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=25)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_Read_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_Read_Response'>Gpio_Read_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Gpio_Read_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Gpio_SetDriveStrength_Result {#Gpio_SetDriveStrength_Result}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=33)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_SetDriveStrength_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetDriveStrength_Response'>Gpio_SetDriveStrength_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Gpio_SetDriveStrength_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Gpio_Write_Result {#Gpio_Write_Result}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=28)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Gpio_Write_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_Write_Response'>Gpio_Write_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Gpio_Write_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







