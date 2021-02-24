[TOC]

# fuchsia.power.test


## **PROTOCOLS**

## BatterySimulator {#BatterySimulator}
*Defined in [fuchsia.power.test/simulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.power/simulator.fidl;l=54)*

<p>Simulator interface for battery simulation</p>

### DisconnectRealBattery {#fuchsia.power.test/BatterySimulator.DisconnectRealBattery}

<p>Disconnect the real battery connection</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetBatteryInfo {#fuchsia.power.test/BatterySimulator.GetBatteryInfo}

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

### IsSimulating {#fuchsia.power.test/BatterySimulator.IsSimulating}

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

### ReconnectRealBattery {#fuchsia.power.test/BatterySimulator.ReconnectRealBattery}

<p>Reconnect to the real battery
This should be called after DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetBatteryPercentage {#fuchsia.power.test/BatterySimulator.SetBatteryPercentage}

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



### SetBatteryStatus {#fuchsia.power.test/BatterySimulator.SetBatteryStatus}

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



### SetChargeSource {#fuchsia.power.test/BatterySimulator.SetChargeSource}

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



### SetChargeStatus {#fuchsia.power.test/BatterySimulator.SetChargeStatus}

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



### SetLevelStatus {#fuchsia.power.test/BatterySimulator.SetLevelStatus}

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



### SetTimeRemaining {#fuchsia.power.test/BatterySimulator.SetTimeRemaining}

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
*Defined in [fuchsia.power.test/simulator.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/master:sdk/fidl/fuchsia.power/simulator.fidl;l=11)*

<p>Controller interface to allow modification of battery state.</p>

### DisconnectRealBattery {#fuchsia.power.test/BatterySimulatorController.DisconnectRealBattery}

<p>Disconnect the real battery connection</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### GetBatteryInfo {#fuchsia.power.test/BatterySimulatorController.GetBatteryInfo}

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

### IsSimulating {#fuchsia.power.test/BatterySimulatorController.IsSimulating}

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

### ReconnectRealBattery {#fuchsia.power.test/BatterySimulatorController.ReconnectRealBattery}

<p>Reconnect to the real battery
This should be called after DisconnectRealBattery</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



### SetBatteryPercentage {#fuchsia.power.test/BatterySimulatorController.SetBatteryPercentage}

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



### SetBatteryStatus {#fuchsia.power.test/BatterySimulatorController.SetBatteryStatus}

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



### SetChargeSource {#fuchsia.power.test/BatterySimulatorController.SetChargeSource}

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



### SetChargeStatus {#fuchsia.power.test/BatterySimulatorController.SetChargeStatus}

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



### SetLevelStatus {#fuchsia.power.test/BatterySimulatorController.SetLevelStatus}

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



### SetTimeRemaining {#fuchsia.power.test/BatterySimulatorController.SetTimeRemaining}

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













