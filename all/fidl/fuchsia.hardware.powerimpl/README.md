[TOC]

# fuchsia.hardware.powerimpl


## **PROTOCOLS**

## PowerImpl {#PowerImpl}
*Defined in [fuchsia.hardware.powerimpl/power-impl.banjo](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/banjo/fuchsia.hardware.powerimpl/power-impl.banjo;l=11)*


### DisablePowerDomain {#fuchsia.hardware.powerimpl/PowerImpl.DisablePowerDomain}

<p>Disable a power domain</p>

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
        </tr></table>

### EnablePowerDomain {#fuchsia.hardware.powerimpl/PowerImpl.EnablePowerDomain}

<p>Enable a power domain</p>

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
        </tr></table>

### GetCurrentVoltage {#fuchsia.hardware.powerimpl/PowerImpl.GetCurrentVoltage}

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

### GetPowerDomainStatus {#fuchsia.hardware.powerimpl/PowerImpl.GetPowerDomainStatus}

<p>Get status of a power domain</p>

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
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.hardware.power/'>fuchsia.hardware.power</a>/<a class='link' href='../fuchsia.hardware.power/#PowerDomainStatus'>PowerDomainStatus</a></code>
            </td>
        </tr></table>

### GetSupportedVoltageRange {#fuchsia.hardware.powerimpl/PowerImpl.GetSupportedVoltageRange}

<p>Get Supported Voltage Range. min and max are in uV.</p>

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

### ReadPmicCtrlReg {#fuchsia.hardware.powerimpl/PowerImpl.ReadPmicCtrlReg}

<p>Read ctrl register of PMIC</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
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

### RequestVoltage {#fuchsia.hardware.powerimpl/PowerImpl.RequestVoltage}

<p>Request for a particular voltage. &quot;voltage&quot; and actual_voltage are in microvolts(uV)</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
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

### WritePmicCtrlReg {#fuchsia.hardware.powerimpl/PowerImpl.WritePmicCtrlReg}

<p>Write to ctrl register of PMIC</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>index</code></td>
            <td>
                <code>uint32</code>
            </td>
        </tr><tr>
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













