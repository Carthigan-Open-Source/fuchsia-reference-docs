[TOC]

# fuchsia.hardware.registers


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.registers/register-util.fidl#9)*


### WriteRegister {#fuchsia.hardware.registers/Device.WriteRegister}

<p>Writes to the register at the specified address</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>address</code></td>
            <td>
                <code>uint64</code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister_Result'>Device_WriteRegister_Result</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### Device_WriteRegister_Response {#Device_WriteRegister_Response}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.registers/register-util.fidl#11)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>







## **UNIONS**

### Device_WriteRegister_Result {#Device_WriteRegister_Result}
*Defined in [fuchsia.hardware.registers/register-util.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.registers/register-util.fidl#11)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="Device_WriteRegister_Result.response">
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WriteRegister_Response'>Device_WriteRegister_Response</a></code>
            </td>
            <td></td>
        </tr><tr id="Device_WriteRegister_Result.err">
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>







