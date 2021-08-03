<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.power.test



## **PROTOCOLS**

## BatterySimulator {#BatterySimulator}
*Defined in [fuchsia.power.test/simulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/simulator.fidl;l=69)*

<p>Simulator interface for battery simulation</p>


### DisconnectRealBattery {#BatterySimulator.DisconnectRealBattery}

<p>Disconnect the real battery connection</p>


#### Request {#BatterySimulator.DisconnectRealBattery_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetBatteryInfo {#BatterySimulator.GetBatteryInfo}

<p>Gets battery info. This should be called after
DisconnectRealBattery</p>


#### Request {#BatterySimulator.GetBatteryInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BatterySimulator.GetBatteryInfo_Response}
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


#### Request {#BatterySimulator.IsSimulating_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BatterySimulator.IsSimulating_Response}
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


#### Request {#BatterySimulator.ReconnectRealBattery_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetBatteryPercentage {#BatterySimulator.SetBatteryPercentage}

<p>Sets Battery Percentage. This should be called after
DisconnectRealBattery</p>


#### Request {#BatterySimulator.SetBatteryPercentage_Request}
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


#### Request {#BatterySimulator.SetBatteryStatus_Request}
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


#### Request {#BatterySimulator.SetChargeSource_Request}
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


#### Request {#BatterySimulator.SetChargeStatus_Request}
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


#### Request {#BatterySimulator.SetLevelStatus_Request}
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


#### Request {#BatterySimulator.SetTimeRemaining_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>



## BatterySimulatorController {#BatterySimulatorController}
*Defined in [fuchsia.power.test/simulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/simulator.fidl;l=10)*

<p>Controller interface to allow modification of battery state.</p>


### DisconnectRealBattery {#BatterySimulatorController.DisconnectRealBattery}

<p>Disconnect the real battery connection</p>


#### Request {#BatterySimulatorController.DisconnectRealBattery_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetBatteryInfo {#BatterySimulatorController.GetBatteryInfo}

<p>Gets battery info. This should be called after
DisconnectRealBattery</p>


#### Request {#BatterySimulatorController.GetBatteryInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BatterySimulatorController.GetBatteryInfo_Response}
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


#### Request {#BatterySimulatorController.IsSimulating_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BatterySimulatorController.IsSimulating_Response}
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


#### Request {#BatterySimulatorController.ReconnectRealBattery_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetBatteryPercentage {#BatterySimulatorController.SetBatteryPercentage}

<p>Sets Battery Percentage. This should be called after
DisconnectRealBattery</p>


#### Request {#BatterySimulatorController.SetBatteryPercentage_Request}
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


#### Request {#BatterySimulatorController.SetBatteryStatus_Request}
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


#### Request {#BatterySimulatorController.SetChargeSource_Request}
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


#### Request {#BatterySimulatorController.SetChargeStatus_Request}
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


#### Request {#BatterySimulatorController.SetLevelStatus_Request}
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


#### Request {#BatterySimulatorController.SetTimeRemaining_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>duration</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
        </tr></table>





## **STRUCTS**













