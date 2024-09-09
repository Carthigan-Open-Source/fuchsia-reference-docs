<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.gpio

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=148)*


### OpenSession {#Device.OpenSession}

<p>Opens a new session on the device.</p>
<p>At most one session is permitted at one time; the server end will be
closed with <code>ZX_ERR_ALREADY_BOUND</code> if a session already exists.</p>



#### Request {#Device.OpenSession_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>session</code></td>
            <td>
                <code>server_end&lt;<a class='link' href='#Gpio'>Gpio</a>&gt;</code>
            </td>
        </tr>
</table>


## Gpio {#Gpio}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=48)*
<p>Common error codes:</p>
<ul>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The requested operation is not supported by this controller.</li>
</ul>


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
        </tr>
</table>


#### Response {#Gpio.ConfigIn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigIn_Result'>Gpio_ConfigIn_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Gpio.ConfigOut_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigOut_Result'>Gpio_ConfigOut_Result</a></code>
            </td>
        </tr>
</table>

### ConfigureInterrupt {#Gpio.ConfigureInterrupt}

<p>Configures the polarity of an interrupt and whether it is edge- or level-triggered. Only the
client with the interrupt can call <code>ConfigureInterrupt()</code>, unless no client has an
interrupt.</p>
<p>Returns <code>ZX_ERR_INVALID_ARGS</code> if no fields are set in <code>config</code>, or <code>ZX_ERR_ACCESS_DENIED</code> if
another client has the interrupt.</p>



#### Request {#Gpio.ConfigureInterrupt_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='#InterruptConfiguration'>InterruptConfiguration</a></code>
            </td>
        </tr>
</table>


#### Response {#Gpio.ConfigureInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigureInterrupt_Result'>Gpio_ConfigureInterrupt_Result</a></code>
            </td>
        </tr>
</table>

### GetDriveStrength {#Gpio.GetDriveStrength}

<p>Gets the configured drive strength of the GPIO in microamps (ua).</p>



#### Request {#Gpio.GetDriveStrength_Request}

&lt;EMPTY&gt;


#### Response {#Gpio.GetDriveStrength_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetDriveStrength_Result'>Gpio_GetDriveStrength_Result</a></code>
            </td>
        </tr>
</table>

### GetInterrupt {#Gpio.GetInterrupt}

<p>Gets an interrupt object pertaining to a particular GPIO pin. <code>flags</code>
is passed as the <code>options</code> parameter when
<a href="https://fuchsia.dev/fuchsia-src/reference/syscalls/interrupt_create">creating the interrupt</a>.</p>



#### Request {#Gpio.GetInterrupt_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Gpio.GetInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetInterrupt_Result'>Gpio_GetInterrupt_Result</a></code>
            </td>
        </tr>
</table>

### GetInterrupt2 {#Gpio.GetInterrupt2}

<p>Gets an interrupt object pertaining to a particular GPIO pin. Only one interrupt may
be outstanding per pin, and it must be released by calling <code>ReleaseInterrupt()</code> before the
next call to <code>GetInterrupt()</code> will succeed.</p>
<p>Returns <code>ZX_ERR_ALREADY_EXISTS</code> if <code>GetInterrupt()</code> has already been called without a
subsequent call to <code>ReleaseInterrupt()</code>, <code>ZX_ERR_INVALID_ARGS</code> if <code>options</code> is invalid, or
<code>ZX_ERR_ACCESS_DENIED</code> if another client has the interrupt.</p>



#### Request {#Gpio.GetInterrupt2_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#InterruptOptions'>InterruptOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#Gpio.GetInterrupt2_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetInterrupt2_Result'>Gpio_GetInterrupt2_Result</a></code>
            </td>
        </tr>
</table>

### GetName {#Gpio.GetName}

<p>Get the name of a GPIO.</p>



#### Request {#Gpio.GetName_Request}

&lt;EMPTY&gt;


#### Response {#Gpio.GetName_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetName_Result'>Gpio_GetName_Result</a></code>
            </td>
        </tr>
</table>

### GetPin {#Gpio.GetPin}

<p>Get the pin of a GPIO</p>



#### Request {#Gpio.GetPin_Request}

&lt;EMPTY&gt;


