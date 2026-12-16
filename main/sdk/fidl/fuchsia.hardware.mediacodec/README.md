<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.mediacodec

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.mediacodec/mediacodec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mediacodec/mediacodec.fidl;l=11)*
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


### GetCodecFactory {#Device.GetCodecFactory}

<p>This request connects the caller with a fuchsia.mediacodec.CodecFactory.</p>



#### Request {#Device.GetCodecFactory_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>request</code></td>
            <td>
                <code>handle&lt;channel&gt;</code>
            </td>
        </tr>
</table>


### SetAuxServiceDirectory {#Device.SetAuxServiceDirectory}

<p>This request is deprecated, and should do nothing in DFv2 drivers. DFv2 drivers should just
drop <code>service_directory</code>, and not rely on the client ever sending <code>SetAuxServiceDirectory</code>.</p>
<p>For legacy reasons, if <code>SetAuxServiceDirectory</code> is sent by the client, the
<code>service_directory</code> has <code>fuchsia.metrics.MetricEventLoggerFactory</code>. However, DFv2 drivers
should instead use services obtained from their incoming service directory.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Deprecated: HEAD</span> <span class="fidl-attribute fidl-version">Added: HEAD</span></div>



#### Request {#Device.SetAuxServiceDirectory_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>service_directory</code></td>
            <td>
                <code>client_end:<a class='link' href='../fuchsia.io/'>fuchsia.io</a>/<a class='link' href='../fuchsia.io/#Directory'>Directory</a></code>
            </td>
        </tr>
</table>









## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.mediacodec/mediacodec.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mediacodec/mediacodec.fidl;l=31)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.mediacodec/mediacodec.fidl;l=32">device</a></td>
            <td>
                <code>fuchsia.hardware.mediacodec/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
