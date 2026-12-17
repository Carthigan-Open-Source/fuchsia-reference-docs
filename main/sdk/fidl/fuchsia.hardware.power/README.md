<link rel="stylesheet" href="../style.css" />

[TOC]
# fuchsia.hardware.power

<p><code>PowerElementConfiguration</code> and types contained in that struct define
the configuration that drivers can expect from board drivers. This
configuration information is intended to be reflected into the
power management system by the receivers of that configuration.</p>
<p><code>PowerTokenService</code> is what drivers should implement to provide their
children with access to the driver's power elements.</p>
<div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>


## **PROTOCOLS**

## Device {#Device}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=14)*


### GetCurrentVoltage {#Device.GetCurrentVoltage}

<p>Get current voltage in uV.</p>



#### Request {#Device.GetCurrentVoltage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.GetCurrentVoltage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetCurrentVoltage_Result'>Device_GetCurrentVoltage_Result</a></code>
            </td>
        </tr>
</table>

### GetPowerDomainStatus {#Device.GetPowerDomainStatus}

<p>Get power domain status</p>



#### Request {#Device.GetPowerDomainStatus_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetPowerDomainStatus_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetPowerDomainStatus_Result'>Device_GetPowerDomainStatus_Result</a></code>
            </td>
        </tr>
</table>

### GetSupportedVoltageRange {#Device.GetSupportedVoltageRange}

<p>Get Supported Voltage Range. min and max are in micorVolts(uV)</p>



#### Request {#Device.GetSupportedVoltageRange_Request}

&lt;EMPTY&gt;


#### Response {#Device.GetSupportedVoltageRange_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_GetSupportedVoltageRange_Result'>Device_GetSupportedVoltageRange_Result</a></code>
            </td>
        </tr>
</table>

### ReadPmicCtrlReg {#Device.ReadPmicCtrlReg}

<p>Read ctrl register of PMIC</p>



#### Request {#Device.ReadPmicCtrlReg_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>reg_addr</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.ReadPmicCtrlReg_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_ReadPmicCtrlReg_Result'>Device_ReadPmicCtrlReg_Result</a></code>
            </td>
        </tr>
</table>

### RegisterPowerDomain {#Device.RegisterPowerDomain}

<p>Register the callee for this power domain. The callee will be registered until
UnregisterPowerDomain is called. Any voltage changes to the power domain will
be made considering the min_needed_voltage(in uV) and max_supported_voltage(in uV) published here.
If voltages mentioned are out of supported voltage range of domain(obtained by calling
GetSupportedVoltageRange), the callee will be registered with the supported voltage range.</p>



#### Request {#Device.RegisterPowerDomain_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>min_needed_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>max_supported_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.RegisterPowerDomain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterPowerDomain_Result'>Device_RegisterPowerDomain_Result</a></code>
            </td>
        </tr>
</table>

### RequestVoltage {#Device.RequestVoltage}

<p>Request a particular voltage. The actual_voltage is the voltage that the power domain
is transitioned to after considering supported voltage ranges of all the registered
dependents. "voltage" should be in uV.</p>



#### Request {#Device.RequestVoltage_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.RequestVoltage_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_RequestVoltage_Result'>Device_RequestVoltage_Result</a></code>
            </td>
        </tr>
</table>

### UnregisterPowerDomain {#Device.UnregisterPowerDomain}

<p>Unregister the callee for this power domain. The callee will no longer be considered as
a dependent of this power domain.</p>



#### Request {#Device.UnregisterPowerDomain_Request}

&lt;EMPTY&gt;


#### Response {#Device.UnregisterPowerDomain_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_UnregisterPowerDomain_Result'>Device_UnregisterPowerDomain_Result</a></code>
            </td>
        </tr>
</table>

### WritePmicCtrlReg {#Device.WritePmicCtrlReg}

<p>Write to ctrl register of PMIC</p>



#### Request {#Device.WritePmicCtrlReg_Request}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>reg_addr</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
        <tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr>
</table>


#### Response {#Device.WritePmicCtrlReg_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#Device_WritePmicCtrlReg_Result'>Device_WritePmicCtrlReg_Result</a></code>
            </td>
        </tr>
</table>

