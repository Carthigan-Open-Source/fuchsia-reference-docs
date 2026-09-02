<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.i2c.businfo

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>





## **TABLES**

### I2CBusMetadata  {#I2CBusMetadata data-text="I2CBusMetadata"}


*Defined in [fuchsia.hardware.i2c.businfo/businfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c.businfo/businfo.fidl;l=43)*
<p>Provided by the i2c platform device as metadata.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="I2CBusMetadata.channels">
<td><h3 id="I2CBusMetadata.channels" class="add-link hide-from-toc">1</h3></td>
            <td><code>channels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#I2CChannel'>I2CChannel</a>&gt;:128</code>
            </td>
            <td></td>
        </tr>
        <tr id="I2CBusMetadata.bus_id">
<td><h3 id="I2CBusMetadata.bus_id" class="add-link hide-from-toc">2</h3></td>
            <td><code>bus_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>ID of the bus that these devices are on. Set as a bind property on the
devices added by the I2C core driver.</p>
</td>
        </tr>
</table>

### I2CChannel  {#I2CChannel data-text="I2CChannel"}


*Defined in [fuchsia.hardware.i2c.businfo/businfo.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c.businfo/businfo.fidl;l=12)*
<p>Used to inform the i2c driver about an attached i2c device.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="I2CChannel.address">
<td><h3 id="I2CChannel.address" class="add-link hide-from-toc">1</h3></td>
            <td><code>address</code></td>
            <td>
                <code>uint16</code>
            </td>
            <td><p>Address of the device.</p>
</td>
        </tr>
        <tr id="I2CChannel.i2c_class">
<td><h3 id="I2CChannel.i2c_class" class="add-link hide-from-toc">2</h3></td>
            <td><code>i2c_class</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Class of the device.
TODO(https://fxbug.dev/42158297): remove this once x86 uses ACPI properly.</p>
</td>
        </tr>
        <tr id="I2CChannel.vid">
<td><h3 id="I2CChannel.vid" class="add-link hide-from-toc">3</h3></td>
            <td><code>vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Vendor ID. Used when binding via platform bus device IDs.</p>
</td>
        </tr>
        <tr id="I2CChannel.pid">
<td><h3 id="I2CChannel.pid" class="add-link hide-from-toc">4</h3></td>
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Product ID. Used when binding via platform bus device IDs.</p>
</td>
        </tr>
        <tr id="I2CChannel.did">
<td><h3 id="I2CChannel.did" class="add-link hide-from-toc">5</h3></td>
            <td><code>did</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Device ID. Used when binding via platform bus device IDs.</p>
</td>
        </tr>
        <tr id="I2CChannel.is_bus_controller">
<td><h3 id="I2CChannel.is_bus_controller" class="add-link hide-from-toc">6</h3></td>
            <td><code>is_bus_controller</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Are we in charge of the bus?</p>
</td>
        </tr>
        <tr id="I2CChannel.is_ten_bit">
<td><h3 id="I2CChannel.is_ten_bit" class="add-link hide-from-toc">7</h3></td>
            <td><code>is_ten_bit</code></td>
            <td>
                <code>bool</code>
            </td>
            <td><p>Is this device using 10-bit addressing mode (if false, use 7-bit).</p>
</td>
        </tr>
        <tr id="I2CChannel.bus_speed">
<td><h3 id="I2CChannel.bus_speed" class="add-link hide-from-toc">8</h3></td>
            <td><code>bus_speed</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Speed of the bus.</p>
</td>
        </tr>
        <tr id="I2CChannel.name">
<td><h3 id="I2CChannel.name" class="add-link hide-from-toc">9</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><p>Friendly name for this bus. Will default to the empty string if not
specified.</p>
</td>
        </tr>
        <tr id="I2CChannel.global_id">
<td><h3 id="I2CChannel.global_id" class="add-link hide-from-toc">10</h3></td>
            <td><code>global_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Unique identifier for the I2C channel.</p>
</td>
        </tr>
</table>




## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_I2C_CHANNEL">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.i2c.businfo/businfo.fidl;l=9">MAX_I2C_CHANNEL</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
</table>
