[TOC]

# fuchsia.hardware.adc


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.adc/adc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.adc/adc.fidl;l=8)*


### GetNormalizedSample {#fuchsia.hardware.adc/Device.GetNormalizedSample}

<p>Get sample normalized to [0.0-1.0]</p>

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
                <code><a class='link' href='#Device_GetNormalizedSample_Result'>Device_GetNormalizedSample_Result</a></code>
            </td>
        </tr></table>

### GetResolution {#fuchsia.hardware.adc/Device.GetResolution}

<p>Get adc resolution in number of bits</p>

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
                <code><a class='link' href='#Device_GetResolution_Result'>Device_GetResolution_Result</a></code>
            </td>
        </tr></table>

### GetSample {#fuchsia.hardware.adc/Device.GetSample}

<p>Get sample - raw count from adc</p>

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
                <code><a class='link' href='#Device_GetSample_Result'>Device_GetSample_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_GetNormalizedSample_Response {#Device_GetNormalizedSample_Response}
*Defined in [fuchsia.hardware.adc/adc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.adc/adc.fidl;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetNormalizedSample_Response.value">
            <td><code>value</code></td>
            <td>
                <code>float32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetResolution_Response {#Device_GetResolution_Response}
*Defined in [fuchsia.hardware.adc/adc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.adc/adc.fidl;l=10)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetResolution_Response.resolution">
            <td><code>resolution</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetSample_Response {#Device_GetSample_Response}
*Defined in [fuchsia.hardware.adc/adc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.adc/adc.fidl;l=13)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="Device_GetSample_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>







## **UNIONS**

### Device_GetNormalizedSample_Result {#Device_GetNormalizedSample_Result}
*Defined in [fuchsia.hardware.adc/adc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.adc/adc.fidl;l=16)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetNormalizedSample_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetNormalizedSample_Response'>Device_GetNormalizedSample_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_GetNormalizedSample_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_GetResolution_Result {#Device_GetResolution_Result}
*Defined in [fuchsia.hardware.adc/adc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.adc/adc.fidl;l=10)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetResolution_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetResolution_Response'>Device_GetResolution_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_GetResolution_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Device_GetSample_Result {#Device_GetSample_Result}
*Defined in [fuchsia.hardware.adc/adc.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.hardware.adc/adc.fidl;l=13)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_GetSample_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetSample_Response'>Device_GetSample_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_GetSample_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







