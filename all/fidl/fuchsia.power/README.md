<link rel="stylesheet" href="../style.css" />

[TOC]

# fuchsia.power



## **PROTOCOLS**

## BatteryInfoProvider {#BatteryInfoProvider}
*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=101)*

<p>Provider interface used to obtain battery status details</p>


### GetBatteryInfo {#BatteryInfoProvider.GetBatteryInfo}

<p>Gets battery info</p>


#### Request {#BatteryInfoProvider.GetBatteryInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BatteryInfoProvider.GetBatteryInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BatteryInfo'>BatteryInfo</a></code>
            </td>
        </tr></table>

### Watch {#BatteryInfoProvider.Watch}

<p>Registers a watcher for battery info changes</p>


#### Request {#BatteryInfoProvider.Watch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#BatteryInfoWatcher'>BatteryInfoWatcher</a></code>
            </td>
        </tr></table>



## BatteryInfoWatcher {#BatteryInfoWatcher}
*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=114)*

<p>Watcher on battery info</p>


### OnChangeBatteryInfo {#BatteryInfoWatcher.OnChangeBatteryInfo}

<p>Callback triggered when battery info changes</p>


#### Request {#BatteryInfoWatcher.OnChangeBatteryInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BatteryInfo'>BatteryInfo</a></code>
            </td>
        </tr></table>


#### Response {#BatteryInfoWatcher.OnChangeBatteryInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>

## BatteryManager {#BatteryManager}
*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=123)*

<p>General manager interface for battery management</p>


### GetBatteryInfo {#BatteryManager.GetBatteryInfo}

<p>Gets battery info</p>


#### Request {#BatteryManager.GetBatteryInfo_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>


#### Response {#BatteryManager.GetBatteryInfo_Response}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>info</code></td>
            <td>
                <code><a class='link' href='#BatteryInfo'>BatteryInfo</a></code>
            </td>
        </tr></table>

### Watch {#BatteryManager.Watch}

<p>Registers a watcher for battery info changes</p>


#### Request {#BatteryManager.Watch_Request}
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#BatteryInfoWatcher'>BatteryInfoWatcher</a></code>
            </td>
        </tr></table>





## **STRUCTS**



## **ENUMS**

### BatteryStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#BatteryStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=9)*

<p>The overall status of the battery, informing its general availability.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="BatteryStatus.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td><p>uninitialized battery status</p>

</td>
        </tr><tr id="BatteryStatus.OK">
            <td><code>OK</code></td>
            <td><code>1</code></td>
            <td><p>battery present and available</p>

</td>
        </tr><tr id="BatteryStatus.NOT_AVAILABLE">
            <td><code>NOT_AVAILABLE</code></td>
            <td><code>2</code></td>
            <td><p>battery present, but not available (e.g. disabled)</p>

</td>
        </tr><tr id="BatteryStatus.NOT_PRESENT">
            <td><code>NOT_PRESENT</code></td>
            <td><code>3</code></td>
            <td><p>battery not present (e.g. removed or no battery)</p>

</td>
        </tr></table>

### ChargeSource [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ChargeSource}
Type: <code>uint32</code>

*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=30)*

<p>The power source for an actively charging battery.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ChargeSource.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ChargeSource.NONE">
            <td><code>NONE</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ChargeSource.AC_ADAPTER">
            <td><code>AC_ADAPTER</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ChargeSource.USB">
            <td><code>USB</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ChargeSource.WIRELESS">
            <td><code>WIRELESS</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### ChargeStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#ChargeStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=21)*

<p>The status of the battery with respect to charging.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="ChargeStatus.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="ChargeStatus.NOT_CHARGING">
            <td><code>NOT_CHARGING</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="ChargeStatus.CHARGING">
            <td><code>CHARGING</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="ChargeStatus.DISCHARGING">
            <td><code>DISCHARGING</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="ChargeStatus.FULL">
            <td><code>FULL</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>

### HealthStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#HealthStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=48)*

<p>The general status related to the overall health of the battery.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="HealthStatus.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="HealthStatus.GOOD">
            <td><code>GOOD</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="HealthStatus.COLD">
            <td><code>COLD</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="HealthStatus.HOT">
            <td><code>HOT</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="HealthStatus.DEAD">
            <td><code>DEAD</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr><tr id="HealthStatus.OVER_VOLTAGE">
            <td><code>OVER_VOLTAGE</code></td>
            <td><code>5</code></td>
            <td>
