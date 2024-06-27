<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.gpioimpl

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## GpioImpl {#GpioImpl}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=23)*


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
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.gpio/'>fuchsia.hardware.gpio</a>/<a class='link' href='../fuchsia.hardware.gpio/#GpioFlags'>GpioFlags</a></code>
            </td>
        </tr>
</table>


#### Response {#GpioImpl.ConfigIn_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_ConfigIn_Result'>GpioImpl_ConfigIn_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
        <tr>
            <td><code>initial_value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#GpioImpl.ConfigOut_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_ConfigOut_Result'>GpioImpl_ConfigOut_Result</a></code>
            </td>
        </tr>
</table>

### GetControllerId {#GpioImpl.GetControllerId}

<p>Returns a number that uniquely identifies this GPIO controller device. The GPIO core driver
will use this to create bind properties for pin devices so that controllers can have
overlapping pin numbers. Thus, every (controller, pin) combination will identify at most one
pin device.</p>
<p>On platforms that will only ever have one GPIO controller device, or that will not have
overlapping pin numbers across devices, this method can just return some hardcoded value.
Otherwise, a value such as the controller's devicetree phandle could be returned.</p>



#### Request {#GpioImpl.GetControllerId_Request}

&lt;EMPTY&gt;


#### Response {#GpioImpl.GetControllerId_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>controller_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>

### GetDriveStrength {#GpioImpl.GetDriveStrength}

<p>Gets the configured drive strength of the GPIO in microamps (ua).</p>



#### Request {#GpioImpl.GetDriveStrength_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#GpioImpl.GetDriveStrength_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_GetDriveStrength_Result'>GpioImpl_GetDriveStrength_Result</a></code>
            </td>
        </tr>
</table>

### GetInitSteps {#GpioImpl.GetInitSteps}

<p>Returns a vector of initialization steps to be performed by the GPIO core driver in its
start hook. Steps are processed sequentially in the order that they appear in the vector. If
no steps are provided, the core driver does not add an init device.</p>



#### Request {#GpioImpl.GetInitSteps_Request}

&lt;EMPTY&gt;


#### Response {#GpioImpl.GetInitSteps_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>steps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InitStep'>InitStep</a>&gt;</code>
            </td>
        </tr>
</table>

### GetInterrupt {#GpioImpl.GetInterrupt}

<p>Gets an interrupt object pertaining to a particular GPIO pin. <code>flags</code>
is passed as the <code>options</code> parameter when
<a href="https://fuchsia.dev/fuchsia-src/reference/syscalls/interrupt_create">creating the interrupt</a>.</p>



#### Request {#GpioImpl.GetInterrupt_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>flags</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#GpioImpl.GetInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_GetInterrupt_Result'>GpioImpl_GetInterrupt_Result</a></code>
            </td>
        </tr>
</table>

### GetPins {#GpioImpl.GetPins}

<p>Returns a vector of pins on this controller to be exposed by the GPIO core driver.</p>



#### Request {#GpioImpl.GetPins_Request}

&lt;EMPTY&gt;


#### Response {#GpioImpl.GetPins_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>pins</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Pin'>Pin</a>&gt;</code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#GpioImpl.Read_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_Read_Result'>GpioImpl_Read_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
</table>


#### Response {#GpioImpl.ReleaseInterrupt_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_ReleaseInterrupt_Result'>GpioImpl_ReleaseInterrupt_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
        <tr>
            <td><code>function</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#GpioImpl.SetAltFunction_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_SetAltFunction_Result'>GpioImpl_SetAltFunction_Result</a></code>
            </td>
        </tr>
</table>

### SetDriveStrength {#GpioImpl.SetDriveStrength}

<p>Sets the drive strength of the GPIO.
actual_ds_ua is always &gt;= ds_ua. If ds_ua is larger than max value, the drive strength will be set to the max value.
Return error if unable to set drive strength. actual_ds_ua is not set in this case.</p>



#### Request {#GpioImpl.SetDriveStrength_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>ds_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr>
</table>


#### Response {#GpioImpl.SetDriveStrength_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_SetDriveStrength_Result'>GpioImpl_SetDriveStrength_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
        <tr>
            <td><code>polarity</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.gpio/'>fuchsia.hardware.gpio</a>/<a class='link' href='../fuchsia.hardware.gpio/#GpioPolarity'>GpioPolarity</a></code>
            </td>
        </tr>
</table>


#### Response {#GpioImpl.SetPolarity_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_SetPolarity_Result'>GpioImpl_SetPolarity_Result</a></code>
            </td>
        </tr>
</table>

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
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
        </tr>
</table>


#### Response {#GpioImpl.Write_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_Write_Result'>GpioImpl_Write_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ControllerMetadata  {#ControllerMetadata data-text="ControllerMetadata"}
*Defined in [fuchsia.hardware.gpioimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/metadata.fidl;l=43)*
<p>Information passed to the GPIO core driver through GpioImpl protocol methods.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ControllerMetadata.id">
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>ID for the controller which is unique among all gpio controllers.
Passed through GetControllerId to the core driver.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### GpioImpl_ConfigIn_Response  {#GpioImpl_ConfigIn_Response data-text="GpioImpl_ConfigIn_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=28)*

