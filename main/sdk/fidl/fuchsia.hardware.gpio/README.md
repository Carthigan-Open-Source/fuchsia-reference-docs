<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.gpio

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>


## **PROTOCOLS**

## Gpio {#Gpio}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=45)*
<p>Common error codes:</p>
<ul>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The requested operation is not supported by this controller.</li>
</ul>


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

### GetInterrupt {#Gpio.GetInterrupt}

<p>Gets an interrupt object pertaining to a particular GPIO pin. Only one interrupt may
be outstanding per pin, and it must be released by calling <code>ReleaseInterrupt()</code> before the
next call to <code>GetInterrupt()</code> will succeed.</p>
<p>Some GPIO controllers have a single interrupt that is demultiplexed across all pins. In this
case, the server masks the interrupt corresponding to this pin before triggering
<code>interrupt</code>, then waits for the client to assert <code>SIGNAL_ACK_INTERRUPT</code> on <code>interrupt</code>
before unmasking. Once the client has asserted the signal, the server is responsible for
clearing it.</p>
<p>Returns <code>ZX_ERR_ALREADY_EXISTS</code> if <code>GetInterrupt()</code> has already been called without a
subsequent call to <code>ReleaseInterrupt()</code>, <code>ZX_ERR_INVALID_ARGS</code> if <code>options</code> is invalid, or
<code>ZX_ERR_ACCESS_DENIED</code> if another client has the interrupt.</p>



#### Request {#Gpio.GetInterrupt_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='#InterruptOptions'>InterruptOptions</a></code>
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


## **STRUCTS**

### Gpio_ConfigureInterrupt_Response  {#Gpio_ConfigureInterrupt_Response data-text="Gpio_ConfigureInterrupt_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=84)*

&lt;EMPTY&gt;

### Gpio_GetInterrupt_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Gpio_GetInterrupt_Response data-text="Gpio_GetInterrupt_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=72)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Gpio_GetInterrupt_Response.interrupt">
            <td><code>interrupt</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Gpio_Read_Response  {#Gpio_Read_Response data-text="Gpio_Read_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=48)*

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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=93)*

&lt;EMPTY&gt;

### Gpio_SetBufferMode_Response  {#Gpio_SetBufferMode_Response data-text="Gpio_SetBufferMode_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=55)*

&lt;EMPTY&gt;


## **ENUMS**

### BufferMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BufferMode data-text="BufferMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=13)*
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

### InterruptMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#InterruptMode data-text="InterruptMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=31)*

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


*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=39)*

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

### Gpio_ConfigureInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_ConfigureInterrupt_Result data-text="Gpio_ConfigureInterrupt_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=84)*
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

### Gpio_GetInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Gpio_GetInterrupt_Result data-text="Gpio_GetInterrupt_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=72)*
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

### Gpio_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_Read_Result data-text="Gpio_Read_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=48)*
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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=93)*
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

### Gpio_SetBufferMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_SetBufferMode_Result data-text="Gpio_SetBufferMode_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=55)*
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


## **BITS**

### InterruptOptions [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#InterruptOptions data-text="InterruptOptions"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=19)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="InterruptOptions.WAKEABLE">
<td><h3 id="InterruptOptions.WAKEABLE" class="add-link hide-from-toc">WAKEABLE</h3></td>
            <td>1</td>
            <td><p>The interrupt wakes up the system if the system is suspended.
Must not be set if system suspend / resume is disabled.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
        <tr id="InterruptOptions.TIMESTAMP_MONO">
<td><h3 id="InterruptOptions.TIMESTAMP_MONO" class="add-link hide-from-toc">TIMESTAMP_MONO</h3></td>
            <td>2</td>
            <td><p>The interrupt returns a monotonic timestamp from synchronous and
asynchronous waits. Otherwise, it returns a boot timestamp from waits.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: NEXT</span></div>
</td>
        </tr>
</table>


## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="SIGNAL_ACK_INTERRUPT">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=10">SIGNAL_ACK_INTERRUPT</a></td>
                <td>
                    <code>16777216</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 27</span></div>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=96)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=97">device</a></td>
            <td>
                <code>fuchsia.hardware.gpio/Gpio</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
