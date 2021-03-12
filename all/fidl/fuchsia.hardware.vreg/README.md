[TOC]

# fuchsia.hardware.vreg


## **PROTOCOLS**

## Vreg {#Vreg}
*Defined in [fuchsia.hardware.vreg/vreg.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.vreg/vreg.banjo;l=28)*


### GetRegulatorParams {#fuchsia.hardware.vreg/Vreg.GetRegulatorParams}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>params</code></td>
            <td>
                <code><a class='link' href='#VregParams'>VregParams</a></code>
            </td>
        </tr></table>

### GetVoltageStep {#fuchsia.hardware.vreg/Vreg.GetVoltageStep}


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
                <code>uint32</code>
            </td>
        </tr></table>

### SetVoltageStep {#fuchsia.hardware.vreg/Vreg.SetVoltageStep}


#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>step</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>st</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**

### VregParams {#VregParams}
*Defined in [fuchsia.hardware.vreg/vreg.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.vreg/vreg.banjo;l=16)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr><tr id="VregParams.min_uv">
            <td><code>min_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VregParams.step_size_uv">
            <td><code>step_size_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr><tr id="VregParams.num_steps">
            <td><code>num_steps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>