#### Response {#Gpio.GetPin_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetPin_Result'>Gpio_GetPin_Result</a></code>
            </td>
        </tr>
</table>

### Read {#Gpio.Read}

<p>Reads the current value of a GPIO, returning <code>true</code> for a high voltage and <code>false</code> for a
low voltage.</p>



#### Request {#Gpio.Read_Request}

&lt;EMPTY&gt;


#### Response {#Gpio.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_Read_Result'>Gpio_Read_Result</a></code>
            </td>
        </tr>
</table>

### ReleaseInterrupt {#Gpio.ReleaseInterrupt}

<p>Releases the interrupt, allowing <code>GetInterrupt()</code> to be called again or by another
client. A client's interrupt is automatically released when it disconnects from the
server.</p>
<p>Returns <code>ZX_ERR_NOT_FOUND</code> if the interrupt has already been released, or if
<code>GetInterrupt()</code> has not been called. Returns <code>ZX_ERR_ACCESS_DENIED</code> if another client has
the interrupt.</p>



#### Request {#Gpio.ReleaseInterrupt_Request}

&lt;EMPTY&gt;


#### Response {#Gpio.ReleaseInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_ReleaseInterrupt_Result'>Gpio_ReleaseInterrupt_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Gpio.SetAltFunction_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetAltFunction_Result'>Gpio_SetAltFunction_Result</a></code>
            </td>
        </tr>
</table>

### SetBufferMode {#Gpio.SetBufferMode}

<p>Configures the output buffer as per <code>mode</code>.</p>



#### Request {#Gpio.SetBufferMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#BufferMode'>BufferMode</a></code>
            </td>
        </tr>
</table>


#### Response {#Gpio.SetBufferMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetBufferMode_Result'>Gpio_SetBufferMode_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Gpio.SetDriveStrength_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetDriveStrength_Result'>Gpio_SetDriveStrength_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#Gpio.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Gpio_Write_Result'>Gpio_Write_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Gpio_ConfigIn_Response  {#Gpio_ConfigIn_Response data-text="Gpio_ConfigIn_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=62)*

&lt;EMPTY&gt;

### Gpio_ConfigOut_Response  {#Gpio_ConfigOut_Response data-text="Gpio_ConfigOut_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=67)*

&lt;EMPTY&gt;

### Gpio_ConfigureInterrupt_Response  {#Gpio_ConfigureInterrupt_Response data-text="Gpio_ConfigureInterrupt_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=136)*

&lt;EMPTY&gt;

