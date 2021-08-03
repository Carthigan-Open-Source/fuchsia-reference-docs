<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.gpioimpl



## **PROTOCOLS**

## GpioImpl {#GpioImpl}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=11)*



### ConfigIn {#GpioImpl.ConfigIn}

<p>Configures a GPIO for input.</p>


#### Request {#GpioImpl.ConfigIn_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#GpioImpl.ConfigIn_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### ConfigOut {#GpioImpl.ConfigOut}

<p>Configures a GPIO for output.</p>


#### Request {#GpioImpl.ConfigOut_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>initial_value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#GpioImpl.ConfigOut_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### GetInterrupt {#GpioImpl.GetInterrupt}

<p>Gets an interrupt object pertaining to a particular GPIO pin.</p>


#### Request {#GpioImpl.GetInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#GpioImpl.GetInterrupt_Response}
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

### Read {#GpioImpl.Read}

<p>Reads the current value of a GPIO (0 or 1).</p>


#### Request {#GpioImpl.Read_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#GpioImpl.Read_Response}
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

### ReleaseInterrupt {#GpioImpl.ReleaseInterrupt}

<p>Release the interrupt.</p>


#### Request {#GpioImpl.ReleaseInterrupt_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#GpioImpl.ReleaseInterrupt_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetAltFunction {#GpioImpl.SetAltFunction}

<p>Configures the GPIO pin for an alternate function (I2C, SPI, etc)
the interpretation of &quot;function&quot; is platform dependent.</p>


#### Request {#GpioImpl.SetAltFunction_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>function</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#GpioImpl.SetAltFunction_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### SetDriveStrength {#GpioImpl.SetDriveStrength}

<p>Configures the GPIO pin drive strength.</p>


#### Request {#GpioImpl.SetDriveStrength_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>ua</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>


#### Response {#GpioImpl.SetDriveStrength_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr></table>

### SetPolarity {#GpioImpl.SetPolarity}

<p>Set GPIO polarity.</p>


#### Request {#GpioImpl.SetPolarity_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>polarity</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.gpio/'>fuchsia.hardware.gpio</a>/<a class='link' href='../fuchsia.hardware.gpio/#GpioPolarity'>GpioPolarity</a></code>
            </td>
        </tr></table>


#### Response {#GpioImpl.SetPolarity_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### Write {#GpioImpl.Write}

<p>Sets the current value of the GPIO (any non-zero value maps to 1).</p>


#### Request {#GpioImpl.Write_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr></table>


#### Response {#GpioImpl.Write_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**













