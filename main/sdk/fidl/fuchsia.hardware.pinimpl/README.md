<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.pinimpl

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 25</span></div>


## **PROTOCOLS**

## PinImpl {#PinImpl}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=23)*
<p>This protocol combines the functionality of fuchsia.hardware.gpio.Gpio and
fuchsia.hardware.pin.Pin, accepting a number indicating the pin to act on. See those protocol
definitions for details on specific methods.</p>
<p>A PinImpl server must support at least one client connection. The server should release all
interrupts returned by <code>GetInterrupt()</code> if the client that requested the interrupts disconnects.</p>
<p>Common error codes:</p>
<ul>
<li><code>ZX_ERR_NOT_FOUND</code>:     No pin exists with number <code>pin</code>.</li>
<li><code>ZX_ERR_NOT_SUPPORTED</code>: The requested operation is not supported by this controller.</li>
<li><code>ZX_ERR_WRONG_TYPE</code>:    If the pin does not support GPIO.</li>
</ul>


### Configure {#PinImpl.Configure}




#### Request {#PinImpl.Configure_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.pin/'>fuchsia.hardware.pin</a>/<a class='link' href='../fuchsia.hardware.pin/#Configuration'>Configuration</a></code>
            </td>
        </tr>
</table>


#### Response {#PinImpl.Configure_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PinImpl_Configure_Result'>PinImpl_Configure_Result</a></code>
            </td>
        </tr>
</table>

### ConfigureInterrupt {#PinImpl.ConfigureInterrupt}




#### Request {#PinImpl.ConfigureInterrupt_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.gpio/'>fuchsia.hardware.gpio</a>/<a class='link' href='../fuchsia.hardware.gpio/#InterruptConfiguration'>InterruptConfiguration</a></code>
            </td>
        </tr>
</table>


#### Response {#PinImpl.ConfigureInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PinImpl_ConfigureInterrupt_Result'>PinImpl_ConfigureInterrupt_Result</a></code>
            </td>
        </tr>
</table>

### GetInterrupt {#PinImpl.GetInterrupt}

<p>The PinImpl server should create a new interrupt object for each call to <code>GetInterrupt()</code>.
The interrupt corresponding to <code>pin</code> should be unmasked prior to being returned to the
caller.</p>



#### Request {#PinImpl.GetInterrupt_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>options</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.gpio/'>fuchsia.hardware.gpio</a>/<a class='link' href='../fuchsia.hardware.gpio/#InterruptOptions'>InterruptOptions</a></code>
            </td>
        </tr>
</table>


#### Response {#PinImpl.GetInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PinImpl_GetInterrupt_Result'>PinImpl_GetInterrupt_Result</a></code>
            </td>
        </tr>
</table>

### Read {#PinImpl.Read}




#### Request {#PinImpl.Read_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#PinImpl.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PinImpl_Read_Result'>PinImpl_Read_Result</a></code>
            </td>
        </tr>
</table>

### ReleaseInterrupt {#PinImpl.ReleaseInterrupt}

<p>The PinImpl server should mask the interrupt corresponding to <code>pin</code>.</p>



#### Request {#PinImpl.ReleaseInterrupt_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#PinImpl.ReleaseInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PinImpl_ReleaseInterrupt_Result'>PinImpl_ReleaseInterrupt_Result</a></code>
            </td>
        </tr>
</table>

### SetBufferMode {#PinImpl.SetBufferMode}




#### Request {#PinImpl.SetBufferMode_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.gpio/'>fuchsia.hardware.gpio</a>/<a class='link' href='../fuchsia.hardware.gpio/#BufferMode'>BufferMode</a></code>
            </td>
        </tr>
</table>


#### Response {#PinImpl.SetBufferMode_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PinImpl_SetBufferMode_Result'>PinImpl_SetBufferMode_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Call  {#Call data-text="Call"}
*Defined in [fuchsia.hardware.pinimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=36)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Call.pin">
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The platform-specific pin number that this call operates on.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Call.call">
            <td><code>call</code></td>
            <td>
                <code><a class='link' href='#InitCall'>InitCall</a></code>
            </td>
            <td><p>The call to make and the arguments to pass to it.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### DevicePinStates  {#DevicePinStates data-text="DevicePinStates"}
