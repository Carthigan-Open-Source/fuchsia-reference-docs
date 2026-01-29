<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.vreg

<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Vreg {#Vreg}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=20)*


### Disable {#Vreg.Disable}




#### Request {#Vreg.Disable_Request}

&lt;EMPTY&gt;


#### Response {#Vreg.Disable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vreg_Disable_Result'>Vreg_Disable_Result</a></code>
            </td>
        </tr>
</table>

### Enable {#Vreg.Enable}




#### Request {#Vreg.Enable_Request}

&lt;EMPTY&gt;


#### Response {#Vreg.Enable_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vreg_Enable_Result'>Vreg_Enable_Result</a></code>
            </td>
        </tr>
</table>

### GetRegulatorParams {#Vreg.GetRegulatorParams}




#### Request {#Vreg.GetRegulatorParams_Request}

&lt;EMPTY&gt;


#### Response {#Vreg.GetRegulatorParams_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vreg_GetRegulatorParams_Result'>Vreg_GetRegulatorParams_Result</a></code>
            </td>
        </tr>
</table>

### GetVoltageStep {#Vreg.GetVoltageStep}




#### Request {#Vreg.GetVoltageStep_Request}

&lt;EMPTY&gt;


#### Response {#Vreg.GetVoltageStep_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vreg_GetVoltageStep_Result'>Vreg_GetVoltageStep_Result</a></code>
            </td>
        </tr>
</table>

### SetState {#Vreg.SetState}




#### Request {#Vreg.SetState_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#VregSetStateRequest'>VregSetStateRequest</a></code>
            </td>
        </tr>
</table>


#### Response {#Vreg.SetState_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vreg_SetState_Result'>Vreg_SetState_Result</a></code>
            </td>
        </tr>
</table>

### SetVoltageStep {#Vreg.SetVoltageStep}




#### Request {#Vreg.SetVoltageStep_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>step</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Vreg.SetVoltageStep_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Vreg_SetVoltageStep_Result'>Vreg_SetVoltageStep_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### Vreg_Disable_Response  {#Vreg_Disable_Response data-text="Vreg_Disable_Response"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=55)*

&lt;EMPTY&gt;

### Vreg_Enable_Response  {#Vreg_Enable_Response data-text="Vreg_Enable_Response"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=51)*

&lt;EMPTY&gt;

### Vreg_GetRegulatorParams_Response  {#Vreg_GetRegulatorParams_Response data-text="Vreg_GetRegulatorParams_Response"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=64)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Vreg_GetRegulatorParams_Response.min_uv">
            <td><code>min_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Vreg_GetRegulatorParams_Response.step_size_uv">
            <td><code>step_size_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Vreg_GetRegulatorParams_Response.num_steps">
            <td><code>num_steps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vreg_GetVoltageStep_Response  {#Vreg_GetVoltageStep_Response data-text="Vreg_GetVoltageStep_Response"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=29)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Vreg_GetVoltageStep_Response.result">
            <td><code>result</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Vreg_SetState_Response  {#Vreg_SetState_Response data-text="Vreg_SetState_Response"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=41)*

&lt;EMPTY&gt;

### Vreg_SetVoltageStep_Response  {#Vreg_SetVoltageStep_Response data-text="Vreg_SetVoltageStep_Response"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=26)*

&lt;EMPTY&gt;


## **ENUMS**

### RegulatorMode [flexible](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#RegulatorMode data-text="RegulatorMode"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=14)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="RegulatorMode.LOW_POWER">
<td><h3 id="RegulatorMode.LOW_POWER" class="add-link hide-from-toc">LOW_POWER</h3></td>
            <td><code>256</code></td>
            <td></td>
        </tr>
        <tr id="RegulatorMode.HIGH_PERFORMANCE">
<td><h3 id="RegulatorMode.HIGH_PERFORMANCE" class="add-link hide-from-toc">HIGH_PERFORMANCE</h3></td>
            <td><code>512</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### VregMetadata  {#VregMetadata data-text="VregMetadata"}


*Defined in [fuchsia.hardware.vreg/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/metadata.fidl;l=7)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VregMetadata.name">
<td><h3 id="VregMetadata.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string</code>
            </td>
            <td><p>Voltage regulator name. This will be set as fuchsia.regulator.NAME property on the child
device to which regulator consumers can bind to.</p>
</td>
        </tr>
        <tr id="VregMetadata.min_voltage_uv">
<td><h3 id="VregMetadata.min_voltage_uv" class="add-link hide-from-toc">2</h3></td>
            <td><code>min_voltage_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Minimum voltage of voltage regulator in microvolts.</p>
</td>
        </tr>
        <tr id="VregMetadata.voltage_step_uv">
<td><h3 id="VregMetadata.voltage_step_uv" class="add-link hide-from-toc">3</h3></td>
            <td><code>voltage_step_uv</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Size of a voltage step in microvolts.</p>
</td>
        </tr>
        <tr id="VregMetadata.num_steps">
<td><h3 id="VregMetadata.num_steps" class="add-link hide-from-toc">4</h3></td>
            <td><code>num_steps</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Number of voltage steps. For example, voltage regulator with voltage range 400 uV- 1000 uV
inclusive and step size 20 uV. Total number of steps is (1000 uV - 400 uV) / 20 uV + 1 = 31
steps.</p>
</td>
        </tr>
</table>

### VregSetStateRequest  {#VregSetStateRequest data-text="VregSetStateRequest"}


*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=36)*

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="VregSetStateRequest.step">
<td><h3 id="VregSetStateRequest.step" class="add-link hide-from-toc">1</h3></td>
            <td><code>step</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="VregSetStateRequest.enable">
<td><h3 id="VregSetStateRequest.enable" class="add-link hide-from-toc">2</h3></td>
            <td><code>enable</code></td>
            <td>
                <code>bool</code>
            </td>
            <td></td>
        </tr>
        <tr id="VregSetStateRequest.current_ua">
<td><h3 id="VregSetStateRequest.current_ua" class="add-link hide-from-toc">3</h3></td>
            <td><code>current_ua</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
        <tr id="VregSetStateRequest.mode">
<td><h3 id="VregSetStateRequest.mode" class="add-link hide-from-toc">4</h3></td>
            <td><code>mode</code></td>
            <td>
                <code><a class='link' href='#RegulatorMode'>RegulatorMode</a></code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### Vreg_Disable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vreg_Disable_Result data-text="Vreg_Disable_Result"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=55)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vreg_Disable_Result.response">
<td><h3 id="Vreg_Disable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vreg_Disable_Response'>Vreg_Disable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vreg_Disable_Result.err">
<td><h3 id="Vreg_Disable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Vreg_Enable_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vreg_Enable_Result data-text="Vreg_Enable_Result"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=51)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vreg_Enable_Result.response">
<td><h3 id="Vreg_Enable_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vreg_Enable_Response'>Vreg_Enable_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vreg_Enable_Result.err">
<td><h3 id="Vreg_Enable_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Vreg_GetRegulatorParams_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vreg_GetRegulatorParams_Result data-text="Vreg_GetRegulatorParams_Result"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=64)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vreg_GetRegulatorParams_Result.response">
<td><h3 id="Vreg_GetRegulatorParams_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vreg_GetRegulatorParams_Response'>Vreg_GetRegulatorParams_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vreg_GetRegulatorParams_Result.err">
<td><h3 id="Vreg_GetRegulatorParams_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Vreg_GetVoltageStep_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vreg_GetVoltageStep_Result data-text="Vreg_GetVoltageStep_Result"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=29)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vreg_GetVoltageStep_Result.response">
<td><h3 id="Vreg_GetVoltageStep_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vreg_GetVoltageStep_Response'>Vreg_GetVoltageStep_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vreg_GetVoltageStep_Result.err">
<td><h3 id="Vreg_GetVoltageStep_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Vreg_SetState_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vreg_SetState_Result data-text="Vreg_SetState_Result"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=41)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vreg_SetState_Result.response">
<td><h3 id="Vreg_SetState_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vreg_SetState_Response'>Vreg_SetState_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vreg_SetState_Result.err">
<td><h3 id="Vreg_SetState_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Vreg_SetVoltageStep_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Vreg_SetVoltageStep_Result data-text="Vreg_SetVoltageStep_Result"}
*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=26)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Vreg_SetVoltageStep_Result.response">
<td><h3 id="Vreg_SetVoltageStep_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Vreg_SetVoltageStep_Response'>Vreg_SetVoltageStep_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Vreg_SetVoltageStep_Result.err">
<td><h3 id="Vreg_SetVoltageStep_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>




## **SERVICES**

### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.vreg/vreg.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=77)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="vreg">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.vreg/vreg.fidl;l=78">vreg</a></td>
            <td>
                <code>fuchsia.hardware.vreg/Vreg</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
