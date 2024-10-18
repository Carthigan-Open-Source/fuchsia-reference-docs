<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.gpio

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Gpio {#Gpio}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=32)*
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

### GetInterrupt2 {#Gpio.GetInterrupt2}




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

### Gpio_ConfigureInterrupt_Response  {#Gpio_ConfigureInterrupt_Response data-text="Gpio_ConfigureInterrupt_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=77)*

&lt;EMPTY&gt;

### Gpio_GetInterrupt2_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Gpio_GetInterrupt2_Response data-text="Gpio_GetInterrupt2_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=65)*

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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=58)*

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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=35)*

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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=86)*

&lt;EMPTY&gt;

### Gpio_SetBufferMode_Response  {#Gpio_SetBufferMode_Response data-text="Gpio_SetBufferMode_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=42)*

&lt;EMPTY&gt;

### Gpio_Write_Response  {#Gpio_Write_Response data-text="Gpio_Write_Response"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=47)*

&lt;EMPTY&gt;


## **ENUMS**

### BufferMode [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#BufferMode data-text="BufferMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=10)*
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

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=18)*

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


*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=26)*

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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=77)*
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

### Gpio_GetInterrupt2_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#Gpio_GetInterrupt2_Result data-text="Gpio_GetInterrupt2_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=65)*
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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=58)*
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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=35)*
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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=86)*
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
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=42)*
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

### Gpio_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Gpio_Write_Result data-text="Gpio_Write_Result"}
*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=47)*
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

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=16)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
</table>



## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.gpio/gpio.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=89)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpio/gpio.fidl;l=90">device</a></td>
            <td>
                <code>fuchsia.hardware.gpio/Gpio</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
