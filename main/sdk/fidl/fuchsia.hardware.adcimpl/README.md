<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.adcimpl

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.adcimpl/adc-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/adc-impl.fidl;l=9)*


### GetResolution {#Device.GetResolution}

<p>Get adc resolution in number of bits.</p>



#### Request {#Device.GetResolution_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetResolution_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetResolution_Result'>Device_GetResolution_Result</a></code>
            </td>
        </tr>
</table>

### GetSample {#Device.GetSample}

<p>Get sample - raw count from adc - of the ADC channel indicated by
channel_id.</p>



#### Request {#Device.GetSample_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>channel_id</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetSample_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetSample_Result'>Device_GetSample_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Device_GetResolution_Response  {#Device_GetResolution_Response data-text="Device_GetResolution_Response"}
*Defined in [fuchsia.hardware.adcimpl/adc-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/adc-impl.fidl;l=11)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetResolution_Response.resolution">
            <td><code>resolution</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetSample_Response  {#Device_GetSample_Response data-text="Device_GetSample_Response"}
*Defined in [fuchsia.hardware.adcimpl/adc-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/adc-impl.fidl;l=19)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetSample_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>



## **TABLES**

### AdcChannel  {#AdcChannel data-text="AdcChannel"}


*Defined in [fuchsia.hardware.adcimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/metadata.fidl;l=13)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="AdcChannel.idx">
<td><h3 id="AdcChannel.idx" class="add-link hide-from-toc">1</h3></td>
            <td><code>idx</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Index of channel.</p>
</td>
        </tr>
        <tr id="AdcChannel.name">
<td><h3 id="AdcChannel.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string[64]</code>
            </td>
            <td><p>Channel name.</p>
</td>
        </tr>
</table>

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.hardware.adcimpl/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/metadata.fidl;l=21)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Metadata.channels">
<td><h3 id="Metadata.channels" class="add-link hide-from-toc">1</h3></td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#AdcChannel'>AdcChannel</a>&gt;</code>
            </td>
            <td><p>ADC Channels to expose.</p>
</td>
        </tr>
</table>


## **UNIONS**

### Device_GetResolution_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetResolution_Result data-text="Device_GetResolution_Result"}
*Defined in [fuchsia.hardware.adcimpl/adc-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/adc-impl.fidl;l=11)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetResolution_Result.response">
<td><h3 id="Device_GetResolution_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetResolution_Response'>Device_GetResolution_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetResolution_Result.err">
<td><h3 id="Device_GetResolution_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetSample_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetSample_Result data-text="Device_GetSample_Result"}
*Defined in [fuchsia.hardware.adcimpl/adc-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/adc-impl.fidl;l=19)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetSample_Result.response">
<td><h3 id="Device_GetSample_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetSample_Response'>Device_GetSample_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetSample_Result.err">
<td><h3 id="Device_GetSample_Result.err" class="add-link hide-from-toc">2</h3></td>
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
        <tr id="ADC_NAME_MAX_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/metadata.fidl;l=7">ADC_NAME_MAX_LENGTH</a></td>
                <td>
                    <code>64</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
        <tr id="METADATA_TYPE_NAME">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/metadata.fidl;l=27">METADATA_TYPE_NAME</a></td>
                    <td><code>fuchsia.hardware.adcimpl.Metadata</code></td>
                    <td><code>String</code></td>
            <td></td>
        </tr>
        <tr id="PDEV_METADATA_TYPE_IDENTIFIER">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/metadata.fidl;l=11">PDEV_METADATA_TYPE_IDENTIFIER</a></td>
                <td>
                    <code>4408385</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>Identifies the <a class='link' href='../fuchsia.hardware.adcimpl/'>fuchsia.hardware.adcimpl</a>/<a class='link' href='../fuchsia.hardware.adcimpl/#Metadata'>Metadata</a> instance provided by the adc platform
device.</p>
</td>
        </tr>
</table>

## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.adcimpl/adc-impl.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/adc-impl.fidl;l=24)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.adcimpl/adc-impl.fidl;l=25">device</a></td>
            <td>
                <code>fuchsia.hardware.adcimpl/Device</code>
            </td>
            <td>Driver</td>
        </tr>
</table>