## PowerTokenProvider {#PowerTokenProvider}
*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=137)*


### GetToken {#PowerTokenProvider.GetToken}

<p>Returns a token which can be used with <code>fuchsia.power.broker</code> APIs to
create a relationship between this driver's power element(s) and the
power element this token is associated with.</p>



#### Request {#PowerTokenProvider.GetToken_Request}

&lt;EMPTY&gt;


#### Response {#PowerTokenProvider.GetToken_Response}

<table>
    <tr><th>Name</th><th>Type</th></tr>
        <tr>
            <td><code>payload</code></td>
            <td>
                <code><a class='link' href='#PowerTokenProvider_GetToken_Result'>PowerTokenProvider_GetToken_Result</a></code>
            </td>
        </tr>
</table>


## **STRUCTS**

### ComponentPowerConfiguration  {#ComponentPowerConfiguration data-text="ComponentPowerConfiguration"}
*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=92)*
<p>The configuration for a component's power elements.</p>

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="ComponentPowerConfiguration.power_elements">
            <td><code>power_elements</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PowerElementConfiguration'>PowerElementConfiguration</a>&gt;:32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetCurrentVoltage_Response  {#Device_GetCurrentVoltage_Response data-text="Device_GetCurrentVoltage_Response"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=43)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetCurrentVoltage_Response.current_voltage">
            <td><code>current_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetPowerDomainStatus_Response  {#Device_GetPowerDomainStatus_Response data-text="Device_GetPowerDomainStatus_Response"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=47)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetPowerDomainStatus_Response.status">
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#PowerDomainStatus'>PowerDomainStatus</a></code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_GetSupportedVoltageRange_Response  {#Device_GetSupportedVoltageRange_Response data-text="Device_GetSupportedVoltageRange_Response"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=28)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_GetSupportedVoltageRange_Response.min">
            <td><code>min</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
        <tr id="Device_GetSupportedVoltageRange_Response.max">
            <td><code>max</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_ReadPmicCtrlReg_Response  {#Device_ReadPmicCtrlReg_Response data-text="Device_ReadPmicCtrlReg_Response"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=58)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_ReadPmicCtrlReg_Response.value">
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_RegisterPowerDomain_Response  {#Device_RegisterPowerDomain_Response data-text="Device_RegisterPowerDomain_Response"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=23)*

&lt;EMPTY&gt;

### Device_RequestVoltage_Response  {#Device_RequestVoltage_Response data-text="Device_RequestVoltage_Response"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=37)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="Device_RequestVoltage_Response.actual_voltage">
            <td><code>actual_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>

### Device_UnregisterPowerDomain_Response  {#Device_UnregisterPowerDomain_Response data-text="Device_UnregisterPowerDomain_Response"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=26)*

&lt;EMPTY&gt;

### Device_WritePmicCtrlReg_Response  {#Device_WritePmicCtrlReg_Response data-text="Device_WritePmicCtrlReg_Response"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=54)*

&lt;EMPTY&gt;

### PowerTokenProvider_GetToken_Response [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerTokenProvider_GetToken_Response data-text="PowerTokenProvider_GetToken_Response"}
*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=141)*

<table>
    <tr><th>Field</th><th>Type</th><th>Description</th><th>Default</th></tr>
        <tr id="PowerTokenProvider_GetToken_Response.handle">
            <td><code>handle</code></td>
            <td>
                <code>handle&lt;event&gt;</code>
            </td>
            <td></td>
            <td>No default</td>
        </tr>
</table>


## **ENUMS**

### CpuPowerElement [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#CpuPowerElement data-text="CpuPowerElement"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=116)*
<p>Represents the power elements related to controlling the CPU. This is an
enum with a single variant to add flexibility for future addition of more
elements related to CPU power state.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="CpuPowerElement.CPU">
<td><h3 id="CpuPowerElement.CPU" class="add-link hide-from-toc">CPU</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### FrameworkElementLevels [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#FrameworkElementLevels data-text="FrameworkElementLevels"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=35)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="FrameworkElementLevels.OFF">
<td><h3 id="FrameworkElementLevels.OFF" class="add-link hide-from-toc">OFF</h3></td>
            <td><code>0</code></td>
            <td></td>
        </tr>
        <tr id="FrameworkElementLevels.ON">
<td><h3 id="FrameworkElementLevels.ON" class="add-link hide-from-toc">ON</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>

### PowerDomainStatus [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#PowerDomainStatus data-text="PowerDomainStatus"}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=8)*

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="PowerDomainStatus.DISABLED">
<td><h3 id="PowerDomainStatus.DISABLED" class="add-link hide-from-toc">DISABLED</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
        <tr id="PowerDomainStatus.ENABLED">
<td><h3 id="PowerDomainStatus.ENABLED" class="add-link hide-from-toc">ENABLED</h3></td>
            <td><code>2</code></td>
            <td></td>
        </tr>
</table>

### SagElement [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} {#SagElement data-text="SagElement"}
Type: <code>uint32</code>

*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=105)*
<p>Power elements managed by the System Activity Governor (SAG).</p>
<p>NOTE: This is <em>not</em> a complete list of SAG elements. For a description of
SAG's elements, see the <code>fuchsia.power.system</code> library.</p>
<p>Application Activity is deliberately not listed. An element cannot depend
on Application Activity: every claim on it is a lease taken from SAG with
<a class='link' href='../fuchsia.power.system/'>fuchsia.power.system</a>/<a class='link' href='../fuchsia.power.system/#ActivityGovernor.TakeApplicationActivityLease'>ActivityGovernor.TakeApplicationActivityLease</a>, so
that SAG can account for every holder.</p>

<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr>
        <tr id="SagElement.EXECUTION_STATE">
<td><h3 id="SagElement.EXECUTION_STATE" class="add-link hide-from-toc">EXECUTION_STATE</h3></td>
            <td><code>1</code></td>
            <td></td>
        </tr>
</table>


## **TABLES**

### Domain  {#Domain data-text="Domain"}


*Defined in [fuchsia.hardware.power/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/metadata.fidl;l=8)*
<p>Information related to a power domain.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Domain.id">
<td><h3 id="Domain.id" class="add-link hide-from-toc">1</h3></td>
            <td><code>id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><p>Domain ID should be unique across all power domains in the same level.
Used to associate power consumers that belong to the same power domain.</p>
</td>
        </tr>
        <tr id="Domain.name">
<td><h3 id="Domain.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:64</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
        <tr id="Domain.global_id">
<td><h3 id="Domain.global_id" class="add-link hide-from-toc">3</h3></td>
            <td><code>global_id</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td><div class="fidl-version-div"><span class="fidl-attribute fidl-version">Added: HEAD</span></div>
</td>
        </tr>
</table>

### DomainMetadata  {#DomainMetadata data-text="DomainMetadata"}


*Defined in [fuchsia.hardware.power/metadata.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/metadata.fidl;l=22)*
<p>Passed to the power core driver in metadata.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="DomainMetadata.domains">
<td><h3 id="DomainMetadata.domains" class="add-link hide-from-toc">1</h3></td>
            <td><code>domains</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Domain'>Domain</a>&gt;</code>
            </td>
            <td><p>List of power domains to be managed by this power driver.</p>
</td>
        </tr>
</table>

### LevelTuple  {#LevelTuple data-text="LevelTuple"}


*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=61)*
<p>Represents a dependency between two power levels of two different
<code>PowerElement</code>s.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="LevelTuple.child_level">
<td><h3 id="LevelTuple.child_level" class="add-link hide-from-toc">1</h3></td>
            <td><code>child_level</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
        <tr id="LevelTuple.parent_level">