&lt;EMPTY&gt;

### GpioImpl_ConfigOut_Response  {#GpioImpl_ConfigOut_Response data-text="GpioImpl_ConfigOut_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=34)*

&lt;EMPTY&gt;

### GpioImpl_GetDriveStrength_Response  {#GpioImpl_GetDriveStrength_Response data-text="GpioImpl_GetDriveStrength_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=75)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="GpioImpl_GetDriveStrength_Response.result_ua">
            <td><code>result_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### GpioImpl_GetInterrupt_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#GpioImpl_GetInterrupt_Response data-text="GpioImpl_GetInterrupt_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=85)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="GpioImpl_GetInterrupt_Response.irq">
            <td><code>irq</code></td>
            <td>
                <code>handle&lt;interrupt&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### GpioImpl_Read_Response  {#GpioImpl_Read_Response data-text="GpioImpl_Read_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=46)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="GpioImpl_Read_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### GpioImpl_ReleaseInterrupt_Response  {#GpioImpl_ReleaseInterrupt_Response data-text="GpioImpl_ReleaseInterrupt_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=92)*

&lt;EMPTY&gt;

### GpioImpl_SetAltFunction_Response  {#GpioImpl_SetAltFunction_Response data-text="GpioImpl_SetAltFunction_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=41)*

&lt;EMPTY&gt;

### GpioImpl_SetDriveStrength_Response  {#GpioImpl_SetDriveStrength_Response data-text="GpioImpl_SetDriveStrength_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=68)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="GpioImpl_SetDriveStrength_Response.actual_ds_ua">
            <td><code>actual_ds_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### GpioImpl_SetPolarity_Response  {#GpioImpl_SetPolarity_Response data-text="GpioImpl_SetPolarity_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=60)*

&lt;EMPTY&gt;

### GpioImpl_Write_Response  {#GpioImpl_Write_Response data-text="GpioImpl_Write_Response"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=54)*

&lt;EMPTY&gt;

### InitMetadata  {#InitMetadata data-text="InitMetadata"}
*Defined in [fuchsia.hardware.gpioimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/metadata.fidl;l=38)*
<p>Passed to the GPIO core driver in metadata as DEVICE_METADATA_GPIO_INIT. Steps are processed
sequentially in the order that they appear in the vector. Processing occurs once during the GPIO
core driver's bind hook.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="InitMetadata.steps">
            <td><code>steps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InitStep'>InitStep</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Pin  {#Pin data-text="Pin"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=13)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Pin.pin">
            <td><code>pin</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>An identifying number for this pin, set by the GPIO core driver as the fuchsia.BIND_GPIO_PIN
bind property. Must be unique for this GPIO controller.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="Pin.name">
            <td><code>name</code></td>
            <td>
                <code>string[64]?</code>
            </td>
            <td><p>A human-readable, informational name for this pin. Optional, but helpful for manual testing
purposes.</p>
</td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### InitStep  {#InitStep data-text="InitStep"}


*Defined in [fuchsia.hardware.gpioimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/metadata.fidl;l=26)*
<p>A single init step to be performed by the GPIO core driver.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="InitStep.index">
<td><h3 id="InitStep.index" class="add-link hide-from-toc">1</h3></td>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The platform-specific GPIO index that this step operates on.
This must be unset if <code>InitCall</code> is <code>delay</code> and must be set otherwise.</p>
</td>
        </tr>
        <tr id="InitStep.call">
<td><h3 id="InitStep.call" class="add-link hide-from-toc">2</h3></td>
            <td><code>call</code></td>
            <td>
                <code><a class='link' href='#InitCall'>InitCall</a></code>
            </td>
            <td><p>A call to make on this GPIO. This must be set.</p>
</td>
        </tr>
</table>


## **UNIONS**

