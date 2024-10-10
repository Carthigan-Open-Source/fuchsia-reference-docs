<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.lowpan

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 7</span></div>


## **PROTOCOLS**

## DeviceWatcher {#DeviceWatcher}
*Defined in [fuchsia.lowpan/lowpan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/lowpan.fidl;l=44)*
<p>Protocol for discovering and resolving LoWPAN interfaces and their
associated control protocol instances.</p>


### WatchDevices {#DeviceWatcher.WatchDevices}

<p>Observes when devices are added or removed.</p>
<p>The first call to this method returns immediately with a
<code>DeviceChanges</code> struct containing only items in the <code>added</code> field with
the names of all of the current devices. Subsequent calls
will block until a device has been added or removed, at which
point it will return with the <code>added</code> and/or <code>removed</code> fields
filled out accordingly. The changes are reported since the
time that the method returned.</p>
<p>If both the <code>added</code> and <code>removed</code> fields have names in the returned
table, then the <code>removed</code> field MUST be processed BEFORE <code>added</code> field.</p>
<p>If a device was added and then removed in-between calls to this
method, the device will be absent from both the <code>added</code> and <code>removed</code>
lists.</p>
<p>If the same device name is listed on both the <code>added</code> and <code>removed</code>
fields, then the client should assume that the original device was
removed and a new device instance started in its place. However, while
the client should be able to handle this condition, it should not depend
on the server will always have this behavior.</p>



#### Request {#DeviceWatcher.WatchDevices_Request}

&lt;EMPTY&gt;


#### Response {#DeviceWatcher.WatchDevices_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>added</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InterfaceName'>InterfaceName</a>&gt;:8</code>
            </td>
        </tr>
        <tr>
            <td><code>removed</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#InterfaceName'>InterfaceName</a>&gt;:8</code>
            </td>
        </tr>
</table>


## **STRUCTS**

### MacAddress  {#MacAddress data-text="MacAddress"}
*Defined in [fuchsia.lowpan/lowpan.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/lowpan.fidl;l=25)*
<p>LoWPAN MAC address.</p>
<p>On 802.15.4 networks, this is an EUI64.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: 9</span></div>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="MacAddress.octets">
            <td><code>octets</code></td>
            <td>
                <code>array&lt;uint8,&nbsp;8&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>






## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_LOWPAN_DEVICES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/lowpan.fidl;l=39">MAX_LOWPAN_DEVICES</a></td>
                <td>
                    <code>8</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>

## **ALIASES**

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="ChannelIndex">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/lowpan.fidl;l=8">ChannelIndex</a></td>
            <td>
                <code>uint16</code></td>
            <td><p>Index used to identify a specific channel in the LoWPAN API.</p>
</td>
        </tr>
        <tr id="InterfaceName">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/lowpan.fidl;l=35">InterfaceName</a></td>
            <td>
                <code>string</code>[<code>32</code>]</td>
            <td><p>Type describing the name of the network interface.</p>
<p>Interface names must satisfy the following regular expression:</p>
<pre><code> ^[a-z_][-_.+0-9a-z]{1,31}$
</code></pre>
</td>
        </tr>
        <tr id="PowerDbm">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.lowpan/lowpan.fidl;l=19">PowerDbm</a></td>
            <td>
                <code>int8</code></td>
            <td><p>Transmit/Received power, in dBm.</p>
<p>Can represent transmit and receive power levels from .2 femtowatts (-127dBm)
to 5 gigawatts (127dBm).</p>
<p>The value -128 (<a class='link' href='#RSSI_UNSPECIFIED'>RSSI_UNSPECIFIED</a>) is reserved for
indicating that a signal level is unspecified when used
in the context of RSSI values, and must not be used when
specifying transmit power.</p>
</td>
        </tr>
</table>
