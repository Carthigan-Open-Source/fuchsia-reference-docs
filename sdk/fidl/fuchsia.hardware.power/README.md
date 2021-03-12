[TOC]

# fuchsia.hardware.power


## **PROTOCOLS**

## Power {#Power}
*Defined in [fuchsia.hardware.power/power.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.power/power.banjo;l=15)*


### GetCurrentVoltage {#fuchsia.hardware.power/Power.GetCurrentVoltage}

<p>Get current voltage in uV.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>current_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### GetPowerDomainStatus {#fuchsia.hardware.power/Power.GetPowerDomainStatus}

<p>Get power domain status</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#PowerDomainStatus'>PowerDomainStatus</a></code>
            </td>
        </tr></table>

### GetSupportedVoltageRange {#fuchsia.hardware.power/Power.GetSupportedVoltageRange}

<p>Get Supported Voltage Range. min and max are in micorVolts(uV)</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>min</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### ReadPmicCtrlReg {#fuchsia.hardware.power/Power.ReadPmicCtrlReg}

<p>Read ctrl register of PMIC</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg_addr</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>value</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### RegisterPowerDomain {#fuchsia.hardware.power/Power.RegisterPowerDomain}

<p>Register the callee for this power domain. The callee will be registered until
UnregisterPowerDomain is called. Any voltage changes to the power domain will
be made considering the min_needed_voltage(in uV) and max_supported_voltage(in uV) published here.
If voltages mentioned are out of supported voltage range of domain(obtained by calling
GetSupportedVoltageRange), the callee will be registered with the supported voltage range.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>min_needed_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
            <td><code>max_supported_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### RequestVoltage {#fuchsia.hardware.power/Power.RequestVoltage}

<p>Request a particular voltage. The actual_voltage is the voltage that the power domain
is transitioned to after considering supported voltage ranges of all the registered
dependents. &quot;voltage&quot; should be in uV.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr><tr>
            <td><code>actual_voltage</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr></table>

### UnregisterPowerDomain {#fuchsia.hardware.power/Power.UnregisterPowerDomain}

<p>Unregister the callee for this power domain. The callee will no longer be considered as
a dependent of this power domain.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>

### WritePmicCtrlReg {#fuchsia.hardware.power/Power.WritePmicCtrlReg}

<p>Write to ctrl register of PMIC</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>reg_addr</code></td>
            <td>
                <code>uint32</code>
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
            <td><code>s</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
        </tr></table>



## **STRUCTS**



## **ENUMS**

### PowerDomainStatus {#PowerDomainStatus}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.power/power.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.power/power.banjo;l=9)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="PowerDomainStatus.DISABLED">
            <td><code>DISABLED</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr id="PowerDomainStatus.ENABLED">
            <td><code>ENABLED</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr></table>