<td><h3 id="LevelTuple.parent_level" class="add-link hide-from-toc">2</h3></td>
            <td><code>parent_level</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
</table>

### PowerDependency  {#PowerDependency data-text="PowerDependency"}


*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=72)*
<p>Describes the relationship between the <code>PowerLevel</code>s of two
<code>PowerElement</code>s. <code>child</code> is the name of the <code>PowerElement</code> which has
<code>PowerLevel</code>s that depend on <code>parent</code>.</p>
<ul>
<li><code>child</code> is the name for a <code>PowerElement</code> which a driver owns.</li>
<li><code>parent</code> is the name for a <code>PowerElement</code> which a driver has access to</li>
<li><code>level_deps</code> is the map of level dependencies from <code>child</code> to <code>parent</code>.</li>
</ul>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerDependency.child">
<td><h3 id="PowerDependency.child" class="add-link hide-from-toc">1</h3></td>
            <td><code>child</code></td>
            <td>
                <code>string:63</code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerDependency.parent">
<td><h3 id="PowerDependency.parent" class="add-link hide-from-toc">2</h3></td>
            <td><code>parent</code></td>
            <td>
                <code><a class='link' href='#ParentElement'>ParentElement</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerDependency.level_deps">
<td><h3 id="PowerDependency.level_deps" class="add-link hide-from-toc">3</h3></td>
            <td><code>level_deps</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#LevelTuple'>LevelTuple</a>&gt;:128</code>
            </td>
            <td></td>
        </tr>
