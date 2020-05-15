[TOC]

# fuchsia.hardware.power.statecontrol


## **PROTOCOLS**

## Admin {#Admin}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#40)*

<p>Provides administration services for the device manager service and the device tree it controls.</p>

### Suspend {#Suspend}

<p>Ask all devices to enter into the system power state indicated by 'state'. The devices will
get into a low power state, that corresponds to the system power state 'state'.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#SystemPowerState'>SystemPowerState</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Admin_Suspend_Result'>Admin_Suspend_Result</a></code>
            </td>
        </tr></table>

### Suspend2 {#Suspend2}

<p>Ask all devices to enter into the system power state indicated by 'request.state' and, in
the case of a reboot or a poweroff, specify the reason for the request. The devices will
get into a low power state, that corresponds to the system power state 'request.state'.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#SuspendRequest'>SuspendRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>result</code></td>
            <td>
                <code><a class='link' href='#Admin_Suspend2_Result'>Admin_Suspend2_Result</a></code>
            </td>
        </tr></table>

## SuspendWatcherRegister {#SuspendWatcherRegister}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#60)*

<p>Allows components to register a callback that will be executed when Suspend or
Suspend2 is called. The main purpose of this protocol is to be able to track reboot reasons.
Consider relying Component Framework's orderly shutdown if you're looking at using this
protocol.
[Discoverable]</p>

### Register {#Register}

<p>Register a callback to be executed when Suspend or Suspend2 is called.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>watcher</code></td>
            <td>
                <code><a class='link' href='#SuspendWatcher'>SuspendWatcher</a></code>
            </td>
        </tr></table>



## SuspendWatcher {#SuspendWatcher}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#67)*

<p>Allows components to be notified when Suspend or Suspend2 is called. Watchers will be given
'MAX_SUSPEND_WATCHER_RESPONSE_TIME_SECONDS' to return before the system power state is changed.</p>

### OnSuspendRequest {#OnSuspendRequest}

<p>Callback executed to notify watchers that a change in the system power state is at most
'MAX_SUSPEND_WATCHER_RESPONSE_TIME_SECONDS' away. Watchers should acknowldege after they
have performed any necessary actions in response to 'request' in order to prevent delaying
the system power state change.</p>

#### Request
<table>
    <tr><th>Name</th><th>Type</th></tr>
    <tr>
            <td><code>request</code></td>
            <td>
                <code><a class='link' href='#SuspendRequest'>SuspendRequest</a></code>
            </td>
        </tr></table>


#### Response
<table>
    <tr><th>Name</th><th>Type</th></tr>
    </table>



## **STRUCTS**

### Admin_Suspend_Response {#Admin_Suspend_Response}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#44)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>

### Admin_Suspend2_Response {#Admin_Suspend2_Response}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#50)*



<table>
    <tr><th>Name</th><th>Type</th><th>Description</th><th>Default</th></tr>
</table>



## **ENUMS**

### SystemPowerState {#SystemPowerState}
Type: <code>uint8</code>

*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#22)*



<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>FULLY_ON</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>REBOOT</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>REBOOT_BOOTLOADER</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr><tr>
            <td><code>REBOOT_RECOVERY</code></td>
            <td><code>4</code></td>
            <td></td>
        </tr><tr>
            <td><code>POWEROFF</code></td>
            <td><code>5</code></td>
            <td></td>
        </tr><tr>
            <td><code>MEXEC</code></td>
            <td><code>6</code></td>
            <td></td>
        </tr><tr>
            <td><code>SUSPEND_RAM</code></td>
            <td><code>7</code></td>
            <td></td>
        </tr></table>

### RebootReason {#RebootReason}
Type: <code>uint16</code>

*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#83)*

<p>Reasons why components instruct a device to reboot.</p>