### GpioImpl_ConfigIn_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioImpl_ConfigIn_Result data-text="GpioImpl_ConfigIn_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=28)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_ConfigIn_Result.response">
<td><h3 id="GpioImpl_ConfigIn_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_ConfigIn_Response'>GpioImpl_ConfigIn_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_ConfigIn_Result.err">
<td><h3 id="GpioImpl_ConfigIn_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioImpl_ConfigOut_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioImpl_ConfigOut_Result data-text="GpioImpl_ConfigOut_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=34)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_ConfigOut_Result.response">
<td><h3 id="GpioImpl_ConfigOut_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_ConfigOut_Response'>GpioImpl_ConfigOut_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_ConfigOut_Result.err">
<td><h3 id="GpioImpl_ConfigOut_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioImpl_GetDriveStrength_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioImpl_GetDriveStrength_Result data-text="GpioImpl_GetDriveStrength_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=75)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_GetDriveStrength_Result.response">
<td><h3 id="GpioImpl_GetDriveStrength_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_GetDriveStrength_Response'>GpioImpl_GetDriveStrength_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_GetDriveStrength_Result.err">
<td><h3 id="GpioImpl_GetDriveStrength_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioImpl_GetInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#GpioImpl_GetInterrupt_Result data-text="GpioImpl_GetInterrupt_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=85)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_GetInterrupt_Result.response">
<td><h3 id="GpioImpl_GetInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_GetInterrupt_Response'>GpioImpl_GetInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_GetInterrupt_Result.err">
<td><h3 id="GpioImpl_GetInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioImpl_Read_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioImpl_Read_Result data-text="GpioImpl_Read_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=46)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_Read_Result.response">
<td><h3 id="GpioImpl_Read_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_Read_Response'>GpioImpl_Read_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_Read_Result.err">
<td><h3 id="GpioImpl_Read_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioImpl_ReleaseInterrupt_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioImpl_ReleaseInterrupt_Result data-text="GpioImpl_ReleaseInterrupt_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=92)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_ReleaseInterrupt_Result.response">
<td><h3 id="GpioImpl_ReleaseInterrupt_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_ReleaseInterrupt_Response'>GpioImpl_ReleaseInterrupt_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_ReleaseInterrupt_Result.err">
<td><h3 id="GpioImpl_ReleaseInterrupt_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioImpl_SetAltFunction_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioImpl_SetAltFunction_Result data-text="GpioImpl_SetAltFunction_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=41)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_SetAltFunction_Result.response">
<td><h3 id="GpioImpl_SetAltFunction_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_SetAltFunction_Response'>GpioImpl_SetAltFunction_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_SetAltFunction_Result.err">
<td><h3 id="GpioImpl_SetAltFunction_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioImpl_SetDriveStrength_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioImpl_SetDriveStrength_Result data-text="GpioImpl_SetDriveStrength_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=68)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_SetDriveStrength_Result.response">
<td><h3 id="GpioImpl_SetDriveStrength_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_SetDriveStrength_Response'>GpioImpl_SetDriveStrength_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_SetDriveStrength_Result.err">
<td><h3 id="GpioImpl_SetDriveStrength_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioImpl_SetPolarity_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioImpl_SetPolarity_Result data-text="GpioImpl_SetPolarity_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=60)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_SetPolarity_Result.response">
<td><h3 id="GpioImpl_SetPolarity_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_SetPolarity_Response'>GpioImpl_SetPolarity_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_SetPolarity_Result.err">
<td><h3 id="GpioImpl_SetPolarity_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### GpioImpl_Write_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#GpioImpl_Write_Result data-text="GpioImpl_Write_Result"}
*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="GpioImpl_Write_Result.response">
<td><h3 id="GpioImpl_Write_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#GpioImpl_Write_Response'>GpioImpl_Write_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="GpioImpl_Write_Result.err">
<td><h3 id="GpioImpl_Write_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### InitCall [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#InitCall data-text="InitCall"}
*Defined in [fuchsia.hardware.gpioimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/metadata.fidl;l=11)*
<p>A fuchsia.hardware.gpio.Gpio call to make as part of an <code>InitStep</code>.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="InitCall.input_flags">
<td><h3 id="InitCall.input_flags" class="add-link hide-from-toc">1</h3></td>
            <td><code>input_flags</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.gpio/'>fuchsia.hardware.gpio</a>/<a class='link' href='../fuchsia.hardware.gpio/#GpioFlags'>GpioFlags</a></code>
            </td>
            <td><p>If set, the GPIO core driver will call <code>ConfigIn</code> with the given flags.</p>
</td>
        </tr>
        <tr id="InitCall.output_value">
<td><h3 id="InitCall.output_value" class="add-link hide-from-toc">2</h3></td>
            <td><code>output_value</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>If set, the GPIO core driver will call <code>ConfigOut</code> with the given output value.</p>
</td>
        </tr>
        <tr id="InitCall.alt_function">
<td><h3 id="InitCall.alt_function" class="add-link hide-from-toc">3</h3></td>
            <td><code>alt_function</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If set, the GPIO core driver will call <code>SetAltFunction</code> with the given alt function value
(specific to the GPIO implementation driver).</p>
</td>
        </tr>
        <tr id="InitCall.drive_strength_ua">
<td><h3 id="InitCall.drive_strength_ua" class="add-link hide-from-toc">4</h3></td>
            <td><code>drive_strength_ua</code></td>
            <td>
                <code>uint64</code>
            </td>
            <td><p>If set, the GPIO core driver will call <code>SetDriveStrength</code> with the given value in microamps.</p>
</td>
        </tr>
        <tr id="InitCall.delay">
<td><h3 id="InitCall.delay" class="add-link hide-from-toc">5</h3></td>
            <td><code>delay</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Duration'>Duration</a></code>
            </td>
            <td><p>If set, the GPIO core driver will delay for this long before processing the next step.</p>
</td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_GPIO_NAME_LEN">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=11">MAX_GPIO_NAME_LEN</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.gpioimpl/gpio-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=119)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.gpioimpl/gpio-impl.fidl;l=120">device</a></td>
            <td>
                <code>fuchsia.hardware.gpioimpl/GpioImpl</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