</table>

### PowerElement  {#PowerElement data-text="PowerElement"}


*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=54)*
<p>Set of <code>PowerLevel</code>s and a human-readable identifier. A <code>PowerLevel</code> itself
contains information about valid transitions out of that level.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElement.name">
<td><h3 id="PowerElement.name" class="add-link hide-from-toc">1</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:63</code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElement.levels">
<td><h3 id="PowerElement.levels" class="add-link hide-from-toc">2</h3></td>
            <td><code>levels</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PowerLevel'>PowerLevel</a>&gt;:128</code>
            </td>
            <td></td>
        </tr>
</table>

### PowerElementConfiguration  {#PowerElementConfiguration data-text="PowerElementConfiguration"}


*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=80)*
<p>Contains the <code>PowerElement</code> description and any dependencies it has on
other <code>PowerElement</code>s.</p>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerElementConfiguration.element">
<td><h3 id="PowerElementConfiguration.element" class="add-link hide-from-toc">1</h3></td>
            <td><code>element</code></td>
            <td>
                <code><a class='link' href='#PowerElement'>PowerElement</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElementConfiguration.dependencies">
<td><h3 id="PowerElementConfiguration.dependencies" class="add-link hide-from-toc">2</h3></td>
            <td><code>dependencies</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#PowerDependency'>PowerDependency</a>&gt;:128</code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerElementConfiguration.initial_level">
<td><h3 id="PowerElementConfiguration.initial_level" class="add-link hide-from-toc">3</h3></td>
            <td><code>initial_level</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td><p>Optional initial power level from <code>element.levels</code>. When non-zero,
helpers such as <code>fdf_power</code> acquire an initial lease at this level
atomically during <code>Topology.AddElement</code>.</p>
</td>
        </tr>
</table>

### PowerLevel  {#PowerLevel data-text="PowerLevel"}


*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=46)*
<p>A zero-indexed set of levels that a device can assume.</p>
<ul>
<li><code>level</code> is the zero-indexed level of this <code>PowerLevel</code>.</li>
<li><code>name</code> is a human-readable label for this <code>PowerLevel</code>, used only for
debugging.</li>
<li><code>transitions</code> describes the levels that are valid transitions from this
<code>PowerLevel</code>.</li>
</ul>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerLevel.level">
<td><h3 id="PowerLevel.level" class="add-link hide-from-toc">1</h3></td>
            <td><code>level</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerLevel.name">
<td><h3 id="PowerLevel.name" class="add-link hide-from-toc">2</h3></td>
            <td><code>name</code></td>
            <td>
                <code>string:63</code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerLevel.transitions">
<td><h3 id="PowerLevel.transitions" class="add-link hide-from-toc">3</h3></td>
            <td><code>transitions</code></td>
            <td>
                <code>vector&lt;<a class='link' href='#Transition'>Transition</a>&gt;:127</code>
            </td>
            <td></td>
        </tr>
</table>

### Transition  {#Transition data-text="Transition"}


*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=30)*
<p>The length of time it takes to move to a power level.</p>
<ul>
<li><code>target_level</code> is the power level we're moving to.</li>
<li><code>latency_us</code> is the time it takes to move to the level in microseconds.</li>
</ul>

<table>
    <tr><th>Ordinal</th><th>Field</th><th>Type</th><th>Description</th></tr>
        <tr id="Transition.target_level">