*Defined in [fuchsia.hardware.pinimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=60)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="DevicePinStates.name">
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DevicePinStates.states">
            <td><code>states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PinState'>PinState</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="DevicePinStates.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PinConfiguration  {#PinConfiguration data-text="PinConfiguration"}
*Defined in [fuchsia.hardware.pinimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=48)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PinConfiguration.pin">
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PinConfiguration.call">
            <td><code>call</code></td>
            <td>
                <code><a class='link' href='#InitCall'>InitCall</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PinImpl_ConfigureInterrupt_Response  {#PinImpl_ConfigureInterrupt_Response data-text="PinImpl_ConfigureInterrupt_Response"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=38)*

&lt;EMPTY&gt;

### PinImpl_Configure_Response  {#PinImpl_Configure_Response data-text="PinImpl_Configure_Response"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=58)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PinImpl_Configure_Response.new_config">
            <td><code>new_config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.pin/'>fuchsia.hardware.pin</a>/<a class='link' href='../fuchsia.hardware.pin/#Configuration'>Configuration</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PinImpl_GetInterrupt_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PinImpl_GetInterrupt_Response data-text="PinImpl_GetInterrupt_Response"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=46)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PinImpl_GetInterrupt_Response.interrupt">
            <td><code>interrupt</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PinImpl_Read_Response  {#PinImpl_Read_Response data-text="PinImpl_Read_Response"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=26)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PinImpl_Read_Response.value">
            <td><code>value</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### PinImpl_ReleaseInterrupt_Response  {#PinImpl_ReleaseInterrupt_Response data-text="PinImpl_ReleaseInterrupt_Response"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=53)*

&lt;EMPTY&gt;

### PinImpl_SetBufferMode_Response  {#PinImpl_SetBufferMode_Response data-text="PinImpl_SetBufferMode_Response"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=33)*

&lt;EMPTY&gt;

### PinState  {#PinState data-text="PinState"}
*Defined in [fuchsia.hardware.pinimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=54)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PinState.name">
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="PinState.pins">
            <td><code>pins</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PinConfiguration'>PinConfiguration</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.hardware.pinimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=67)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata.init_steps">
<td><h3 id="Metadata.init_steps" class="add-link hide-from-toc">1</h3></td>
            <td><code>init_steps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InitStep'>InitStep</a>&gt;</code>
            </td>
            <td><p>Init steps are processed sequentially in the order that they appear in the vector.
Processing occurs once during the GPIO core driver's start hook.</p>
</td>
        </tr>
        <tr id="Metadata.controller_id">
<td><h3 id="Metadata.controller_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>controller_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="Metadata.pins">
<td><h3 id="Metadata.pins" class="add-link hide-from-toc">3</h3></td>
            <td><code>pins</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Pin'>Pin</a>&gt;</code>
            </td>
            <td></td>
        </tr>
        <tr id="Metadata.device_pin_states">
<td><h3 id="Metadata.device_pin_states" class="add-link hide-from-toc">4</h3></td>
            <td><code>device_pin_states</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#DevicePinStates'>DevicePinStates</a>&gt;</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### Pin  {#Pin data-text="Pin"}


*Defined in [fuchsia.hardware.pinimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=17)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Pin.pin">
<td><h3 id="Pin.pin" class="add-link hide-from-toc">1</h3></td>
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="Pin.name">
<td><h3 id="Pin.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td></td>
        </tr>
        <tr id="Pin.id">
<td><h3 id="Pin.id" class="add-link hide-from-toc">3</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>


## **UNIONS**

### InitCall [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InitCall data-text="InitCall"}
*Defined in [fuchsia.hardware.pinimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=25)*
<p>Arguments to a fuchsia.hardware.pinimpl.PinImpl call to make as part of an <code>InitStep</code>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InitCall.pin_config">
<td><h3 id="InitCall.pin_config" class="add-link hide-from-toc">1</h3></td>
            <td><code>pin_config</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.pin/'>fuchsia.hardware.pin</a>/<a class='link' href='../fuchsia.hardware.pin/#Configuration'>Configuration</a></code>
            </td>
            <td><p>If set, the GPIO core driver will call `Configure' with the given config.</p>
</td>
        </tr>
        <tr id="InitCall.buffer_mode">
<td><h3 id="InitCall.buffer_mode" class="add-link hide-from-toc">2</h3></td>
            <td><code>buffer_mode</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.gpio/'>fuchsia.hardware.gpio</a>/<a class='link' href='../fuchsia.hardware.gpio/#BufferMode'>BufferMode</a></code>
            </td>
            <td><p>If set, the GPIO core driver will call <code>SetBufferMode</code> with the given mode.</p>
</td>
        </tr>
</table>

### InitStep [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InitStep data-text="InitStep"}
*Defined in [fuchsia.hardware.pinimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=33)*
<p>A single init step to be performed by the GPIO core driver.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InitStep.call">
<td><h3 id="InitStep.call" class="add-link hide-from-toc">1</h3></td>
            <td><code>call</code></td>
            <td>
                <code><a class='link' href='#Call'>Call</a></code>
            </td>
            <td><p>If set, the GPIO core driver will make a call to the PinImpl driver with the given pin and
arguments.</p>
</td>
        </tr>
        <tr id="InitStep.delay">
<td><h3 id="InitStep.delay" class="add-link hide-from-toc">2</h3></td>
            <td><code>delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>If set, the GPIO core driver will delay for this long before processing the next step.</p>
</td>
        </tr>
</table>

### PinImpl_ConfigureInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PinImpl_ConfigureInterrupt_Result data-text="PinImpl_ConfigureInterrupt_Result"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=38)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PinImpl_ConfigureInterrupt_Result.response">
<td><h3 id="PinImpl_ConfigureInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PinImpl_ConfigureInterrupt_Response'>PinImpl_ConfigureInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PinImpl_ConfigureInterrupt_Result.err">
<td><h3 id="PinImpl_ConfigureInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PinImpl_Configure_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PinImpl_Configure_Result data-text="PinImpl_Configure_Result"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=58)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PinImpl_Configure_Result.response">
<td><h3 id="PinImpl_Configure_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PinImpl_Configure_Response'>PinImpl_Configure_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PinImpl_Configure_Result.err">
<td><h3 id="PinImpl_Configure_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PinImpl_GetInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PinImpl_GetInterrupt_Result data-text="PinImpl_GetInterrupt_Result"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=46)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PinImpl_GetInterrupt_Result.response">
<td><h3 id="PinImpl_GetInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PinImpl_GetInterrupt_Response'>PinImpl_GetInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PinImpl_GetInterrupt_Result.err">
<td><h3 id="PinImpl_GetInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PinImpl_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PinImpl_Read_Result data-text="PinImpl_Read_Result"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=26)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PinImpl_Read_Result.response">
<td><h3 id="PinImpl_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PinImpl_Read_Response'>PinImpl_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PinImpl_Read_Result.err">
<td><h3 id="PinImpl_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PinImpl_ReleaseInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PinImpl_ReleaseInterrupt_Result data-text="PinImpl_ReleaseInterrupt_Result"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=53)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PinImpl_ReleaseInterrupt_Result.response">
<td><h3 id="PinImpl_ReleaseInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PinImpl_ReleaseInterrupt_Response'>PinImpl_ReleaseInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PinImpl_ReleaseInterrupt_Result.err">
<td><h3 id="PinImpl_ReleaseInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### PinImpl_SetBufferMode_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#PinImpl_SetBufferMode_Result data-text="PinImpl_SetBufferMode_Result"}
*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=33)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PinImpl_SetBufferMode_Result.response">
<td><h3 id="PinImpl_SetBufferMode_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PinImpl_SetBufferMode_Response'>PinImpl_SetBufferMode_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PinImpl_SetBufferMode_Result.err">
<td><h3 id="PinImpl_SetBufferMode_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_DEVICE_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=15">MAX_DEVICE_NAME_LEN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="METADATA_TYPE_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/metadata.fidl;l=12">METADATA_TYPE_NAME</a></td>
                    <td><code>fuchsia.hardware.pinimpl.Metadata</code></td>
                    <td><code>String</code></td>
            <td><p><b>DEPRECATED </b>- Unused</p></td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.pinimpl/pin-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=63)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.pinimpl/pin-impl.fidl;l=64">device</a></td>
            <td>
                <code>fuchsia.hardware.pinimpl/PinImpl</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