<table>
    <tr><th>Name</th><th>Value</th><th>Description</th></tr><tr>
            <td><code>USER_REQUEST</code></td>
            <td><code>1</code></td>
            <td></td>
        </tr><tr>
            <td><code>SYSTEM_UPDATE</code></td>
            <td><code>2</code></td>
            <td></td>
        </tr><tr>
            <td><code>HIGH_TEMPERATURE</code></td>
            <td><code>3</code></td>
            <td></td>
        </tr></table>



## **TABLES**

### SuspendRequest {#SuspendRequest}


*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#77)*

<p>The system should enter the power state 'state' and if a reboot or power off is being requested
a reason should be provided.</p>


<table>
    <tr><th>Ordinal</th><th>Name</th><th>Type</th><th>Description</th></tr>
    <tr>
            <td>1</td>
            <td><code>state</code></td>
            <td>
                <code><a class='link' href='#SystemPowerState'>SystemPowerState</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td>2</td>
            <td><code>reason</code></td>
            <td>
                <code><a class='link' href='#RebootReason'>RebootReason</a></code>
            </td>
            <td></td>
        </tr></table>



## **UNIONS**

### Admin_Suspend_Result {#Admin_Suspend_Result}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#44)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_Suspend_Response'>Admin_Suspend_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>

### Admin_Suspend2_Result {#Admin_Suspend2_Result}
*Defined in [fuchsia.hardware.power.statecontrol/admin.fidl](https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#50)*


<table>
    <tr><th>Name</th><th>Type</th><th>Description</th></tr><tr>
            <td><code>response</code></td>
            <td>
                <code><a class='link' href='#Admin_Suspend2_Response'>Admin_Suspend2_Response</a></code>
            </td>
            <td></td>
        </tr><tr>
            <td><code>err</code></td>
            <td>
                <code><a class='link' href='../zx/'>zx</a>/<a class='link' href='../zx/#status'>status</a></code>
            </td>
            <td></td>
        </tr></table>





## **CONSTANTS**

<table>
    <tr><th>Name</th><th>Value</th><th>Type</th><th>Description</th></tr><tr id="SUSPEND_FLAG_REBOOT">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#12">SUSPEND_FLAG_REBOOT</a></td>
            <td>
                    <code>3705405696</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>All available suspend flags.</p>
</td>
        </tr>
    <tr id="SUSPEND_FLAG_REBOOT_BOOTLOADER">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#13">SUSPEND_FLAG_REBOOT_BOOTLOADER</a></td>
            <td>
                    <code>3705405697</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="SUSPEND_FLAG_REBOOT_RECOVERY">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#14">SUSPEND_FLAG_REBOOT_RECOVERY</a></td>
            <td>
                    <code>3705405698</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="SUSPEND_FLAG_POWEROFF">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#15">SUSPEND_FLAG_POWEROFF</a></td>
            <td>
                    <code>3705405952</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="SUSPEND_FLAG_MEXEC">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#16">SUSPEND_FLAG_MEXEC</a></td>
            <td>
                    <code>3705406208</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="SUSPEND_FLAG_SUSPEND_RAM">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#17">SUSPEND_FLAG_SUSPEND_RAM</a></td>
            <td>
                    <code>3705406464</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_SYSTEM_POWER_STATES">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#31">MAX_SYSTEM_POWER_STATES</a></td>
            <td>
                    <code>7</code>
                </td>
                <td><code>uint32</code></td>
            <td></td>
        </tr>
    <tr id="MAX_SUSPEND_WATCHER_RESPONSE_TIME_SECONDS">
            <td><a href="https://fuchsia.googlesource.com/fuchsia/+/master/sdk/fidl/fuchsia.hardware.power.statecontrol/admin.fidl#36">MAX_SUSPEND_WATCHER_RESPONSE_TIME_SECONDS</a></td>
            <td>
                    <code>5</code>
                </td>
                <td><code>uint32</code></td>
            <td><p>The maxium number of seconds the server will wait for responses from all SuspendWatchers before
changing the system power state.</p>
</td>
        </tr>
    
</table>