<td><h3 id="Transition.target_level" class="add-link hide-from-toc">1</h3></td>
            <td><code>target_level</code></td>
            <td>
                <code>uint8</code>
            </td>
            <td></td>
        </tr>
        <tr id="Transition.latency_us">
<td><h3 id="Transition.latency_us" class="add-link hide-from-toc">2</h3></td>
            <td><code>latency_us</code></td>
            <td>
                <code>uint32</code>
            </td>
            <td></td>
        </tr>
</table>


## **UNIONS**

### Device_GetCurrentVoltage_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetCurrentVoltage_Result data-text="Device_GetCurrentVoltage_Result"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=43)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetCurrentVoltage_Result.response">
<td><h3 id="Device_GetCurrentVoltage_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetCurrentVoltage_Response'>Device_GetCurrentVoltage_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetCurrentVoltage_Result.err">
<td><h3 id="Device_GetCurrentVoltage_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetPowerDomainStatus_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetPowerDomainStatus_Result data-text="Device_GetPowerDomainStatus_Result"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=47)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetPowerDomainStatus_Result.response">
<td><h3 id="Device_GetPowerDomainStatus_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetPowerDomainStatus_Response'>Device_GetPowerDomainStatus_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetPowerDomainStatus_Result.err">
<td><h3 id="Device_GetPowerDomainStatus_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_GetSupportedVoltageRange_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_GetSupportedVoltageRange_Result data-text="Device_GetSupportedVoltageRange_Result"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=28)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_GetSupportedVoltageRange_Result.response">
<td><h3 id="Device_GetSupportedVoltageRange_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_GetSupportedVoltageRange_Response'>Device_GetSupportedVoltageRange_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_GetSupportedVoltageRange_Result.err">
<td><h3 id="Device_GetSupportedVoltageRange_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_ReadPmicCtrlReg_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_ReadPmicCtrlReg_Result data-text="Device_ReadPmicCtrlReg_Result"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=58)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_ReadPmicCtrlReg_Result.response">
<td><h3 id="Device_ReadPmicCtrlReg_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_ReadPmicCtrlReg_Response'>Device_ReadPmicCtrlReg_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_ReadPmicCtrlReg_Result.err">
<td><h3 id="Device_ReadPmicCtrlReg_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_RegisterPowerDomain_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_RegisterPowerDomain_Result data-text="Device_RegisterPowerDomain_Result"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=23)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_RegisterPowerDomain_Result.response">
<td><h3 id="Device_RegisterPowerDomain_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_RegisterPowerDomain_Response'>Device_RegisterPowerDomain_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RegisterPowerDomain_Result.err">
<td><h3 id="Device_RegisterPowerDomain_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_RequestVoltage_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_RequestVoltage_Result data-text="Device_RequestVoltage_Result"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=37)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_RequestVoltage_Result.response">
<td><h3 id="Device_RequestVoltage_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_RequestVoltage_Response'>Device_RequestVoltage_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_RequestVoltage_Result.err">
<td><h3 id="Device_RequestVoltage_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_UnregisterPowerDomain_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_UnregisterPowerDomain_Result data-text="Device_UnregisterPowerDomain_Result"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=26)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_UnregisterPowerDomain_Result.response">
<td><h3 id="Device_UnregisterPowerDomain_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_UnregisterPowerDomain_Response'>Device_UnregisterPowerDomain_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_UnregisterPowerDomain_Result.err">
<td><h3 id="Device_UnregisterPowerDomain_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### Device_WritePmicCtrlReg_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#Device_WritePmicCtrlReg_Result data-text="Device_WritePmicCtrlReg_Result"}
*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=54)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="Device_WritePmicCtrlReg_Result.response">
<td><h3 id="Device_WritePmicCtrlReg_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Device_WritePmicCtrlReg_Response'>Device_WritePmicCtrlReg_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="Device_WritePmicCtrlReg_Result.err">
<td><h3 id="Device_WritePmicCtrlReg_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
</table>

### ParentElement [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute}  {#ParentElement data-text="ParentElement"}
*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=122)*
<p>Identifier for an element that is another element's parent, in other words
an element that the other element depends upon.</p>
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="ParentElement.sag">
<td><h3 id="ParentElement.sag" class="add-link hide-from-toc">1</h3></td>
            <td><code>sag</code></td>
            <td>
                <code><a class='link' href='#SagElement'>SagElement</a></code>
            </td>
            <td><p>The parent element is one of SAG's elements and the access token should
