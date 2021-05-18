[TOC]

# fuchsia.power.test


## **PROTOCOLS**

## BatterySimulator {#BatterySimulator}
*Defined in [fuchsia.power.test/simulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/simulator.fidl;l=54)*

<p>Simulator interface for battery simulation</p>

### DisconnectRealBattery {#BatterySimulator.DisconnectRealBattery}

<p>Disconnect the real battery connection</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetBatteryInfo {#BatterySimulator.GetBatteryInfo}

<p>Gets battery info. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#BatteryInfo'>BatteryInfo</a></code>
            </td>
        </tr></table>

### IsSimulating {#BatterySimulator.IsSimulating}

<p>Gets Simulation State</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>simulation_state</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ReconnectRealBattery {#BatterySimulator.ReconnectRealBattery}

<p>Reconnect to the real battery
This should be called after DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetBatteryPercentage {#BatterySimulator.SetBatteryPercentage}

<p>Sets Battery Percentage. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>percent</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>



### SetBatteryStatus {#BatterySimulator.SetBatteryStatus}

<p>Sets Battery Status. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>battery_status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#BatteryStatus'>BatteryStatus</a></code>
            </td>
        </tr></table>



### SetChargeSource {#BatterySimulator.SetChargeSource}

<p>Sets Charge Source. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>charge_source</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#ChargeSource'>ChargeSource</a></code>
            </td>
        </tr></table>



### SetChargeStatus {#BatterySimulator.SetChargeStatus}

<p>Sets Charge Status. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>charge_status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#ChargeStatus'>ChargeStatus</a></code>
            </td>
        </tr></table>



### SetLevelStatus {#BatterySimulator.SetLevelStatus}

<p>Sets Level Status. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level_status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#LevelStatus'>LevelStatus</a></code>
            </td>
        </tr></table>



### SetTimeRemaining {#BatterySimulator.SetTimeRemaining}

<p>Sets Time Remaining to full charge / depletion
This should be called after DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>



## BatterySimulatorController {#BatterySimulatorController}
*Defined in [fuchsia.power.test/simulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/simulator.fidl;l=11)*

<p>Controller interface to allow modification of battery state.</p>

### DisconnectRealBattery {#BatterySimulatorController.DisconnectRealBattery}

<p>Disconnect the real battery connection</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetBatteryInfo {#BatterySimulatorController.GetBatteryInfo}

<p>Gets battery info. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#BatteryInfo'>BatteryInfo</a></code>
            </td>
        </tr></table>

### IsSimulating {#BatterySimulatorController.IsSimulating}

<p>Gets Simulation State</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>simulation_state</code></td>
            <td>
                <code>bool</code>
            </td>
        </tr></table>

### ReconnectRealBattery {#BatterySimulatorController.ReconnectRealBattery}

<p>Reconnect to the real battery
This should be called after DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetBatteryPercentage {#BatterySimulatorController.SetBatteryPercentage}

<p>Sets Battery Percentage. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>percent</code></td>
            <td>
                <code>float32</code>
            </td>
        </tr></table>



### SetBatteryStatus {#BatterySimulatorController.SetBatteryStatus}

<p>Sets Battery Status. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>battery_status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#BatteryStatus'>BatteryStatus</a></code>
            </td>
        </tr></table>



### SetChargeSource {#BatterySimulatorController.SetChargeSource}

<p>Sets Charge Source. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>charge_source</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#ChargeSource'>ChargeSource</a></code>
            </td>
        </tr></table>



### SetChargeStatus {#BatterySimulatorController.SetChargeStatus}

<p>Sets Charge Status. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>charge_status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#ChargeStatus'>ChargeStatus</a></code>
            </td>
        </tr></table>



### SetLevelStatus {#BatterySimulatorController.SetLevelStatus}

<p>Sets Level Status. This should be called after
DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>level_status</code></td>
            <td>
                <code><a class='link' href='../fuchsia.power/'>fuchsia.power</a>/<a class='link' href='../fuchsia.power/#LevelStatus'>LevelStatus</a></code>
            </td>
        </tr></table>



### SetTimeRemaining {#BatterySimulatorController.SetTimeRemaining}

<p>Sets Time Remaining to full charge / depletion
This should be called after DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>





## **STRUCTS**













