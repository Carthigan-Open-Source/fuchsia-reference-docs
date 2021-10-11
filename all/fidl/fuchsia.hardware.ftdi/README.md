<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.ftdi



## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.ftdi/ftdi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ftdi/ftdi.fidl;l=27)*



### CreateI2C {#Device.CreateI2C}

<p>Create an I2c bus on the FTDI device with a given <code>layout</code> and
with <code>device</code> attached to it.</p>


#### Request {#Device.CreateI2C_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>layout</code></td>
            <td>
                <code><a class='link' href='#I2cBusLayout'>I2cBusLayout</a></code>
            </td>
        </tr><tr>
            <td><code>device</code></td>
            <td>
                <code><a class='link' href='#I2cDevice'>I2cDevice</a></code>
            </td>
        </tr></table>





## **STRUCTS**

### I2cBusLayout  {#I2cBusLayout data-text="I2cBusLayout"}
*Defined in [fuchsia.hardware.ftdi/ftdi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ftdi/ftdi.fidl;l=18)*

<p>This represents the data necessary for the FTDI device
to create an I2C bus.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="I2cBusLayout.scl">
            <td><code>scl</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="I2cBusLayout.sda_out">
            <td><code>sda_out</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>The FTDI needs two pins to be able to drive input and output for
SDA. Please specify the two pins here. They <em>must</em> be physically
tied together on the board with a jumper wire.</p>

</td>
            <td>No default</td>
        </tr><tr id="I2cBusLayout.sda_in">
            <td><code>sda_in</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>

### I2cDevice  {#I2cDevice data-text="I2cDevice"}
*Defined in [fuchsia.hardware.ftdi/ftdi.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.ftdi/ftdi.fidl;l=9)*

<p>Each one of these represents an I2cDevice that will exist
on the newly created bus. The I2C bus will try and bind
a driver on the bus with the given VID, PID, DID.</p>



<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="I2cDevice.address">
            <td><code>address</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="I2cDevice.vid">
            <td><code>vid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="I2cDevice.pid">
            <td><code>pid</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="I2cDevice.did">
            <td><code>did</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