be obtained from the appropriate SAG-related protocol.</p>
</td>
        </tr>
        <tr id="ParentElement.instance_name">
<td><h3 id="ParentElement.instance_name" class="add-link hide-from-toc">2</h3></td>
            <td><code>instance_name</code></td>
            <td>
                <code>string:63</code>
            </td>
            <td><p>The parent element's access token should be available from
<code>/svc/fuchsia.hardware.power.PowerTokenProvider/{instance_name}</code>.</p>
</td>
        </tr>
        <tr id="ParentElement.cpu_control">
<td><h3 id="ParentElement.cpu_control" class="add-link hide-from-toc">3</h3></td>
            <td><code>cpu_control</code></td>
            <td>
                <code><a class='link' href='#CpuPowerElement'>CpuPowerElement</a></code>
            </td>
            <td><p>The parent element comes from the fuchsia.power.system/CpuElementManager
protocol.</p>
</td>
        </tr>
</table>

### PowerTokenProvider_GetToken_Result [strict](/fuchsia-src/reference/fidl/language/language.md#strict-vs-flexible){:.fidl-attribute} [resource](/fuchsia-src/reference/fidl/language/language.md#value-vs-resource){:.fidl-attribute} {#PowerTokenProvider_GetToken_Result data-text="PowerTokenProvider_GetToken_Result"}
*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=141)*
<table>
    <tr><th>Ordinal</th><th>Variant</th><th>Type</th><th>Description</th></tr>
        <tr id="PowerTokenProvider_GetToken_Result.response">
<td><h3 id="PowerTokenProvider_GetToken_Result.response" class="add-link hide-from-toc">1</h3></td>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#PowerTokenProvider_GetToken_Response'>PowerTokenProvider_GetToken_Response</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerTokenProvider_GetToken_Result.err">
<td><h3 id="PowerTokenProvider_GetToken_Result.err" class="add-link hide-from-toc">2</h3></td>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#Status'>Status</a></code>
            </td>
            <td></td>
        </tr>
        <tr id="PowerTokenProvider_GetToken_Result.framework_err">
<td><h3 id="PowerTokenProvider_GetToken_Result.framework_err" class="add-link hide-from-toc">3</h3></td>
            <td><code>framework_err</code></td>
            <td>
                <code>internal</code>
            </td>
            <td></td>
        </tr>
</table>



## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr>
        <tr id="MAX_DEPENDENCIES">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=25">MAX_DEPENDENCIES</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_LEVELS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=23">MAX_LEVELS</a></td>
                <td>
                    <code>128</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>Should be MAX_TRANSITIONS + 1</p>
</td>
        </tr>
        <tr id="MAX_NAME_LENGTH">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=16">MAX_NAME_LENGTH</a></td>
                <td>
                    <code>63</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_POWER_ELEMENTS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=89">MAX_POWER_ELEMENTS</a></td>
                <td>
                    <code>32</code>
                </td>
                <td><code>uint16</code></td>
            <td></td>
        </tr>
        <tr id="MAX_TRANSITIONS">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=20">MAX_TRANSITIONS</a></td>
                <td>
                    <code>127</code>
                </td>
                <td><code>uint16</code></td>
            <td><p>This means we could have up to 128 power levels, which seems like more than
enough.</p>
</td>
        </tr>
</table>

## **SERVICES**

### PowerTokenService {#PowerTokenService data-text="PowerTokenService"}

*Defined in [fuchsia.hardware.power/config.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=147)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="token_provider">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/config.fidl;l=148">token_provider</a></td>
            <td>
                <code>fuchsia.hardware.power/PowerTokenProvider</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
### Service {#Service data-text="Service"}

*Defined in [fuchsia.hardware.power/power.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=63)*
<table>
    <tr><th>Name</th><th>Type</th><th>Transport</th></tr>
        <tr id="device">
            <td><a href="https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.hardware.power/power.fidl;l=64">device</a></td>
            <td>
                <code>fuchsia.hardware.power/Device</code>
            </td>
            <td>Channel</td>
        </tr>
</table>