### Gpio_GetDriveStrength_Response  {#Gpio_GetDriveStrength_Response data-text="Gpio_GetDriveStrength_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=101)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Gpio_GetDriveStrength_Response.result_ua">
            <td><code>result_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_GetInterrupt2_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Gpio_GetInterrupt2_Response data-text="Gpio_GetInterrupt2_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=115)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Gpio_GetInterrupt2_Response.interrupt">
            <td><code>interrupt</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_GetInterrupt_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Gpio_GetInterrupt_Response data-text="Gpio_GetInterrupt_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=124)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Gpio_GetInterrupt_Response.irq">
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_GetName_Response  {#Gpio_GetName_Response data-text="Gpio_GetName_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=55)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Gpio_GetName_Response.name">
            <td><code>name</code></td>
            <td>
                <code>string[256]</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_GetPin_Response  {#Gpio_GetPin_Response data-text="Gpio_GetPin_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=50)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Gpio_GetPin_Response.pin">
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_Read_Response  {#Gpio_Read_Response data-text="Gpio_Read_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=77)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Gpio_Read_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_ReleaseInterrupt_Response  {#Gpio_ReleaseInterrupt_Response data-text="Gpio_ReleaseInterrupt_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=145)*

&lt;EMPTY&gt;

### Gpio_SetAltFunction_Response  {#Gpio_SetAltFunction_Response data-text="Gpio_SetAltFunction_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=73)*

&lt;EMPTY&gt;

### Gpio_SetBufferMode_Response  {#Gpio_SetBufferMode_Response data-text="Gpio_SetBufferMode_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=84)*

&lt;EMPTY&gt;

### Gpio_SetDriveStrength_Response  {#Gpio_SetDriveStrength_Response data-text="Gpio_SetDriveStrength_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=96)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Gpio_SetDriveStrength_Response.actual_ds_ua">
            <td><code>actual_ds_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_Write_Response  {#Gpio_Write_Response data-text="Gpio_Write_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=89)*

&lt;EMPTY&gt;


## **ENUMS**

### BufferMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BufferMode data-text="BufferMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=26)*
<p>Whether to drive the GPIO to a high or low voltage, or disable the output buffer.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="BufferMode.INPUT">
<td><h3 id="BufferMode.INPUT" class="add-link hide-from-toc">INPUT</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="BufferMode.OUTPUT_LOW">
<td><h3 id="BufferMode.OUTPUT_LOW" class="add-link hide-from-toc">OUTPUT_LOW</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="BufferMode.OUTPUT_HIGH">
<td><h3 id="BufferMode.OUTPUT_HIGH" class="add-link hide-from-toc">OUTPUT_HIGH</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### GpioFlags [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GpioFlags data-text="GpioFlags"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=13)*
<p>Flags for <code>ConfigIn</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GpioFlags.PULL_DOWN">
<td><h3 id="GpioFlags.PULL_DOWN" class="add-link hide-from-toc">PULL_DOWN</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="GpioFlags.PULL_UP">
<td><h3 id="GpioFlags.PULL_UP" class="add-link hide-from-toc">PULL_UP</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="GpioFlags.NO_PULL">
<td><h3 id="GpioFlags.NO_PULL" class="add-link hide-from-toc">NO_PULL</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### GpioPolarity [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#GpioPolarity data-text="GpioPolarity"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=20)*
<p>Values for <code>SetPolarity</code>.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="GpioPolarity.LOW">
<td><h3 id="GpioPolarity.LOW" class="add-link hide-from-toc">LOW</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="GpioPolarity.HIGH">
<td><h3 id="GpioPolarity.HIGH" class="add-link hide-from-toc">HIGH</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### InterruptMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#InterruptMode data-text="InterruptMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=34)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="InterruptMode.EDGE_LOW">
<td><h3 id="InterruptMode.EDGE_LOW" class="add-link hide-from-toc">EDGE_LOW</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="InterruptMode.EDGE_HIGH">
<td><h3 id="InterruptMode.EDGE_HIGH" class="add-link hide-from-toc">EDGE_HIGH</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="InterruptMode.EDGE_BOTH">
<td><h3 id="InterruptMode.EDGE_BOTH" class="add-link hide-from-toc">EDGE_BOTH</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
        <tr id="InterruptMode.LEVEL_LOW">
<td><h3 id="InterruptMode.LEVEL_LOW" class="add-link hide-from-toc">LEVEL_LOW</h3></td>
            <td><code>3</code></td>
            <td></td>
        </tr>
        <tr id="InterruptMode.LEVEL_HIGH">
<td><h3 id="InterruptMode.LEVEL_HIGH" class="add-link hide-from-toc">LEVEL_HIGH</h3></td>
            <td><code>4</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### InterruptConfiguration  {#InterruptConfiguration data-text="InterruptConfiguration"}


*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=42)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InterruptConfiguration.mode">
<td><h3 id="InterruptConfiguration.mode" class="add-link hide-from-toc">1</h3></td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#InterruptMode'>InterruptMode</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### Gpio_ConfigIn_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_ConfigIn_Result data-text="Gpio_ConfigIn_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=62)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_ConfigIn_Result.response">
<td><h3 id="Gpio_ConfigIn_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigIn_Response'>Gpio_ConfigIn_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_ConfigIn_Result.err">
<td><h3 id="Gpio_ConfigIn_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_ConfigOut_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_ConfigOut_Result data-text="Gpio_ConfigOut_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=67)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_ConfigOut_Result.response">
<td><h3 id="Gpio_ConfigOut_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigOut_Response'>Gpio_ConfigOut_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_ConfigOut_Result.err">
<td><h3 id="Gpio_ConfigOut_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_ConfigureInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_ConfigureInterrupt_Result data-text="Gpio_ConfigureInterrupt_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=136)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_ConfigureInterrupt_Result.response">
<td><h3 id="Gpio_ConfigureInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_ConfigureInterrupt_Response'>Gpio_ConfigureInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_ConfigureInterrupt_Result.err">
<td><h3 id="Gpio_ConfigureInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_GetDriveStrength_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_GetDriveStrength_Result data-text="Gpio_GetDriveStrength_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=101)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_GetDriveStrength_Result.response">
<td><h3 id="Gpio_GetDriveStrength_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetDriveStrength_Response'>Gpio_GetDriveStrength_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_GetDriveStrength_Result.err">
<td><h3 id="Gpio_GetDriveStrength_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_GetInterrupt2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Gpio_GetInterrupt2_Result data-text="Gpio_GetInterrupt2_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=115)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_GetInterrupt2_Result.response">
<td><h3 id="Gpio_GetInterrupt2_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetInterrupt2_Response'>Gpio_GetInterrupt2_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_GetInterrupt2_Result.err">
<td><h3 id="Gpio_GetInterrupt2_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_GetInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Gpio_GetInterrupt_Result data-text="Gpio_GetInterrupt_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=124)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_GetInterrupt_Result.response">
<td><h3 id="Gpio_GetInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetInterrupt_Response'>Gpio_GetInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_GetInterrupt_Result.err">
<td><h3 id="Gpio_GetInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_GetName_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_GetName_Result data-text="Gpio_GetName_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=55)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_GetName_Result.response">
<td><h3 id="Gpio_GetName_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetName_Response'>Gpio_GetName_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_GetName_Result.err">
<td><h3 id="Gpio_GetName_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_GetPin_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_GetPin_Result data-text="Gpio_GetPin_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=50)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_GetPin_Result.response">
<td><h3 id="Gpio_GetPin_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_GetPin_Response'>Gpio_GetPin_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_GetPin_Result.err">
<td><h3 id="Gpio_GetPin_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_Read_Result data-text="Gpio_Read_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=77)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_Read_Result.response">
<td><h3 id="Gpio_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_Read_Response'>Gpio_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_Read_Result.err">
<td><h3 id="Gpio_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_ReleaseInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_ReleaseInterrupt_Result data-text="Gpio_ReleaseInterrupt_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=145)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_ReleaseInterrupt_Result.response">
<td><h3 id="Gpio_ReleaseInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_ReleaseInterrupt_Response'>Gpio_ReleaseInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_ReleaseInterrupt_Result.err">
<td><h3 id="Gpio_ReleaseInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_SetAltFunction_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_SetAltFunction_Result data-text="Gpio_SetAltFunction_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=73)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_SetAltFunction_Result.response">
<td><h3 id="Gpio_SetAltFunction_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetAltFunction_Response'>Gpio_SetAltFunction_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_SetAltFunction_Result.err">
<td><h3 id="Gpio_SetAltFunction_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_SetBufferMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_SetBufferMode_Result data-text="Gpio_SetBufferMode_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=84)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_SetBufferMode_Result.response">
<td><h3 id="Gpio_SetBufferMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetBufferMode_Response'>Gpio_SetBufferMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_SetBufferMode_Result.err">
<td><h3 id="Gpio_SetBufferMode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_SetDriveStrength_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_SetDriveStrength_Result data-text="Gpio_SetDriveStrength_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=96)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_SetDriveStrength_Result.response">
<td><h3 id="Gpio_SetDriveStrength_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_SetDriveStrength_Response'>Gpio_SetDriveStrength_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_SetDriveStrength_Result.err">
<td><h3 id="Gpio_SetDriveStrength_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Gpio_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_Write_Result data-text="Gpio_Write_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=89)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Gpio_Write_Result.response">
<td><h3 id="Gpio_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Gpio_Write_Response'>Gpio_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Gpio_Write_Result.err">
<td><h3 id="Gpio_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **BITS**

### InterruptOptions [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#InterruptOptions data-text="InterruptOptions"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=32)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_GPIO_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=10">MAX_GPIO_NAME_LEN</a></td>
                <td>
                    <code>256</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Maximum length of the GPIO name.</p>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=158)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=159">device</a></td>
            <td>
                <code>fuchsia.hardware.gpio/Gpio</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
