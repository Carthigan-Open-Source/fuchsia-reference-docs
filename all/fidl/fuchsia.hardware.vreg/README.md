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





## **TABLES**

### Metadata  {#Metadata data-text="Metadata"}


*Defined in [fuchsia.hardware.vreg/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/metadata.fidl;l=26)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="Metadata.pwm_vreg">
            <td>1</td>
            <td><code>pwm_vreg</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PwmVregMetadataEntry'>PwmVregMetadataEntry</a>&gt;</code>
            </td>
            <td><p>Vector of PWM Vreg metadata. One for each PWM voltage regulator.</p>

</td>
        </tr></table>

### PwmVregMetadataEntry  {#PwmVregMetadataEntry data-text="PwmVregMetadataEntry"}


*Defined in [fuchsia.hardware.vreg/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/metadata.fidl;l=6)*




<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="PwmVregMetadataEntry.pwm_index">
            <td>1</td>
            <td><code>pwm_index</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>PWM index corresponding to the voltage regulator. Should correspond to id in pwm_id_t
defined in //src/lib/ddk/include/ddk/metadata/pwm.h</p>

</td>
        </tr><tr id="PwmVregMetadataEntry.period_ns">
            <td>2</td>
            <td><code>period_ns</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>PWM period in nanoseconds.</p>

</td>
        </tr><tr id="PwmVregMetadataEntry.min_voltage_uv">
            <td>3</td>
            <td><code>min_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum voltage of voltage regulator in microvolts.</p>

</td>
        </tr><tr id="PwmVregMetadataEntry.voltage_step_uv">
            <td>4</td>
            <td><code>voltage_step_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Size of a voltage step in microvolts.</p>

</td>
        </tr><tr id="PwmVregMetadataEntry.num_steps">
            <td>5</td>
            <td><code>num_steps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of voltage steps. For example, voltage regulator with voltage range 400 uV- 1000 uV
inclusive and step size 20 uV. Total number of steps is (1000 uV - 400 uV) / 20 uV + 1 = 31
steps.</p>

</td>
        </tr></table>