</td>
        </tr><tr id="HealthStatus.UNSPECIFIED_FAILURE">
            <td><code>UNSPECIFIED_FAILURE</code></td>
            <td><code>6</code></td>
            <td>
</td>
        </tr></table>

### LevelStatus [strict](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute} {#LevelStatus}
Type: <code>uint32</code>

*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=39)*

<p>The general status of the battery level.</p>



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr id="LevelStatus.UNKNOWN">
            <td><code>UNKNOWN</code></td>
            <td><code>0</code></td>
            <td>
</td>
        </tr><tr id="LevelStatus.OK">
            <td><code>OK</code></td>
            <td><code>1</code></td>
            <td>
</td>
        </tr><tr id="LevelStatus.WARNING">
            <td><code>WARNING</code></td>
            <td><code>2</code></td>
            <td>
</td>
        </tr><tr id="LevelStatus.LOW">
            <td><code>LOW</code></td>
            <td><code>3</code></td>
            <td>
</td>
        </tr><tr id="LevelStatus.CRITICAL">
            <td><code>CRITICAL</code></td>
            <td><code>4</code></td>
            <td>
</td>
        </tr></table>



## **TABLES**

### BatteryInfo  {#BatteryInfo data-text="BatteryInfo"}


*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=71)*

<p>Current battery state information</p>



<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr id="BatteryInfo.status">
            <td>1</td>
            <td><code>status</code></td>
            <td>
                <code><a class='link' href='#BatteryStatus'>BatteryStatus</a></code>
            </td>
            <td><p>General battery status with respect to presence &amp; availability</p>

</td>
        </tr><tr id="BatteryInfo.charge_status">
            <td>2</td>
            <td><code>charge_status</code></td>
            <td>
                <code><a class='link' href='#ChargeStatus'>ChargeStatus</a></code>
            </td>
            <td><p>The current state of the battery with respect to charging</p>

</td>
        </tr><tr id="BatteryInfo.charge_source">
            <td>3</td>
            <td><code>charge_source</code></td>
            <td>
                <code><a class='link' href='#ChargeSource'>ChargeSource</a></code>
            </td>
            <td><p>The charge source while battery is actively charging.
When not actively charging, this will reflect that the source is
NONE (not charging) or UNKNOWN.</p>

</td>
        </tr><tr id="BatteryInfo.level_percent">
            <td>4</td>
            <td><code>level_percent</code></td>
            <td>
                <code>float32</code>
            </td>
            <td><p>Battery level in percentage. Level percent is only available if
level status is known.</p>

</td>
        </tr><tr id="BatteryInfo.level_status">
            <td>5</td>
            <td><code>level_status</code></td>
            <td>
                <code><a class='link' href='#LevelStatus'>LevelStatus</a></code>
            </td>
            <td><p>Battery level as a general status, including low and critical</p>

</td>
        </tr><tr id="BatteryInfo.health">
            <td>6</td>
            <td><code>health</code></td>
            <td>
                <code><a class='link' href='#HealthStatus'>HealthStatus</a></code>
            </td>
            <td><p>Overall battery health</p>

</td>
        </tr><tr id="BatteryInfo.time_remaining">
            <td>7</td>
            <td><code>time_remaining</code></td>
            <td>
                <code><a class='link' href='#TimeRemaining'>TimeRemaining</a></code>
            </td>
            <td><p>Time remaining relative to the current charge status</p>

</td>
        </tr><tr id="BatteryInfo.timestamp">
            <td>8</td>
            <td><code>timestamp</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#time'>time</a></code>
            </td>
            <td><p>Timestamp to distinguish between latest and stale status</p>

</td>
        </tr></table>



## **UNIONS**

### TimeRemaining [flexible](/fuchsia-src/reference/fidl/language/language#strict-vs-flexible){:.fidl-attribute}  {#TimeRemaining data-text="TimeRemaining"}
*Defined in [fuchsia.power/battery.fidl](https://cs.opensource.google/fuchsia/fuchsia/+/main:sdk/fidl/fuchsia.power/battery.fidl;l=59)*

<p>The time remaining while actively charging or discharging.</p>


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr id="TimeRemaining.indeterminate">
            <td><code>indeterminate</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Representation of indeterminate state with zero duration.</p>

</td>
        </tr><tr id="TimeRemaining.battery_life">
            <td><code>battery_life</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Remaining battery life while discharging</p>

</td>
        </tr><tr id="TimeRemaining.full_charge">
            <td><code>full_charge</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#duration'>duration</a></code>
            </td>
            <td><p>Remaining time until full while charging</p>

</td>
        </tr></table>







