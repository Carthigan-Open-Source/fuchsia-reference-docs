<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.hardware.vreg



## **PROTOCOLS**

## Vreg {#Vreg}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.vreg/vreg.fidl;l=28)*



### GetRegulatorParams {#Vreg.GetRegulatorParams}



#### Request {#Vreg.GetRegulatorParams_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Vreg.GetRegulatorParams_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#VregParams'>VregParams</a></code>
            </td>
        </tr></table>

### GetVoltageStep {#Vreg.GetVoltageStep}



#### Request {#Vreg.GetVoltageStep_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#Vreg.GetVoltageStep_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### SetVoltageStep {#Vreg.SetVoltageStep}



#### Request {#Vreg.SetVoltageStep_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>step</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response {#Vreg.SetVoltageStep_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### VregParams  {#VregParams data-text="VregParams"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/banjo/fuchsia.hardware.vreg/vreg.fidl;l=15)*




<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VregParams.min_uv">
            <td><code>min_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="VregParams.step_size_uv">
            <td><code>step_size_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr><tr id="VregParams.num_steps">
            <td><code>num_steps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td>
</td>
            <td>No default</td>
        </tr>
</table>













