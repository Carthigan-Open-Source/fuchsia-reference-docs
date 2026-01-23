<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.trippoint

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Debug {#Debug}
*Defined in [fuchsia.hardware.trippoint/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/debug.fidl;l=10)*
<p>Debug protocol to fake tripping trip points.</p>


### Trip {#Debug.Trip}

<p>Trips the trip point with index if it exists. If not, returns ZX_ERR_NOT_FOUND. Note that
for OneShot trip points, if it is tripped, it gets cleared. Tripping manually with this
method will have the same effect.</p>



#### Request {#Debug.Trip_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Debug.Trip_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Debug_Trip_Result'>Debug_Trip_Result</a></code>
            </td>
        </tr>
</table>

## TripPoint {#TripPoint}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=79)*
<p>The server should enforce that only one client may be connected and
configuring trip points at any given time.
If a second client attempts to configure trip points while a client is
already connected, the server should return ZX_ERR_ALREADY_BOUND to indicate
that it is busy.</p>


### GetTripPointDescriptors {#TripPoint.GetTripPointDescriptors}

<p>Returns N descriptors. Each descriptor describes one trip point
supported by the hardware.</p>



#### Request {#TripPoint.GetTripPointDescriptors_Request}

&lt;EMPTY&gt;


#### Response {#TripPoint.GetTripPointDescriptors_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#TripPoint_GetTripPointDescriptors_Result'>TripPoint_GetTripPointDescriptors_Result</a></code>
            </td>
        </tr>
</table>

### SetTripPoints {#TripPoint.SetTripPoints}

<p>Configure 0 or more hardware trip points.</p>



#### Request {#TripPoint.SetTripPoints_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TripPointDescriptor'>TripPointDescriptor</a>&gt;</code>
            </td>
        </tr>
</table>


#### Response {#TripPoint.SetTripPoints_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#TripPoint_SetTripPoints_Result'>TripPoint_SetTripPoints_Result</a></code>
            </td>
        </tr>
</table>

### WaitForAnyTripPoint {#TripPoint.WaitForAnyTripPoint}

<p>Hanging get API that returns when any configured trip point has been
crossed.
Returns ZX_ERR_BAD_STATE if no trip points have been configured or if
all configured trip points are cleared by a call to SetTripPoints.</p>



#### Request {#TripPoint.WaitForAnyTripPoint_Request}

&lt;EMPTY&gt;


#### Response {#TripPoint.WaitForAnyTripPoint_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#TripPoint_WaitForAnyTripPoint_Result'>TripPoint_WaitForAnyTripPoint_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ClearedTripPoint  {#ClearedTripPoint data-text="ClearedTripPoint"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=45)*

&lt;EMPTY&gt;

### Debug_Trip_Response  {#Debug_Trip_Response data-text="Debug_Trip_Response"}
*Defined in [fuchsia.hardware.trippoint/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/debug.fidl;l=16)*

&lt;EMPTY&gt;

### OneshotTempAboveTripPoint  {#OneshotTempAboveTripPoint data-text="OneshotTempAboveTripPoint"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=48)*
<p>See the comment in TripPointType for more information.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="OneshotTempAboveTripPoint.critical_temperature_celsius">
            <td><code>critical_temperature_celsius</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The temperature at which the trip point activates.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### OneshotTempBelowTripPoint  {#OneshotTempBelowTripPoint data-text="OneshotTempBelowTripPoint"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=53)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="OneshotTempBelowTripPoint.critical_temperature_celsius">
            <td><code>critical_temperature_celsius</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The temperature at which the trip point activates.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TripDeviceMetadata  {#TripDeviceMetadata data-text="TripDeviceMetadata"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=10)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TripDeviceMetadata.critical_temp_celsius">
            <td><code>critical_temp_celsius</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Critical temperature in degrees Celsius.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TripPointDescriptor  {#TripPointDescriptor data-text="TripPointDescriptor"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=59)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TripPointDescriptor.type">
            <td><code>type</code></td>
            <td>
                <code><a class='link' href='#TripPointType'>TripPointType</a></code>
            </td>
            <td><p>The type of this trip point as defined by the hardware.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TripPointDescriptor.index">
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The index of the trip point being configured. Trip points are always
numbered 0 to N-1 where N is the number of available hardware trip
points.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TripPointDescriptor.configuration">
            <td><code>configuration</code></td>
            <td>
                <code><a class='link' href='#TripPointValue'>TripPointValue</a></code>
            </td>
            <td><p>If unset the type of this configuration will be <code>cleared_trip_point</code>
otherwise it will be a TripPointValue that corresponds to the type
defined by <code>type</code>.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TripPointResult  {#TripPointResult data-text="TripPointResult"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=34)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TripPointResult.measured_temperature_celsius">
            <td><code>measured_temperature_celsius</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>The temperature measured by the sensor. NaN if a measurement was not
performed.</p>
</td>
            <td>No default</td>
        </tr>
        <tr id="TripPointResult.index">
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The index of the trip point that was configured.</p>
</td>
            <td>No default</td>
        </tr>
</table>

### TripPoint_GetTripPointDescriptors_Response  {#TripPoint_GetTripPointDescriptors_Response data-text="TripPoint_GetTripPointDescriptors_Response"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=82)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TripPoint_GetTripPointDescriptors_Response.descriptors">
            <td><code>descriptors</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#TripPointDescriptor'>TripPointDescriptor</a>&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### TripPoint_SetTripPoints_Response  {#TripPoint_SetTripPoints_Response data-text="TripPoint_SetTripPoints_Response"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=100)*

&lt;EMPTY&gt;

### TripPoint_WaitForAnyTripPoint_Response  {#TripPoint_WaitForAnyTripPoint_Response data-text="TripPoint_WaitForAnyTripPoint_Response"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=106)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="TripPoint_WaitForAnyTripPoint_Response.result">
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#TripPointResult'>TripPointResult</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### TripPointType [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#TripPointType data-text="TripPointType"}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=16)*
<p>Denotes the type of a particular trip point.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="TripPointType.ONESHOT_TEMP_ABOVE">
<td><h3 id="TripPointType.ONESHOT_TEMP_ABOVE" class="add-link hide-from-toc">ONESHOT_TEMP_ABOVE</h3></td>
            <td><code>1</code></td>
            <td><p>This type of trip point is denoted by a critical temperature at which
the trip point triggers and a direction. Once the trip point fires it is
no longer configured and must be rearmed before it can fire again.</p>
</td>
        </tr>
        <tr id="TripPointType.ONESHOT_TEMP_BELOW">
<td><h3 id="TripPointType.ONESHOT_TEMP_BELOW" class="add-link hide-from-toc">ONESHOT_TEMP_BELOW</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>



## **UNIONS**

### Debug_Trip_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Debug_Trip_Result data-text="Debug_Trip_Result"}
*Defined in [fuchsia.hardware.trippoint/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/debug.fidl;l=16)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Debug_Trip_Result.response">
<td><h3 id="Debug_Trip_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Debug_Trip_Response'>Debug_Trip_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_Trip_Result.err">
<td><h3 id="Debug_Trip_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Debug_Trip_Result.framework_err">
<td><h3 id="Debug_Trip_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### TripPointValue [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TripPointValue data-text="TripPointValue"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=25)*
<p>A union that defines all the possible types of trip points.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TripPointValue.cleared_trip_point">
<td><h3 id="TripPointValue.cleared_trip_point" class="add-link hide-from-toc">1</h3></td>
            <td><code>cleared_trip_point</code></td>
            <td>
                <code><a class='link' href='#ClearedTripPoint'>ClearedTripPoint</a></code>
            </td>
            <td><p>This is a special reserved type of trip point that can be used by
clients to clear previously configured trip point.</p>
</td>
        </tr>
        <tr id="TripPointValue.oneshot_temp_above_trip_point">
<td><h3 id="TripPointValue.oneshot_temp_above_trip_point" class="add-link hide-from-toc">2</h3></td>
            <td><code>oneshot_temp_above_trip_point</code></td>
            <td>
                <code><a class='link' href='#OneshotTempAboveTripPoint'>OneshotTempAboveTripPoint</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TripPointValue.oneshot_temp_below_trip_point">
<td><h3 id="TripPointValue.oneshot_temp_below_trip_point" class="add-link hide-from-toc">3</h3></td>
            <td><code>oneshot_temp_below_trip_point</code></td>
            <td>
                <code><a class='link' href='#OneshotTempBelowTripPoint'>OneshotTempBelowTripPoint</a></code>
            </td>
            <td></td>
        </tr>
</table>

### TripPoint_GetTripPointDescriptors_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TripPoint_GetTripPointDescriptors_Result data-text="TripPoint_GetTripPointDescriptors_Result"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=82)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TripPoint_GetTripPointDescriptors_Result.response">
<td><h3 id="TripPoint_GetTripPointDescriptors_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TripPoint_GetTripPointDescriptors_Response'>TripPoint_GetTripPointDescriptors_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TripPoint_GetTripPointDescriptors_Result.err">
<td><h3 id="TripPoint_GetTripPointDescriptors_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TripPoint_GetTripPointDescriptors_Result.framework_err">
<td><h3 id="TripPoint_GetTripPointDescriptors_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### TripPoint_SetTripPoints_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TripPoint_SetTripPoints_Result data-text="TripPoint_SetTripPoints_Result"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=100)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TripPoint_SetTripPoints_Result.response">
<td><h3 id="TripPoint_SetTripPoints_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TripPoint_SetTripPoints_Response'>TripPoint_SetTripPoints_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TripPoint_SetTripPoints_Result.err">
<td><h3 id="TripPoint_SetTripPoints_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TripPoint_SetTripPoints_Result.framework_err">
<td><h3 id="TripPoint_SetTripPoints_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>

### TripPoint_WaitForAnyTripPoint_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#TripPoint_WaitForAnyTripPoint_Result data-text="TripPoint_WaitForAnyTripPoint_Result"}
*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=106)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="TripPoint_WaitForAnyTripPoint_Result.response">
<td><h3 id="TripPoint_WaitForAnyTripPoint_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#TripPoint_WaitForAnyTripPoint_Response'>TripPoint_WaitForAnyTripPoint_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TripPoint_WaitForAnyTripPoint_Result.err">
<td><h3 id="TripPoint_WaitForAnyTripPoint_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="TripPoint_WaitForAnyTripPoint_Result.framework_err">
<td><h3 id="TripPoint_WaitForAnyTripPoint_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### TripPointDebugService {#TripPointDebugService data-text="TripPointDebugService"}

*Defined in [fuchsia.hardware.trippoint/debug.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/debug.fidl;l=19)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="debug">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/debug.fidl;l=20">debug</a></td>
            <td>
                <code>fuchsia.hardware.trippoint/Debug</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### TripPointService {#TripPointService data-text="TripPointService"}

*Defined in [fuchsia.hardware.trippoint/trippoint.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=111)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="trippoint">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.trippoint/trippoint.fidl;l=112">trippoint</a></td>
            <td>
                <code>fuchsia.hardware.trippoint/TripPoint</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
